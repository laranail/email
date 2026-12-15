# Changelog

All notable changes to `laranail/email` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-15

### Changed -- `laravel/framework` floor raised to 13.46

- `laravel/framework` now requires `^13.46`. Releases from 13.0.0 to 13.45.x are named by security
  advisories published on 2026-11-17, 2026-11-24, 2026-12-02 and 2026-12-09, and Composer's security
  blocking refuses them, so no installation could resolve to them anyway; the constraint now says so.

### Changed

- A guard now keeps literal credentials out of the tests, and every credential the tests generate is named with a single-word purpose, so secret scanning has nothing to report. `laranail/package-tools` in `require` is now `^0.1.10`, the first release with the purpose check.
- `require` declares what `src/` uses directly: `illuminate/config` and `illuminate/container`
  (`config()`, `app()`), and `laravel/framework`, for `Illuminate\Foundation\Bus\Dispatchable` in
  `AuditEmailColumn` and the global helpers, which are defined only in
  `Illuminate/Foundation/helpers.php`. `laravel/framework` replaces every `illuminate/*` split, so an application installs nothing
  new. `tests/Unit/DeclaredRequirementsTest.php` now fails when `src/` uses an Illuminate component,
  facade or global helper that `require` does not name.

- **Breaking.** The PHP floor is `^8.5`, up from `^8.4.1`. `laranail/validation` is a
  runtime dependency (its `Contracts\Email\*` are imported across ten source files) and is
  itself `^8.5`, so the declared floor and the 8.4 CI cell were both untrue: the cell could
  not resolve. The test matrix and the PHPStan job move to 8.5 in the same change.

### Added

- `Mail::find()`, `replaceIn()` and `redact()` — a scanner over free text, with byte offsets so a
  caller redacts the right occurrence rather than the first one. It is honest about what it can
  claim: `laranail/phone`'s scanner is backed by the world's numbering plans and can reject a
  candidate on those grounds, and **there is no equivalent authority for email** — so what is here is
  a narrow pattern, every candidate re-parsed through the same `Email::parse()` the rest of the
  package uses, and a stated leniency ladder. `redact()` keeps the domain, because knowing a
  complaint came from a `gov.uk` address is often the reason the log is being read.
- `ScanLeniency` — `POSSIBLE`, `VALID` (default) and `DELIVERABLE`. `VALID` is the default because
  `ssh deploy@web-01` is a command rather than a contact; `redact()` defaults to `POSSIBLE` instead,
  because when redacting a false positive costs a blacked-out word and a false negative leaks a real
  address. `DELIVERABLE` resolves once per distinct domain per scan.
- A `scan` endpoint on the HTTP API, and `scanning.leniency` / `scanning.limit` in config.
- `Mail::report()` — the verdict on a list of any size, without holding it. `audit()` keeps every
  entry at O(n) and `each()` keeps nothing and gives up the report; this keeps only the tallies and a
  bounded sample of row indexes. No reachability, and it says so in the summary rather than leaving
  an absent `unreachable` count to be misread as "nothing was unreachable".
- `AuditEmailColumn`, a queued job that audits a whole table column in chunks and caches the report
  and its progress.
- `EmailAuditReport::duplicateCounts()`, exact where `duplicateGroups()` is a capped sample.
- `Mail::audit()` — judges a whole list in one pass, and answers two questions from it: what each
  address is, and what is wrong with the list. `domains()` is the first thing worth looking at on an
  import: one domain holding most of the rows is either a corporate export or a leak, and the two
  need very different handling.
- **Reachability over a batch is resolved per domain, not per address.** Ten thousand addresses at
  one provider cost one MX lookup rather than ten thousand. A list is overwhelmingly a handful of
  consumer providers plus a long tail, so this is the ordinary shape of the data — and it is the
  difference between batch reachability being usable and being a way to hammer a resolver. It stays
  off by default; it is the only thing here that leaves the process.
- `Mail::each()`, the same pass streamed, for a file larger than memory. Duplicate detection survives
  it; the report and the per-domain grouping do not, and are not offered there rather than offered
  badly.
