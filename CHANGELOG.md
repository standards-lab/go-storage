# Changelog

All notable changes to `github.com/standards-lab/go-storage` are documented here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the module adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). This changelog covers the base module
only; each provider sub-module keeps its own.

## [Unreleased]

## [v0.9.0] - 2026-12-10

### Changed

- **Breaking:** The `go-core` requirement is v0.15.0. Its v0.13.0 changes `EventKind.Raise` to take
  an `event.RaiseOptions`, so an importer that calls it changes with this upgrade; its v0.15.0
  adds `event.EncodeJSON` and `event.DecodeJSON`. The module's own API is unchanged.
- Each package's unit tests sit in its `test/` directory as an external test package
  (`<pkg>/test/*_test.go`), `storagetest`'s included; the root package's are in `test/`. No
  exported API changes.
- The repository's check runs as step scripts in `scripts/check/` (`go.sh`, `lints.sh`), which
  `mise run check` runs in turn.
- Agent tasks live in `.agent/mise-tasks/`, loaded only by the `agent` profile (`mise.agent.toml`,
  under `MISE_ENV=agent`): one task per check step, and `test`, `vet`, and `lint`. The inline
  `build`, `test`, `vet`, and `lint` tasks are removed; a person's other tasks are unchanged.
- `mise run currency` and `mise run upgrade` run the shared `scripts/currency.sh`, the script
  go-core's and go-database's run, whose `upgrade` moves exactly what its `report` lists. It
  reports each module's go directive, its toolchain line, and its direct and Go tool requirements,
  not every indirect requirement.
- `mise run up` and `mise run down` are now `mise run blob:up` and `mise run blob:down`.

## [v0.8.0] - 2026-11-11

`storagetest.NewFake` takes its configuration as one `storagetest.Options` value, not variadic
option functions. The zero value keeps the defaults. The `go-core` requirement moves to v0.12.0,
which makes the same change to its own constructors.

### Added

- `storagetest.Options`, which configures a `Fake`. `Clock` supplies the time a `Put` stamps, in
  UTC. `PageSize` sets the page size of a `List` without a `Limit`. `Capabilities` replaces the
  default key rules, and `NoContainer` starts the Fake with no container. A nil `Clock` keeps
  `time.Now`, and a `PageSize` of 0 or less keeps 3. A `Capabilities` whose `MaxKeyLength` or
  `ValidateKey` is set replaces the default whole, so a `MaxKeyLength` with a nil `ValidateKey`
  accepts every key; one with neither set keeps the default.

### Changed

- **Breaking:** `storagetest.NewFake` takes a `storagetest.Options` in place of variadic
  `storagetest.Option` values. A call with no option passes `storagetest.Options{}`.
- **Breaking:** The `go-core` requirement is v0.12.0, which pulls its options break into an
  importer's build: `reactor.New` takes a trailing `reactor.Options` and `event.NewRecorder` an
  `event.Options` in place of variadic option values, `reactor.CancelWithin` returns a
  `time.Duration` for `reactor.Options.CancelAfter`, and `reactor.Option`, `reactor.CancelAfter`,
  `event.Option`, `event.Clock`, and `event.IDs` are removed. go-core's changelog has the
  migration from v0.11.0. The storage library calls none of them.

### Removed

- **Breaking:** `storagetest.Option` and the `WithClock`, `WithPageSize`, `WithCapabilities`, and
  `WithoutContainer` option functions, with no aliases. Set `Options.Clock`, `Options.PageSize`,
  `Options.Capabilities`, and `Options.NoContainer`.

### Migrating from v0.7.0

- **A Fake's options become one `storagetest.Options` value.** Leave a field unset for its
  default.

  ```go
  // v0.7.0
  fake := storagetest.NewFake()
  fake := storagetest.NewFake(storagetest.WithClock(clock))
  fake := storagetest.NewFake(storagetest.WithPageSize(2))
  fake := storagetest.NewFake(storagetest.WithCapabilities(caps))
  fake := storagetest.NewFake(storagetest.WithoutContainer())

  // v0.8.0
  fake := storagetest.NewFake(storagetest.Options{})
  fake := storagetest.NewFake(storagetest.Options{Clock: clock})
  fake := storagetest.NewFake(storagetest.Options{PageSize: 2})
  fake := storagetest.NewFake(storagetest.Options{Capabilities: caps})
  fake := storagetest.NewFake(storagetest.Options{NoContainer: true})
  ```

