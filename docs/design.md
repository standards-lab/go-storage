# Design

This page explains why go-storage is shaped as it is. The package documentation states what each
type does.

## The standard tier is validated by a second provider

No formal standard exists for object storage, so the standard tier is derived from what the two
target APIs, Azure Blob Storage and Amazon S3, share, and kept narrow. An interface is the least
reversible thing a library ships: every provider implements it, and widening it breaks each one,
so the tier counts as a standard only once a second provider passes the `storagetest` suite. Two
providers pass it, `azureblob` against Azurite and `s3` against SeaweedFS's S3 gateway, with no
gateway-specific code path. Neither has run against its live service;
[`provider-assumptions.md`](provider-assumptions.md) lists the claims that rest on that.

Object storage is protocol-driven, not DSL-driven: a consumer calls operations with typed
arguments, and there is no text artifact and no dialect.

## What the interface leaves out

- **Conditional writes.** S3 has supported `If-Match` and `If-None-Match` on `PutObject` only
  since 2024, and S3-compatible stores cover them unevenly. The owning SQL row's version column
  controls a stored object's concurrency, never the object store's ETag.
- **Object metadata beyond `ContentType`.** Azure metadata keys must be C# identifiers and
  normalize case; S3's take an `x-amz-meta-` prefix and are lowercased. They don't round-trip
  identically, and every object already has a SQL row that is the metadata authority.
  `ContentType` stays because it is an HTTP header with identical semantics on both.
- **Copy, move, and signed URLs.** The tier is neither the intersection nor the union of the
  providers' features, only the operations real use needs. Presigned URLs and SAS tokens are
  native tier even though both providers have them, because no standard defines them, and the
  authorization posture forbids them on the request path: the service authorizes the request
  against the record and proxies the bytes itself.

`Probe` and `EnsureContainer` are on `Client` although they are not object operations, because
`Store`'s lifecycle and the admin surface need them from every provider, and adding a method once
a provider exists breaks it. `Capabilities` is on `Client` for the same reason: as an optional
interface, a provider could skip key validation silently. It is not called a dialect, a term kept
for SQL rendering.

`PutOptions.Size` is explicit because the SDKs disagree: Azure chunks an unknown-length reader on
its own, while the AWS SDK needs a seekable body or a known length to sign the request. Passing a
known `Content-Length` through keeps the common path free of buffering: a provider that must know
the length buffers the body only when `Size` is 0.

An empty `ContentType` stores `application/octet-stream` because that is what Azure stores for a
blob written without one. A provider sends the type itself rather than trusting its service's
default, so the object `Put` reports equals what `Stat` later reads on every provider.

## `Store` is the call surface

`Store` implements `Client` itself rather than only wrapping the provider. Nothing sits above the
store to carry the calls, so `Store` is where the size bound, the declared size, and the
readiness gate are enforced for every consumer.

`Store.Put` checks a key with the provider's `ValidateKey` before the provider sees it, so a bad
key is a local error rather than a provider's 400. It keeps its own size and declared-size checks
as defence in depth, although a conforming provider enforces the declared size too.

`Shutdown` is terminal. A provider may close its transport on `Shutdown`, so a later `Start` would
run over a closed client; `Start` returns `ErrNotReady` instead, including when a `Shutdown` lands
while its probe is in flight.

`Start` creates the container when it is missing, so an empty store starts cleanly and a process
never exits for want of a container nothing else would create. The cost is that the serving
credential needs permission to create the container. An opt-out for least-privilege deployments
is an additive `Config` field, added when a consumer needs it. A one-shot compose service that
creates the container was rejected: it adds a service with no operator-facing path. A
`go-storage/admin` package was rejected too: storage administration forwards one call and reads
three values, holding no policy or state, so the admin surface lives in the consuming service.

## Configuration

`Container`, not `Bucket`: the standard tier takes neither provider's vocabulary. Credentials are
a static key, Azure's account shared key or S3's access key, which keeps `azidentity` and MSAL
out of `azureblob` until a deployment needs managed identity. `MaxObjectSize` and `ListPageSize`
have no default because a library ships no policy numbers; 0 means unset, and pointer fields were
rejected because an explicit zero means nothing different. `RequestTimeout` has a default
because it bounds only the calls `Store` makes for itself; one timeout over every operation would
cut off a large upload. `ReadIdleTimeout` has a default because it bounds only the store's side of
a download: the clock runs while a read of a `Get`'s body is in progress, never between reads, so
a slow client's download is never cut off.