- Duplicates are detected on the **canonical** address, so `alice@`, `Alice@` and `alice+news@` are
  one mailbox. `duplicateOf` points at the first row that produced it, so de-duplicating is a filter
  and the survivor is deterministically the original signup rather than the re-registration.
- An opt-in HTTP API: `analyze`, `batch` and `audit`. **Off by default** — a package that publishes
  endpoints by being installed changes an application's attack surface as a side effect of
  `composer require`. When enabled it is throttled automatically, the throttle is appended *after*
  your authentication so a rejected request does not spend its rate-limit budget, an over-sized batch
  is a 422 rather than a silent truncation, and `allow_reachability` can refuse the DNS check
  outright for an application behind a strict egress policy.
- `docs/getting-started.md`, `docs/configuration.md` and `docs/release.md`, which the package was
  missing.


- `Mail::of()` — a fluent builder over the value object, shaped deliberately like
  `laranail/phone`'s so a developer who has learned one knows the other. `canonical()` names the
  deduplication policy rather than leaving it implicit, `keepSubaddress()` opts out of it, and
  `problems()` returns everything wrong with an address at once instead of one failure per round
  trip. The MX check inside it stays off by default — it is the only thing here that leaves the
  process.
- `Mail::unique()`, which deduplicates an iterable of addresses by canonical form. What an import
  actually needs; `array_unique()` keeps all four spellings of one mailbox.
- `Email`, an address value object. Splits on the **last** `@` so a quoted local part like
  `"a@b"@example.com` parses correctly, lowercases the domain but **not** the local part
  (RFC 5321 §2.4 makes local parts case-sensitive; ignoring case is a provider policy, not the
  standard), and exposes `mailbox()`, `tag()`, `canonical()`, `isAt()` and `equals()`.
- `MaintainedDisposableDomainList` and `MaintainedRoleAccountList`, implementing
  `laranail/validation`'s contracts. Matching walks up the labels, so an entry for a domain
  catches its subdomains. A refreshed list is preferred over the bundled snapshot — unless it
  is empty, which means a truncated download rather than a world with no disposable domains.
- `CachedDnsResolver`, the production deliverability resolver: asymmetric TTLs (a positive is
  durable, a negative may be a transient outage), a configurable cache store, and a
  short-circuit for the providers most addresses belong to.
- `laranail::email.refresh-lists`, which fetches the CC0 upstream list. It refuses to write a
  result implausibly smaller than the current one, because a rate-limit page served with a 200
  would otherwise silently disable the rule.
- `Testing\FakeDnsResolver`, so a test never makes a DNS query.
- A CC0 snapshot of 8,201 disposable domains as the fallback.

### Fixed

- The README sent vulnerability reports to `opensource@simtabi.com`, the community inbox. It now names
  `security@simtabi.com`, the dedicated disclosure address.
- **The published config was never read.** The package reads `config('laranail.email.*')` and
  published its file to `config/laranail-email.php`. Laravel keys config by *filename*, so the
  published copy loaded under `laranail-email` and nothing looked there — the packaged defaults kept
  answering, and the person who edited the file had no way to tell. The provider now uses
  `laranail/package-tools`, which publishes the namespaced key to `config/laranail/email.php` *and*
  merges that file back over the defaults at boot, because Laravel does not auto-load nested config.
- Four of the eight CI legs had been failing since the repo was created, and all four were Windows:
  setup-php's extension list omitted `ext-fileinfo`, which the Linux runner enables by default and
  the Windows one does not, so `league/flysystem-local` could not resolve and composer failed before
  a test ran. The green Linux legs made it look like a flake.
- `composer rector` called `process`, which *applies* changes — on CI a check that cannot fail,
  because it fixes whatever it finds and exits 0. It is `--dry-run` now, and the script set matches
  `laranail/phone`'s.
- The feature-request issue template was a copy of `laranail/validation`'s, asking for "a rule,
  builder method, or capability for laranail/validation" and linking that repo's discussions.
- `illuminate/cache` added to `require`. `CachedDnsResolver` has always used the `Cache` facade, so
  the dependency was real and merely undeclared — it worked in an application and would have failed a
  resolve of the package on its own.

[Unreleased]: https://github.com/laranail/email/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/laranail/email/compare/v0.1.0...v0.2.0