- **A zero `Capabilities` keeps the default key rules.** `WithCapabilities` with a zero
  `storage.Capabilities` cleared them, so a test that relied on that sets a `ValidateKey` that
  accepts every key instead.

- **go-core's own constructors change too.** go-core's changelog migrates `reactor.New`,
  `reactor.CancelWithin`, and `event.NewRecorder` from v0.11.0.

## [v0.7.0] - 2026-11-11

### Changed

- **Breaking:** The `go-core` requirement is v0.11.0, which pulls go-core's graph and lifecycle
  changes since v0.7.0 into an importer's build. `graph.Scope.After` is removed: a node's
  order-only edges are declared at `Define` with `graph.After`. `graph.Graph.Observe` takes a
  `func(graph.Ref)` in place of a `func(string)`. `Define`, `Value`, `Fresh`, and `Group` panic
  on a name that contains a comma or a newline. `graph.Dependency` gains a `Ref` field, so a
  `Dependency` composite literal without field names no longer compiles. A `Monitored` value's
  runtime failure ends the run as `run: <node>: <error>`, labelled with its node's name.
  `lifecycle.Coordinator.Checks` lists a check only for a value that implements both `Starter`
  and `ReadinessChecker`. An importer that relies on any of these breaks; go-core's changelog
  migrates each.
- `*Store` is a `lifecycle.ReadyStarter`, so the Coordinator still lists its `Ready` check under
  its node's name.

## [v0.6.0] - 2026-10-09

### Changed

- The contract documents that `Object.ModifiedAt` is in `time.UTC`, whatever `time.Local` is, so
  two reports of one write compare equal with `==` as well as with `Equal`.
- **Breaking:** `storagetest.Fake` stamps `ModifiedAt` in `time.UTC`, converting the reading of
  a clock injected with `WithClock`, and `Fake.LastEnsure` and `Fake.LastProbe` report their
  deadlines in `time.UTC`. They were in `time.Local`, or the injected clock's zone, before. The
  instant is unchanged.
- **Breaking:** the conformance suite asserts that every `ModifiedAt` from `Put`, `Get`, `Stat`,
  and `List` is in `time.UTC`, so a third-party provider that reports one in another zone, such
  as the fixed `GMT` zone `time.Parse` gives an RFC 1123 date, passed v0.5.0's suite but fails
  this one.
- The `go-core` requirement is v0.7.0, whose logger writes each record's time in `time.UTC`,
  whatever `time.Local` is.

## [v0.5.0] - 2026-10-08

### Changed

- **Breaking:** The `go-core` requirement is v0.6.0. An importer still on `lifecycle.Service`,
  `Add`, or stages breaks, since the requirement pulls v0.6.0 into its build.
- `*Store` joins a graph-backed `lifecycle.Coordinator` as a node's value: the Coordinator
  infers from its methods that it is a `Starter`, a `Stopper`, and a `ReadinessChecker`, so it
  needs no adapter. Under the Coordinator, `Shutdown` also follows a failed `Start`, which
  `Store` already handles safely.

## [v0.4.0] - 2026-09-30

### Added

- `Config.ReadIdleTimeout` (`read_idle_timeout`, overridden by `<PREFIX>_STORAGE_READ_IDLE_TIMEOUT`)
  bounds each read of a `Get`'s body, 30 seconds by default. A read that returns nothing within it
  cancels the `Get`'s request and fails with `ErrUnavailable`. The clock runs only while a read is
  in progress, so a caller may read at its own pace.

### Changed

- `Store.Get` hands the provider a context derived from the caller's, which closing the body
  cancels, so the provider's request ends when the caller is done with the body.

## [v0.3.0] - 2026-09-30

### Added

