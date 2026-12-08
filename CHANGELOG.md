# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Trademark notice for DigitalOcean

## [0.1.2] - 2026-12-02

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-27

### Added

- DigitalOcean over its official API v2 (HTTPS, personal access token in
  `Authorization: Bearer`): the account (usage and balance of the month,
  account balance in US dollars, alert policies enabled, status), the droplets
  (running, status, public IPv4) and the uptime checks (up, status, uptime over
  30 days), as devices of the Discovery.
- Token refused (401 of DigitalOcean on the droplet list): 16-bit salted mark
  in /data, never tried again until a new token or the Test button. A 401/403
  on any other route is never a refusal.
- Droplet buttons: Power on allowed; Shut down, Force power off and Reboot off
  by default. Decided on a fresh read, checked again right before sending, one
  per droplet per 15 s; Power on refused 1 min after a stop (guard written to
  /data before sending); done only once a later read shows it. Never a
  creation, resize, rebuild nor deletion.
- Quota followed (`ratelimit-*` headers against the Date of DigitalOcean): only
  the droplets under 20 % left, reads wait under 25 requests; 429/5xx pause
  (Retry-After, else the quota reset, at least 1 min, doubling to 6 h) kept in
  /data; the last read paces a
  restart.

### Fixed

- Review r1: account and team ids as the OpenAPI shows them (40 characters
  without dashes) are taken; an action answered 2xx with a body not understood
  is "sent, without confirmation" with follow-up reads; a second stop no
  longer cancels the first; a Reboot without an answer is said impossible to
  confirm; a reconnection sends the fresh values again; docs on the 429 pause
  and on billing made exact.

[Unreleased]: https://github.com/LM1LC3N7/gladys-digitalocean/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-digitalocean/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-digitalocean/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-digitalocean/releases/tag/v0.1.1
