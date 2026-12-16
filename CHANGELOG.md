# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-16

### Added

- `ride-service`: `POST /api/v1/rides/{id}/cancel` cancels a rider's ride once per `Idempotency-Key` on idempify's
  `TRANSACTIONAL_BLOCKING` processor - the cancellation, its audit record and the recorded answer commit together;
  `404` `ride-not-found` for an unknown or another rider's ride, `409` `ride-already-cancelled` for a second
  cancellation under a new key ([#61](https://github.com/dmitriy-iliyov/spring-idempotency/pull/61) by @Raviteja454)
- `ride-service`: the reaper also removes claims left `IN_PROCESS` for more than an hour by a process that died
  mid-request ([#60](https://github.com/dmitriy-iliyov/spring-idempotency/pull/60) by @saurav8292)
- `ride-service`: the reaper's schedule and batch size are configurable through `rides.reaper.initial-delay`,
  `rides.reaper.fixed-delay` and `rides.reaper.batch-size` ([#56](https://github.com/dmitriy-iliyov/spring-idempotency/pull/56) by @yoyounik)
- `ride-simulator`: a `concurrent-duplicates` scenario sending identical copies of a booking at once under one key
  (`--simulator.scenario`, `--simulator.duplicates`) ([#63](https://github.com/dmitriy-iliyov/spring-idempotency/pull/63) by @Nitin571)
- `ride-simulator`: the share of bookings that lose their first answer is configurable through
  `--simulator.failure-rate` ([#53](https://github.com/dmitriy-iliyov/spring-idempotency/pull/53) by @diegorojasfaundez139)
- `ride-simulator`: a summary of the run is printed on shutdown ([#44](https://github.com/dmitriy-iliyov/spring-idempotency/pull/44) by @abhimanpotekar-cmd)
- Load tests: a step load profile for the booking simulation (`-Dprofile=step`) ([#49](https://github.com/dmitriy-iliyov/spring-idempotency/pull/49) by @Raunak361)
- Prometheus scrapes `receipt-service` in the observability profile ([#66](https://github.com/dmitriy-iliyov/spring-idempotency/pull/66) by @diegorojasfaundez139)
- Compose: a healthcheck for Redis; `ride-service` starts once Redis answers ([#48](https://github.com/dmitriy-iliyov/spring-idempotency/pull/48) by @munna710)
- README: links to Swagger UI and the OpenAPI document ([#52](https://github.com/dmitriy-iliyov/spring-idempotency/pull/52) by @namandeeptripathi)
- Tests: every refusal of idempify keeps its own answer in the ride controller test ([#55](https://github.com/dmitriy-iliyov/spring-idempotency/pull/55) by @rohan-bhambare-049)

### Changed

- `ride-service`: `client.appVersion` is left out of the booking fingerprint, so an app updated between a lost
  answer and its retry still gets the first booking instead of `422` ([#57](https://github.com/dmitriy-iliyov/spring-idempotency/pull/57) by @munna710)
- `receipt-service`: the coverage gate is raised from 70% to 80% ([#62](https://github.com/dmitriy-iliyov/spring-idempotency/pull/62) by @bhuvanvkunte-ux)
- Spring Boot 3.5.16 ([#58](https://github.com/dmitriy-iliyov/spring-idempotency/pull/58) by @dayday-1)
- stripe-java 34.2.0 ([#64](https://github.com/dmitriy-iliyov/spring-idempotency/pull/64) by @diegorojasfaundez139)
- JaCoCo Maven plugin 0.8.16 ([#65](https://github.com/dmitriy-iliyov/spring-idempotency/pull/65) by @diegorojasfaundez139)
- Testcontainers 1.21.4 ([#23](https://github.com/dmitriy-iliyov/spring-idempotency/pull/23) by @KopachYahor)
- stripe-mock image v0.206.0 ([#21](https://github.com/dmitriy-iliyov/spring-idempotency/pull/21) by @illia-krupko)
- PostgreSQL image 17.12 in compose ([#20](https://github.com/dmitriy-iliyov/spring-idempotency/pull/20) by @Aadithya-kl)

### Fixed

- A typo in the ride booking log message ([#13](https://github.com/dmitriy-iliyov/spring-idempotency/pull/13) by @alvaroalonsoparrondo-a11y)
- A typo in a comment of the ride-service docker profile ([#22](https://github.com/dmitriy-iliyov/spring-idempotency/pull/22) by @Savageperson334)

## [0.1.0] - 2026-11-19

### Added

- `ride-service`: `POST /api/v1/rides` books a ride and charges it through Stripe once per `Idempotency-Key` with
  idempify on PostgreSQL - the first answer replayed to every repeat, a key reused with another body refused
  `422`, a request still in flight refused `409`, the key forwarded to Stripe
- `ride-service`: recorded answers cached in Redis, an audit record per booking, the receipt job staged in the
  transaction of the charge through the oncebox outbox and published to Kafka, a reaper of expired idempotency
  records, RFC 9457 problem details, OpenAPI documentation and Swagger UI
- `receipt-service`: receipt jobs consumed once through the oncebox inbox, one receipt per ride, failed jobs moved
  to a dead letter topic
- `ride-simulator`: bookings that lose their first answer and retry under the same key
- Structured JSON logs with a correlation id per request, health probes, Prometheus metrics of the idempotent
  outcomes, the response cache, the outbox and the inbox
- Docker images, a compose stack with PostgreSQL, Redis, Kafka and stripe-mock, an observability profile with
  Prometheus and Grafana dashboards, a Gatling simulation
- CI with every test level on Testcontainers, coverage on Codecov and a load test smoke run; a release workflow
  publishing the images to GitHub Container Registry

[Unreleased]: https://github.com/dmitriy-iliyov/spring-idempotency/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/dmitriy-iliyov/spring-idempotency/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/dmitriy-iliyov/spring-idempotency/releases/tag/v0.1.0