- `Config.Finalized` reports whether the last `Finalize` succeeded, so a provider's constructor can
  detect an unfinalized configuration. A copy of a finalized `Config` stays finalized; a decoded
  `Config` that was never finalized, or one whose `Finalize` failed, is not.
- `storagetest.Fake.SetDown` starts or ends the Fake's outage.

### Changed

- The `go-core` requirement is v0.5.0.
- **Breaking:** `Store.Shutdown` is terminal. `Start` after `Shutdown` returns `ErrNotReady` without
  calling the provider. A `Shutdown` that lands while `Start` runs leaves the store not started:
  `Start` returns `ErrNotReady`, even when the closed client then fails, and it skips the probe
  when the client was closed while `Start` ensured the container.
- **Breaking:** `Store.Put` checks the key with the provider's `Capabilities().ValidateKey` and
  returns its error before the provider sees the key. A nil `ValidateKey` accepts every key.
  `Store.Put` also rejects a negative `PutOptions.Size`.
- **Breaking:** a `Put` without a `ContentType` stores and reports `application/octet-stream`.
  `storagetest.Fake` does so, and the conformance suite checks the `ContentType` of every `Put`,
  `Get`, and `Stat` it makes.
- **Breaking:** `storagetest.Fake`'s exported `Down` field is replaced by `SetDown`.
- **Breaking:** the conformance suite fails a missing key whose error also matches
  `ErrContainerNotFound` or `ErrUnavailable`, so a provider that passed v0.2.1's suite may fail
  this one.
- Every `Config` validation error has the form `storage: <field> <problem>`.
- The package documentation states each contract fact once, beside the symbol it governs, and
  each package comment lists the package's exports.

### Fixed

- Once the caller's context is done, `Store.Start` reports a failure as an error that `errors.Is`
  matches to that context's error, not as `ErrUnavailable`, even when the provider classified the
  failure as `ErrUnavailable`.
- `Config.Merge` copies `Options` before writing, so an overlay never reaches a map the caller
  shares.
- `storagetest.WithPageSize` with 0 or less keeps the default page size, where `Fake.List` used
  to panic.
- `storagetest.Fake.Put` reads the body and records the call before it reports an outage or a
  missing container, as its documentation states.

## [v0.2.1] - 2026-09-29

### Added

- Provider options take environment overrides, so a deployment can tune a provider without a
  configuration file. Each `<PREFIX>_STORAGE_OPTIONS_<KEY>` variable sets the option named by the
  lower-cased `KEY`, replacing the configured value: `APP_STORAGE_OPTIONS_MAX_RETRIES` sets
  azureblob's `max_retries`. `KEY` consists of upper-case letters, digits, and underscores.
  `Env.Options` records the `<PREFIX>_STORAGE_OPTIONS` prefix. The provider parses the value when
  it is constructed, so a malformed value fails there, not in `Finalize`.

## [v0.2.0] - 2026-09-29

### Added

- `ErrContainerNotFound` — the sentinel for a missing container. Probe and every object
  operation, `Delete` included, return it while the configured container does not exist, and it
  never matches `ErrNotFound`, so a consumer can tell an absent object from a lost container.
- `storagetest.RunMissingContainer` — the conformance check a provider runs against a client wired
  to a container that does not exist. It creates nothing.

### Changed

- **Breaking:** a missing container no longer matches `ErrNotFound`. `storagetest.Fake` reports it
  as `ErrContainerNotFound` wrapping `ErrNoSuchContainer`, and providers classify it the same way.

## [v0.1.0] - 2026-09-18

### Added

- `Client` — the standard-tier interface over the five object operations Azure Blob and S3
  share (`Put`, `Get`, `Stat`, `Delete`, `List`), plus `EnsureContainer`, `Probe`, and
  `Capabilities`, with the `Object`, `Blob`, `PutOptions`, `GetOptions`, `ListOptions`, and
  `Page` types. It has no conditional writes and no object metadata beyond `ContentType`.
- `Client.EnsureContainer` — creates the configured container and succeeds when it already
  exists. It is idempotent and never deletes or reconfigures an existing container.