A per-request deadline on the object operations belongs to the provider's transport instead: each
provider's `try_timeout` is that deadline, so a stalled store cannot hold a request indefinitely. It
bounds each try of a `Put`, a metadata call, or a `Get`'s body, not the whole call with its retries;
unset, as in the SDKs, a try has no deadline. `azureblob` sets it as the Azure SDK's per-try
timeout. `s3` sets it as the standard-library HTTP client's timeout, which runs from a try's send to
the last byte of its answer, so it covers a `GetObject` together with the read of its body; a
timed-out try is a connection failure the SDK's retryer already retries. A `Get`'s body resumes past
a try's deadline, or a lost connection, with a ranged request from its offset conditioned on the
first answer's ETag: the Azure SDK's retry reader does it for `azureblob`, and `s3` does it itself,
modelled on that reader. Either way `try_timeout` is sized for one operation while a download runs
as long as its caller reads, and an object replaced before a resumption fails the read with
`ErrNotFound`, because the version being read is gone. `ReadIdleTimeout` bounds each read including
its resumptions, so it is set above `try_timeout`, which lets a stalled try resume once before the
store cuts the read off.

A resumed read is not validated by checksum. The AWS SDK validates a body's checksum only once it
has read the whole object's body, and a ranged answer carries none for the object, so on `s3` a
read that resumes is unvalidated, the bytes before the resumption as well as those after. The
ETag condition still holds every byte to one version of the object; a consumer that needs
end-to-end integrity keeps its own digest in the owning row.

`azureblob`'s upload defaults trade memory for requests. A 4 MiB block is four times the SDK's
1 MiB floor, so a multi-block body takes a quarter of the requests while the service's
50,000-block limit still admits about 195 GiB, and four workers overlap request latency on one
upload at 16 MiB per `Put`. The block ceiling is 100 MiB, the largest the service accepted before
version 2019-12-12, and the worker ceiling of 32 already reaches 128 MiB per `Put` at the default
block. The SDK allocates each block buffer with an anonymous mmap as it is needed, so a body
shorter than one block holds one buffer. A process holds up to that per-`Put` figure once for each
of its concurrent `Put`s.

`s3`'s upload defaults make the same trade within S3's limits. An 8 MiB part is above S3's 5 MiB
floor, and at the service's 10,000-part limit admits a body of unknown size up to 80 GiB; a
declared `Size` raises the part size as far as it needs. The part ceiling is S3's 5 GiB. Four
parts in flight, within the same 1 to 32 as `azureblob`'s workers, overlap request latency. A
`Put` holds more memory than on `azureblob`. A part is twice a block, and transfermanager holds its
first read, a part and one byte that decides between one `PutObject` and a multipart upload, beside
the parts in flight; `Put` keeps no buffer of its own. The package documentation counts the bytes:
at the defaults a multipart `Put` holds at most 48 MiB of its body, and one byte, from the start of
the upload to its end, whether its size is declared or not. A body of at most one part is one
`PutObject` sent from that first read. As with `azureblob`, a process holds the per-`Put` figure
once for each of its concurrent `Put`s.

## What the SDKs do beneath the adapters

Each adapter works around SDK behavior that the adapter's package documentation leaves out:

- **A Put body's failure.** The Azure SDK's streaming upload drops an error that arrives with the
  bytes completing a block, so `azureblob`'s `Put` records the body's first failure and repeats it
  on every later read, which lets it tell a failure of the body from one of the upload.
- **Retry counts.** The Azure retry policy reads a zero `MaxRetries` as its default of 3 and a
  negative one as one try, so `azureblob` sends -1 for `max_retries` 0. The Azure retry reader
  treats a count below 1 as its default of 3 too, so with no retries `Get` returns the response
  body itself. The AWS SDK's `RetryMaxAttempts` counts the first try, and 0 means the standard
  retryer's default of three attempts, so `s3` resumes a `Get` body as many times as the retryer
  allows a request beyond its first.
- **A Get with no body.** The Azure SDK answers a `Get Blob` without a body only for a 304, which
  needs an access condition `azureblob` never sends; `Get` fails on one all the same.
- **No answer.** The AWS SDK wraps a send failure in a `ResponseError` with no response and status
  0, so `s3` counts a request as answered only when its `ResponseError` carries a status.
