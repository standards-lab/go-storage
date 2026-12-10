# Changelog

All notable changes to the S3 provider (`github.com/standards-lab/go-storage/s3`) are
documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the module adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). This
changelog covers this sub-module only; the base module keeps its own.

## [Unreleased]

## [v0.4.0] - 2026-12-10

### Changed

- **Breaking:** The `go-storage` requirement is v0.9.0, which requires `go-core` v0.15.0. go-core's
  v0.13.0 changes `EventKind.Raise` to take an `event.RaiseOptions`, so an importer that calls it
  changes with this upgrade. The provider's own API is unchanged.
- The aws-sdk-go-v2 requirements are `aws-sdk-go-v2` v1.49.1, `credentials` v1.21.10,
  `feature/s3/transfermanager` v0.6.5 and `service/s3` v1.118.0, and the `smithy-go`
  requirement is v1.29.0.
- The provider's unit and acceptance tests sit in `s3/test/` as an external test package;
  `mise run acceptance:s3` runs them there. No exported API changes.

### Fixed

- A multipart `Put` holds at most `part_size` × (`concurrency` + 2) bytes of its body, plus one
  byte, from the start of the upload to its end: 48 MiB at the defaults, where it held up to
  56 MiB while the upload started, or 64 MiB for a body of unknown size. `Put` no longer keeps a
  buffer of its own to decide between one `PutObject` and a multipart upload; transfermanager
  decides from its first read. A one-part `Put` now carries a CRC32 checksum, as each part of a
  multipart upload does, and its failure begins `s3:`, as a multipart upload's does.
- A failed `CompleteMultipartUpload` writes nothing to the standard library's logger, where
  transfermanager logged it. `Put` aborts the upload once, where transfermanager and `Put` each
  aborted it, treats `NoSuchUpload` as success, and returns the completion's failure, classified,
  with any abort failure named, as before.

## [v0.3.0] - 2026-11-11

### Changed

- **Breaking:** The `go-storage` requirement is v0.8.0, which requires `go-core` v0.12.0 and
  pulls both options breaks into an importer's build: `storagetest.NewFake` takes a
  `storagetest.Options` in place of variadic option functions, which are removed, and go-core's
  `reactor.New` and `event.NewRecorder` take a trailing Options struct in the same way. The base
  module's v0.8.0 entry migrates the first and points to go-core's changelog for the second.

## [v0.2.0] - 2026-11-11

### Changed

- **Breaking:** The `go-storage` requirement is v0.7.0, which requires `go-core` v0.11.0. An
  importer that relies on what go-core changes from v0.7.0 to v0.11.0 breaks, since the
  requirement pulls v0.11.0 into its build: `graph.Scope.After` is removed in favor of
  `graph.After` at `Define`, `Observe` takes a `func(graph.Ref)`, a node name may not contain a
  comma or a newline, `graph.Dependency` gains a `Ref` field, a `Monitored` failure reads
  `run: <node>: <error>`, and `Coordinator.Checks` lists only a `ReadyStarter`. The base
  module's v0.7.0 entry details each.
- aws-sdk-go-v2 is v1.48.0 and its `credentials` v1.21.0, which make Retry Behavior 2.1 the
  standard retryer's default. `max_retries` and a `Get` body's resumptions behave as before:
  unset still means the SDK's three attempts, so two retries per request and per read. The SDK
  no longer reads the `AWS_NEW_RETRIES_2026` environment variable, which the package
  documentation named as changing the backoff and the retry quota.
- `feature/s3/transfermanager` is v0.5.7, `service/s3` v1.114.10, and `smithy-go` v1.28.9.
  transfermanager's v0.5.0 changes only `DownloadDirectory`, which `Put` does not use.

## [v0.1.0] - 2026-10-09

### Added

- `New` constructs a `Client` from a finalized `storage.Config` without I/O, over aws-sdk-go-v2's
  `service/s3` and `feature/s3/transfermanager` with a static access key. `Container` is the
  bucket, `Account` the access key ID, and `Key` the secret access key. An empty `Endpoint`
  means AWS's endpoint for the region; a set `Endpoint` is used with path-style addressing,
  which reaches an S3-compatible gateway.
- The `region`, `max_retries`, and `part_size` options.
- `Client.EnsureContainer`, `Client.Probe`, `Client.Capabilities`, and the object operations,
  so `Client` implements `storage.Client` in full. `Put` is all or nothing, sending a body of
  up to one part as a single `PutObject` and a longer one as a multipart upload that is aborted
  on failure. Every failure a multipart `Put` returns begins "s3:": a failed part, a failed
  completion, and the caller's cancellation midway, which maps to no sentinel.
- Error classification into the base module's sentinels in the dual-wrap form.
- Acceptance tests that run the `storagetest` conformance suite and a `storage.Store.Start`
  against a real gateway, gated on `S3_TEST_ENDPOINT` so they skip on the unit tier. They run
  locally with `mise run acceptance:s3`, against SeaweedFS built from
  `compose/seaweedfs/Dockerfile`, the same task CI runs.
- The `try_timeout` option: a positive Go duration that bounds each try of a request, a Get's
  body read included, through the HTTP client's timeout. A stalled try is retried up to
  `max_retries` times, and a request whose every try stalls fails with `storage.ErrUnavailable`.
  Unset means no deadline.
- A Get body resumes a read that fails mid-stream, past `try_timeout` or on a lost connection,
  with a ranged `GetObject` from its offset conditioned with `If-Match` on the first answer's
  ETag, up to `max_retries` times per read, so a download outlasts `try_timeout`. An object
  replaced or deleted before a resumption fails the read with `storage.ErrNotFound`, and a body
  that stalls on every try fails it with `storage.ErrUnavailable`. A read that resumes is not
  validated by checksum.
- The `concurrency` option: the number of parts of one multipart upload in flight at once, an
  integer from 1 to 32. Unset means 4. At the defaults a multipart `Put` reads at most 48 MiB of
  its body ahead of the acknowledged parts and holds up to 64 MiB while the upload starts; the
  package documentation counts the memory.
- `Put`, `Get`, `Stat`, and `List` report `ModifiedAt` in `time.UTC`, whichever HTTP date
  format the gateway sends. `Put` takes it from a `HeadObject`, or from the write answer's
  `Date` when the `HeadObject` fails or finds another version.
- Requires `github.com/standards-lab/go-storage` v0.6.0.

[Unreleased]: https://github.com/standards-lab/go-storage/compare/s3/v0.4.0...HEAD
[v0.4.0]: https://github.com/standards-lab/go-storage/releases/tag/s3/v0.4.0
[v0.3.0]: https://github.com/standards-lab/go-storage/releases/tag/s3/v0.3.0
[v0.2.0]: https://github.com/standards-lab/go-storage/releases/tag/s3/v0.2.0
[v0.1.0]: https://github.com/standards-lab/go-storage/releases/tag/s3/v0.1.0