- `Store.EnsureContainer` — delegates to the provider under the caller's context with no
  readiness check, so a container deleted while the process runs can be recovered.
  `Store.Container` returns the configured container name.
- `Capabilities` — the key constraints a provider declares: a maximum length and a `ValidateKey`
  function.
- `ErrNotFound`, `ErrTooLarge`, `ErrNotReady`, and `ErrUnavailable` — the error sentinels a
  provider classifies into, wrapped in the dual form so `errors.Is` classifies while the
  provider's error stays recoverable.
- `Config` — the container, endpoint, account, key, options, size bound, page size, and probe
  timeout, on go-core's Merge-and-Finalize contract, with `Env` and `NewEnv` composing the
  override names. `Container` is the one required field. `MaxObjectSize` and `ListPageSize` have
  no default, and `RequestTimeout` defaults to 10 seconds.
- `Store` — the lifecycle wrapper that implements `Client`: an `EnsureContainer` and then a probe
  at `Start`, both under one context bounded by `RequestTimeout`, a live bounded probe in
  `Ready`, a `Shutdown` that closes the provider at most once, `ErrNotReady` from every
  object operation outside the started window, the configured page size on a `List` with no
  limit, and the `MaxObjectSize` bound on `Put` through a reader that fails on the first byte
  past it.
- The atomic `Put` contract. `Client.Put` is all or nothing: on any error nothing is written at
  the key and an existing object is unchanged, and on success the object holds exactly the
  bytes the body yielded through EOF. A `PutOptions.Size` greater than 0 must equal the body's
  length, and a body that is shorter or longer is an error that stores nothing. `Store.Put`
  enforces a declared `Size` on the body whether or not a bound is configured: a short body ends
  in an error wrapping `io.ErrUnexpectedEOF` and a long one fails on the first byte past
  `Size`, so the provider sees a read failure before it can commit. The bound is the inner
  reader, so a body past a `Size` equal to the bound still reports `ErrTooLarge`.
- `Object.ETag` is an HTTP entity tag: a quoted string, optionally prefixed `W/`, identical
  across `Put`, `Get`, `Stat`, and `List` for one version of an object.
- `storagetest` — the test support package. `Fake` is an in-memory `Client` for a consumer's
  hermetic tests, with an outage toggle, a container that `DropContainer` removes and
  `EnsureContainer` recreates, injected `Put` failures, and observation of the calls it received.
  `Run` is the conformance suite a provider runs against its own `Client`: it writes every key
  under a random prefix and deletes what it wrote, so it runs against a shared container.
- `storagetest` cases for the atomic `Put` contract and the entity-tag form. `PutBodyFailsMidway`
  and `PutSizeMismatch` assert that a body which fails partway and a `Size` that disagrees
  with the body each return an error, after which a fresh key is absent and an existing key
  holds its previous bytes, content type, and ETag. Every reported ETag is asserted to be in
  entity-tag form and equal across `Put`, `Get`, `Stat`, and `List`. `Fake` enforces `Size`
  and reports a quoted ETag.

[Unreleased]: https://github.com/standards-lab/go-storage/compare/v0.9.0...HEAD
[v0.9.0]: https://github.com/standards-lab/go-storage/releases/tag/v0.9.0
[v0.8.0]: https://github.com/standards-lab/go-storage/releases/tag/v0.8.0
[v0.7.0]: https://github.com/standards-lab/go-storage/releases/tag/v0.7.0
[v0.6.0]: https://github.com/standards-lab/go-storage/releases/tag/v0.6.0
[v0.5.0]: https://github.com/standards-lab/go-storage/releases/tag/v0.5.0
[v0.4.0]: https://github.com/standards-lab/go-storage/releases/tag/v0.4.0
[v0.3.0]: https://github.com/standards-lab/go-storage/releases/tag/v0.3.0
[v0.2.1]: https://github.com/standards-lab/go-storage/releases/tag/v0.2.1
[v0.2.0]: https://github.com/standards-lab/go-storage/releases/tag/v0.2.0
[v0.1.0]: https://github.com/standards-lab/go-storage/releases/tag/v0.1.0