- **Configuration.** `awss3.New`, unlike `config.LoadDefaultConfig`, loads no shared config or
  credentials file and takes none of its options from the environment, so `s3.New` sets every
  option it builds. Request middleware still reads a few environment variables that shape only
  headers such as the user agent.
- **transfermanager's options.** Its threshold is set to the part size plus one byte, so
  transfermanager itself sends a body of at most one part as one `PutObject` and a longer one as a
  multipart upload; `Put` hands it every body and keeps no buffer of its own. transfermanager's
  concurrency is its number of part workers, so it bounds the `UploadPart` requests in flight, and
  its fail timeout gives the abort after a failure a context of its own, so the caller's
  cancellation does not cancel the abort too.
- **transfermanager's log.** transfermanager v0.6.5 writes a failed `CompleteMultipartUpload` to
  the standard library's logger with `log.Printf` and then aborts the upload. A library that
  returns its errors writes nothing to a process-wide logger, so `Put` hands `UploadObject`, through
  its per-call options, a client that wraps its own and whose `CompleteMultipartUpload` records a
  failure and answers transfermanager with an empty success. transfermanager then logs nothing and
  aborts nothing, and `Put` discards `UploadObject`'s result: it aborts the upload once itself, on
  its detached 30-second context with `NoSuchUpload` counted as success, and returns the
  completion's failure, classified, with any abort failure named. Every part has finished before
  transfermanager completes, so one abort leaves nothing in flight. Any other failure takes
  transfermanager's own path, which logs nothing.
- **Times.** The Azure SDK parses a `Last-Modified` header with `time.RFC1123`, and the AWS SDK
  falls back to RFC 850 for a date that is not an IMF-fixdate; either places the time in a fixed
  "GMT" zone, or in `time.Local` on a host whose zone abbreviates GMT, such as Europe/London.
  azcore parses a listing's time in a fixed GMT zone since v1.23.2. Each adapter converts every
  time it reports to UTC, and each provider's tests run with `time.Local` set to Europe/London, so
  a time left outside UTC fails their `==` comparisons whatever zone the host runs in.

## Swapping providers

A provider swap is a configuration change, reviewed for three differences:

- **Consistency.** Azure Blob and Amazon S3 are strongly consistent for read-after-write and list;
  an S3-compatible store may not be.
- **Delete idempotency.** The adapter normalizes it, but the providers differ beneath it.
- **Chunking limits.** An Azure block is at most 4000 MiB; an S3 part is at most 5 GiB, and every
  part but the last at least 5 MiB.

Error classification is the adapter's most important job. Azure fails a missing key with
`BlobNotFound`, while S3's `DeleteObject` answers 204 for one. The adapter maps a missing key to
`ErrNotFound` on a read or a stat, and to a successful delete on a delete, on every provider. A
missing container is not a missing key: `Probe` and every object operation report it as
`ErrContainerNotFound`, which never matches `ErrNotFound`, so a consumer serves an absent object as
a 404 and a lost container as an outage. `storagetest.RunMissingContainer` proves the
classification for each provider.

## The write path

No transaction spans a database and an object store. `Put` is all or nothing, which lets a
consumer write in two phases: the owning row first, in a pending state; then the object; then the
row marked available. Delete mirrors it. Writing the object first was rejected, because a failed
insert then leaves an object that only a full container listing can find, while a pending row is
an ordinary query. A crash between the two phases leaves a pending row, and nothing reconciles it.
The row and its schema belong to the consumer.

A crash during a multipart `Put` on S3 leaves more than a pending row. `Put` aborts a multipart
upload that fails while the process runs, the caller's cancellation included, but a process
killed mid-upload never aborts it, and no one keeps its upload ID: a retried `Put` starts an
upload of its own, and `Delete` of the key cannot reach the old one. The orphan is invisible to
`Get`, `Stat`, and `List`, and its parts stay stored, and on AWS billed, until a bucket lifecycle
rule with `AbortIncompleteMultipartUpload` or a `ListMultipartUploads` sweep frees it. A bucket
that takes multipart uploads therefore carries that lifecycle rule, with a `DaysAfterInitiation`
beyond the longest upload. `EnsureContainer` never configures a bucket, so the rule is set where
the bucket is provisioned. Azure documents no counterpart to configure: it discards a blob's
uncommitted blocks itself after a week.
