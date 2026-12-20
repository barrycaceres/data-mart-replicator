# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
[markdownlint](https://dlaa.me/markdownlint/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed in Unreleased

- `AbstractMessageConsumer.getMessageCount()` threw a
  `NullPointerException` instead of returning `null` when nothing was
  pending and the queue count could not be determined. Its conditional mixed
  `Long` and `long`, so Java unboxed the `null` queue count. On Windows a
  busy SQLite database (`SQLITE_BUSY`) made `SQLConsumer` report an unknown
  count, so `SzReplicator.waitUntilIdle()` failed intermittently there.
  `waitUntilIdle()` now treats an unknown count as not idle and keeps
  polling.

## [2.2.0] - 2026-12-18

### Changed in 2.2.0

- Dependencies rolled forward as part of moving the four Senzing Java
  repositories out of `senzing-garage`:
  - `senzing-commons` 4.0.4 -> 4.0.7
  - `sz-sdk-auto` 1.1.1 -> 1.1.2
  - `netty-bom` 4.2.21.Final -> 4.2.22.Final
  - `embedded-postgres` 2.2.2 -> 2.2.3
  - `exec-maven-plugin` 3.6.4 -> 3.8.0
- The `embedded-postgres-binaries-*` pin on the 14.x line is now documented
  in `pom.xml` as deliberate. This project must keep working against older
  PostgreSQL servers, so its tests run against the oldest version still
  supported. Nothing in the pom said so, which invited it being read as
  drift and "helpfully" relaxed.
- The shaded server jar is now attached to the GitHub release. It has never
  been published to Maven Central and still is not -- the shade plugin
  writes it through `<outputFile>` and no `build-helper:attach-artifact`
  hook exists -- but until now the only way to get one was to build it. The
  release sequence is now written down in `RELEASING.md`, and an
  `attach-server-jar` workflow fills the asset in as a backstop if a release
  is published without it.
- `spotbugs:check` is bound to the `verify` phase rather than `validate`,
  so it analyzes compiled classes. Bound to `validate` it ran before
  compilation and reported nothing, which is why the findings below had
  never surfaced. `failThreshold` is set to `High`.
- **No class declares `java.io.Serializable` any more.** All 28 that did
  have had it removed.

  Four of them could never have honored it. `SzReportEntity` holds a map
  keyed by `com.senzing.sdk.SzRecordKey`, a Java record in the Senzing SDK
  that does not implement `Serializable`, and `SzEntitiesPage`,
  `SzRelationsPage` and `SzReportRelation` reach it transitively.
  Serializing a populated instance of any of them threw
  `NotSerializableException`; only an empty one ever succeeded.

  The other 24 were serializable in principle, but nothing ever used it.
  This project performs no Java serialization at all -- there is no
  `ObjectInputStream` or `ObjectOutputStream` anywhere, and the only
  `readObject`/`writeObject` calls are `javax.json`. These models are
  serialized as JSON by Jackson, which does not require
  `java.io.Serializable`. Use the JSON representation.

  Removing it everywhere rather than only where it was broken keeps the
  package consistent and matches the rest of the codebase:
  `senzing-commons-java`, `sz-sdk-java-auto`, `sz-sdk-java-grpc` and the
  Senzing SDK itself declare no `Serializable` classes between them.

  The 21 `testSerializable` methods that asserted the marker are removed
  with it. None of them ever serialized anything -- each asserted only
  `instanceof java.io.Serializable`, so they tested the declaration
  rather than the capability. `SzReportEntityTest` is the clearest case:
  it built an empty entity, asserted the marker, and passed, while
  serializing a populated one would have thrown.

  Exception classes are unaffected -- they inherit `Serializable` from
  `Throwable` and keep their `serialVersionUID`.
  `ReportsServiceExceptionTest.testSerializableCompatibility()` is
  retained, because what it asserts is still true.

- Dependency and action updates, rolled up from the pending Dependabot
  pull requests rather than merged separately:

  | Dependency                                            | From     | To       |
  | ----------------------------------------------------- | -------- | -------- |
  | `com.linecorp.armeria:armeria-bom`                    | 1.42.0   | 1.43.1   |
  | `com.fasterxml.jackson:jackson-bom`                   | 2.22.4   | 2.23.0   |
  | `org.xerial:sqlite-jdbc`                              | 3.53.4.0 | 3.54.1.0 |
  | `io.zonky.test.postgres:embedded-postgres-binaries-*` | 14.24.0  | 14.25.0  |
  | `actions/setup-java`                                  | v6.1.0   | v6.3.0   |
  | `actions/create-github-app-token`                     | v3.3.0   | v3.4.0   |
  | `actions/dependency-review-action`                    | v5.0.0   | v5.0.1   |

  Dependabot had raised the embedded-postgres bump for the `linux-arm64v8`
  binaries only. The `darwin-arm64v8` binaries are bumped to match, since
  14.25.0 is published for both and leaving them apart would have run the
  embedded-postgres tests against different server versions per platform.

- Fixed two dead local stores and one redundant null check reported by
  SpotBugs at `High`: an unused `abortedCount` local shadowing the field
  in `TaskGroup.checkCompletion()`, and a null check in
  `SzReportStatistic.Formatter.format()` on a line only reachable when the
  value is non-null.
- Added `spotbugs-exclude.xml`, matching the file
  `senzing-commons-java` and `sz-sdk-java-grpc` already use. It holds one
  entry: the `rs = close(rs)` idiom in
  `RefreshEntityHandler.orphanRemovedRecords()`. SpotBugs is right that
  the store is never read again and wrong that it is pointless -- closing
  and nulling in one step keeps the variable from naming a closed
  resource, which a bare `close(rs)` would only do until someone added a
  line below it.

## [2.1.0] - 2026-12-09

### Changed in 2.1.0

- **Requires Senzing 4.4.0 or later** (2.0.x supported 4.3.0). The
  `sz-sdk-auto` 1.1.x line requires `sz-sdk` 4.4.0, whose native JNI
  layer changed from 4.3.0, so the `sz-sdk` dependency range is now
  `[4.4.0,4.99999999.99999999]`. Deployments on Senzing 4.3.x must
  stay on 2.0.1.
- Supports Senzing 4.5.0 and 4.6.0 installations. `senzing-commons`
  4.0.4 no longer requires `cfgVariant.json` (compiled into the native
  library since Senzing 4.5.0) or `defaultGNRCP.config` (no longer
  shipped since Senzing 4.6.0) when locating the Senzing installation;
  with earlier versions, locating a 4.5.0 or 4.6.0 installation failed.
- Adopted the shared
  [`java-coding-standards`](https://github.com/senzing-garage/java-coding-standards)
  0.8.0 as the `.java-coding-standards` submodule (checkstyle
  configuration, formatter, editor integration and FAQ server) and
  reformatted the sources under it. No behavioral change. Removed the
  local copies it replaces: `checkstyle.xml`,
  `checkstyle-suppressions.xml`, `.vscode/java-formatter.xml` and the
  scripts under `.claude/`.
- Updated dependencies:
  - Updated `senzing-commons` from version `4.0.1` to `4.0.4`
  - Updated `sz-sdk-auto` from version `1.0.1` to `1.1.1`
  - Updated `postgresql` from version `42.7.11` to `42.7.14`
  - Updated `sqlite-jdbc` from version `3.53.1.0` to `3.53.4.0`
  - Updated Amazon `sqs` from version `2.44.10` to `2.57.8`
  - Updated `amqp-client` from version `5.30.0` to `5.37.0`
  - Updated `jackson-bom` from version `2.21.4` to `2.22.4`
  - Updated `armeria-bom` from version `1.39.0` to `1.42.0`
  - Updated `netty-bom` from version `4.2.15.Final` to `4.2.19.Final`
  - Updated `junit-jupiter` from version `6.1.0` to `6.1.3`
  - Updated `slf4j-api` and `slf4j-simple` from version `2.0.18` to
    `2.0.20`
  - Updated the embedded PostgreSQL test binaries from version
    `14.22.0` to `14.24.0`
- Updated build plugins: `maven-compiler-plugin` `3.16.0`,
  `maven-surefire-plugin` `3.6.1`, `jacoco-maven-plugin` `0.8.16`,
  `spotbugs-maven-plugin` `4.10.5.0`, `exec-maven-plugin` `3.6.4` and
  `central-publishing-maven-plugin` `0.12.0`.

## [2.0.1] - 2026-06-17

### Changed in 2.0.1

- Updated dependencies:
  - Updated `senzing-commons` from version `4.0.0` to `4.0.1`
  - Updated `sz-sdk-auto` from version `0.5.1` to `1.0.1`
  - Updated `armeria-bom` from version `1.38.0` to `1.39.0`
  - Updated `netty-bom` from version `4.2.13.Final` to `4.2.15.Final`
    to address netty CVEs reported by Trivy (CVE-2026-44893,
    CVE-2026-44249, CVE-2026-45416, CVE-2026-45674, CVE-2026-47691,
    CVE-2026-48059, CVE-2026-50010 [HIGH]; CVE-2026-45673,
    CVE-2026-47244, CVE-2026-48043, CVE-2026-50560 [MEDIUM]).
  - Updated `sqlite-jdbc` from version `3.53.0.0` to `3.53.1.0`
  - Updated Amazon `sqs` from version `2.43.0` to `2.44.10`
  - Updated `junit-jupiter` from version `6.0.3` to `6.1.0`
  - Updated `slf4j-api` and `slf4j-simple` from version `2.0.17` to `2.0.18`

## [2.0.0] - 2026-05-15

### Changed in 2.0.0

- Promoted the 2.x line out of beta to the 2.0.0 general-availability
  release. This release targets the Senzing 4.x SDK and requires
  Senzing 4.3.0 or later.
- Removed the "under construction" disclaimer from the README and
  modernized the build and usage documentation to reflect Senzing 4.x
  (`--core-settings`, OpenJDK 17, Maven 3.8+).
- Adopted comprehensive Java coding standards (Allman braces for
  type and method definitions, 80-character line limit, escape-aware
  Javadoc reflow) enforced via the `-Pcheckstyle` Maven profile.
- Updated dependencies:
  - Updated `senzing-commons` from version `4.0.0-beta.3.0` to `4.0.0`
  - Updated `sqlite-jdbc` from version `3.51.3.0` to `3.53.0.0`
  - Updated `postgresql` from version `42.7.10` to `42.7.11`
  - Updated Amazon `sqs` from version `2.42.40` to `2.43.0`
  - Updated `amqp-client` from version `5.29.0` to `5.30.0`
  - Updated `netty-bom` from version `4.2.12.Final` to `4.2.13.Final`
    to address multiple netty CVEs reported by Trivy (CVE-2026-42579,
    CVE-2026-42580, CVE-2026-42581, CVE-2026-42584, CVE-2026-42585,
    CVE-2026-42587 [HIGH]; CVE-2026-41417 [MEDIUM]; CVE-2026-42578
    [LOW]).

### Removed in 2.0.0

- **Breaking change (from 1.x)**: Removed the legacy Senzing 3.x
  initialization options. Users upgrading from a 1.x release must
  replace these with the unified `--core-settings` option:
  - `--ini-file <ini-file-path>` (with environment variable
    `SENZING_ENGINE_CONFIGURATION_INI_FILE`) — Senzing 4.x no longer
    supports INI-based initialization.
  - `--init-file <json-init-file>` (with environment variable
    `SENZING_ENGINE_CONFIGURATION_JSON_FILE`) — replaced by
    `--core-settings {file-path}`.
  - `--init-json <json-init-text>` (with environment variable
    `SENZING_ENGINE_CONFIGURATION_JSON`) — replaced by
    `--core-settings {json-text}`. The
    `SENZING_ENGINE_CONFIGURATION_JSON` environment variable is
    still honored as a fallback.
  - The new option also supports the `SENZING_TOOLS_CORE_SETTINGS`
    environment variable as the primary environment binding.

## [2.0.0-beta.2.4] - 2026-04-06

### Changed in 2.0.0-beta.2.4

- Updated dependencies:
  - Updated `netty-bom` from version `4.2.10.Final` to `4.2.12.Final`
  - Updated `senzing-commons` from version `4.0.0-beta.2.1` to `4.0.0-beta.3.0`
  - Updated Amazon `sqs` from version `2.42.18` to `2.42.28`
  - Updated `embedded-postgres-binaries-darwin-arm64v8` from version `14.20.0` to `14.22.0`

## [2.0.0-beta.2.3] - 2026-04-03

### Changed in 2.0.0-beta.2.3

- Replaced the primitive match key reversal parser in `SzRelationship.getReverseMatchKey()`
  with an escape-aware implementation that correctly handles:
  - Escaped special characters in REL_POINTER role values (e.g., `Global\:Parent`)
  - Combined discovered and disclosed match key components
    (e.g., `+NAME+ADDRESS+REL_POINTER(HUSBAND:WIFE)`)
  - Multiple REL_POINTER components in a single match key
  - Domain-named role-bearing components (e.g., `+EMPLOYMENT(EMPLOYER:EMPLOYEE)`)
- Removed `SZ_INCLUDE_MATCH_KEY_DETAILS` flag from entity retrieval in
  `RefreshEntityHandler` for improved performance — match key details are no
  longer needed since we parse the `MATCH_KEY` string directly.
- Bumped minimum `sz-sdk` version from `4.1.0` to `4.3.0` to require the
  engine's match key escaping fix.
- Added integration tests (`SzMatchKeyReversalIntegrationTest`,
  `SzComplexDisclosedRelTest`) that verify match key reversal against the
  engine's own output from both entity perspectives.
- Added test data (`complex-disclosed-rel-test.jsonl`) for COUNTY_MARRIAGES
  and COUNTY_DIVORCE_FILINGS data sources exercising combined discovered and
  disclosed relationship match keys.

## [2.0.0-beta.2.2] - 2026-03-23

### Changed in 2.0.0-beta.2.2

- Fixed `SQLiteUri.parse()` to handle file paths containing spaces on non-Windows
  platforms (e.g.: macOS `~/Library/Application Support/`). Previously, the
  non-Windows code path routed through `java.net.URI` which rejected unencoded
  spaces with `URISyntaxException`.
- Fixed `SQLiteUri.toString()` to emit raw file paths without URL encoding on
  non-Windows platforms. Previously, `urlEncodeUtf8()` encoded spaces as `+`
  (form-encoding) which is invalid for URI paths and not recognized by the
  native Senzing engine.
- Added path validation in `SQLiteUri.parse()` for non-Windows paths to reject
  backslashes and require absolute (`/`) or explicitly relative (`./`, `../`)
  path prefixes.
- Added unit tests for non-Windows file paths containing spaces.
- Updated macOS (Darwin) CI workflow and test JVM script to use `/opt/homebrew/lib`
  in `DYLD_LIBRARY_PATH` for Apple Silicon (ARM64) Homebrew libraries.
- Updated Java code style and formatting settings (`checkstyle.xml`,
  `.vscode/java-formatter.xml`, `.vscode/settings.json`).
- Updated dependencies:
  - Updated `jackson-bom` from version `2.21.0` to `2.21.2`
  - Updated `armeria-bom` from version `1.36.0` to `1.37.0`
  - Updated `netty-bom` from version `4.2.9.Final` to `4.2.10.Final`
  - Updated `sqlite-jdbc` from version `3.51.1.0` to `3.51.3.0`
  - Updated `postgresql` from version `42.7.9` to `42.7.10`
  - Updated `amqp-client` from version `5.28.0` to `5.29.0`
  - Updated Amazon `sqs` from version `2.41.22` to `2.42.18`
  - Updated `embedded-postgres` from version `2.2.0` to `2.2.2`
  - Removed explicit version for `jackson-datatype-joda` (now managed by `jackson-bom`)
  - Updated `maven-resources-plugin` from version `3.4.0` to `3.5.0`
  - Updated `maven-shade-plugin` from version `3.6.1` to `3.6.2`
  - Updated `maven-surefire-plugin` from version `3.5.4` to `3.5.5`

## [2.0.0-beta.2.1] - 2026-02-26

### Changed in 2.0.0-beta.2.1

- Minor fix for a unit test to address race condition
- Updated `sz-sdk-java-auto` to version `0.5.1`
- Updated `armeria-bom` to version `1.36.0`

## [2.0.0-beta.2.0] - 2026-02-18

### Changed in 2.0.0-beta.2.0

- Implemented full-blown unit tests including end-to-end tests.
- Fixed data-drift and error handling bugs uncovered via unit tests.
- Updated dependencies

## [2.0.0-beta.1.4] - 2026-01-07

### Changed in 2.0.0-beta.1.4

- Updated dependencies
- Fixed linting issues

## [2.0.0-beta.1.3] - 2025-12-19

### Changed in 2.0.0-beta.1.3

- Replaced parsing of `MATCH_LEVEL` (Senzing 3.x) with `MATCH_LEVEL_CODE` (Senzing 4.x)
- Introduced `SzMatchLevelCode` enum class to support parsing `MATCH_LEVEL_CODE`
- Updated report services to allow the inclusion or omission of trailing slash on many endpoints

## [2.0.0-beta.1.2] - 2025-12-10

### Changed in 2.0.0-beta.1.2

- Changed `SqsUri` to `SQSUri`
- Changed `SqliteUri` to `SQLiteUri`
- Changes to `SQLiteUri` to support multiple in-memory databases.

## [2.0.0-beta.1.1] - 2025-12-05

### Changed in 2.0.0-beta.1.1

- Modified `SQLiteUri` to handle Windows paths with drive letters and back-slashes
  as path separators in the URI even these are NOT standard URI's. This was done
  because such URI's are supported by the underlying Senzing engine in the
  initialization settings and therefore need to be handled when encountered.

## [2.0.0-beta.1.0] - 2025-12-03

### Changed in 2.0.0-beta.1.0

- Changed source code level to Java 17
- Changed dependency on `g2-sdk-java` to `sz-sdk-java`
- Converted for new Java SDK's from 4.x
- Modified to produce both a standard JAR and an executable server JAR
- Incorporated reporting code that was previously in `senzing-poc-server`
- Known Issues:
  - Missing unit tests on all data mart code (only some unit tests on listener code). This issue is
    inherited from version 1.x which was manually tested, but will be rectified before release of 2.0.0.

## [1.2.4] - 2025-10-23

### Changed in 1.2.4

- Updated dependencies:
  - Updated `senzing-commons-java` dependencies from version `3.3.6` to `3.3.7`
  - Updated `jackson-xxxx` dependencies from version `2.19.2` to `2.20.0`
  - Updated `junit-jupiter` from version `5.13.4` to `5.14.0`
  - Updated `amqp-client` from version `5.26.0` to `5.27.0`
  - Updated Amazon `sqs` from version `2.32.19` to `2.35.11`

## [1.2.3] - 2025-08-12

### Changed in 1.2.3

- Fixed compile-time warnings.
- Updated dependencies:
  - Updated `senzing-commons-java` dependencies from version `3.3.4` to `3.3.6`
  - Updated `jackson-xxxx` dependencies from version `2.19.0` to `2.19.2`
  - Updated `junit-jupiter` from version `5.13.1` to `5.13.4`
  - Updated `sqlite-jdbc` from version `3.42.0.1` to `3.50.3.0`
  - Updated `amqp-client` from version `5.25.0` to `5.26.0`
  - Updated `jaxb-impl` from version `2.3.1` to `2.3.9`
  - Updated `javassist` from version `3.27.0-GA` to `3.30.2-GA`
  - Updated Amazon `sqs` from version `2.31.59` to `2.32.19`

## [1.2.2] - 2025-06-09

### Changed in 1.2.2

- Updated dependencies:
  - Updated `senzing-commons-java` dependencies from version `3.3.3` to `3.3.4`
  - Updated `postgresql` dependency from version `42.7.5` to `42.7.6`
  - Updated `jackson-xxxx` dependencies from version `2.18.3` to `2.19.0`
  - Updated `junit-jupiter` from version `5.12.2` to `5.13.1`
  - Updated Amazon `sqs` from version `2.31.22` to `2.31.59`

## [1.2.1] - 2025-04-16

### Changed in 1.2.1

- Updated dependencies:
  - Updated `senzing-commons-java` dependencies from version `3.3.2` to `3.3.3`
  - Updated `postgresql` dependency from version `42.7.4` to `42.7.5`
  - Updated `jackson-xxxx` dependencies from version `2.18.2` to `2.18.3`
  - Updated `junit-jupiter` from version `5.11.3` to `5.12.2`
  - Updated Amazon `sqs` from version `2.29.26` to `2.31.22`
  - Updated `amqp-client` dependencies from version `5.23.0` to `5.25.0`
  - Updated `slf4j-xxxxx` dependencies from version `2.0.16` to `2.0.17`
  - Updated `jaxb-core` dependencies from version `3.0.0` to `3.0.2`
  - Updated `maven-surefire-plugin` from version `3.5.2` to `3.5.3`
  - Updated `maven-compiler-plugin` from version `3.13.0` to `3.14.0`
  - Updated `maven-javadoc-plugin` from version `3.11.1` to `3.11.2`

## [1.2.0] - 2024-12-12

### Changed in 1.2.0

- Merged in `senzing-listener` code.

## [1.1.6] - 2024-12-06

### Changed in 1.1.6

- Updated `senzing-commons` dependency from version `3.3.0` to `3.3.2`
- Updated `senzing-listener` dependency from version `1.0.0` to `1.0.2`
- Updated `jackson-xxxxx` dependencies from version `2.18.0` to `2.18.2`
- Updated `amqp-client` dependency from version `5.22.0` to `5.23.0`
- Updated Amazon `sqs` dependency from version `2.28.17` to `2.29.26`
- Updated `junit-jupiter` dependency from version `5.11.2` to `5.11.3`
- Updated `maven-javadoc-plugin` dependency from version `3.10.1` to `3.11.1`

## [1.1.5] - 2024-10-08

### Changed in 1.1.5

- Updated `senzing-commons` dependency from version `3.3.0` to `3.3.1`
- Updated `senzing-listener` dependency from version `1.0.0` to `1.0.1`
- Updated `jackson-xxxxx` dependencies from version `2.17.2` to `2.18.0`
- Updated `amqp-client` dependency from version `5.21.0` to `5.22.0`
- Updated Amazon `sqs` dependency from version `2.26.27` to `2.28.17`
- Updated `slf4j-xxxxx` dependencies from version `2.0.13` to `2.0.16`
- Updated `junit-jupiter` dependency from version `5.10.3` to `5.11.2`
- Updated `postgresql` dependency from version `42.7.3` to `42.7.4`
- Updated `maven-javadoc-plugin` dependency from version `3.8.0` to `3.10.1`

## [1.1.4] - 2024-08-02

### Changed in 1.1.4

- Updated `senzing-listener` dependency from version `0.5.9` to `1.0.0`
- Updated `jackson-annotations` dependency from version `2.17.1` to `2.17.2`
- Updated `jackson-databind` dependency from version `2.17.1` to `2.17.2`
- Updated `jackson-core` dependency from version `2.17.1` to `2.17.2`
- Updated `jackson-module-jaxb-annotations` dependency from version `2.17.1` to `2.17.2`
- Updated `jackson-datatype-joda` dependency from version `2.17.1` to `2.17.2`
- Updated `junit-jupiter` dependency from version `5.10.2` to `5.10.3`
- Updated Amazon `sqs` dependency from version `2.26.4` to `2.26.27`
- Updated `maven-javadoc-plugin` dependency from version `3.7.0` to `3.8.0`

## [1.1.3] - 2024-06-20

### Changed in 1.1.3

- Updated `senzing-commons-java` dependency from version `3.2.0` to `3.3.0`
- Updated `senzing-listener` dependency from version `0.5.7` to `0.5.9`
- Updated `postgresql` dependency from version `42.7.2` to `42.7.3`
- Updated `jackson-annotations` dependency from version `2.16.1` to `2.17.1`
- Updated `jackson-databind` dependency from version `2.16.1` to `2.17.1`
- Updated `jackson-core` dependency from version `2.16.1` to `2.17.1`
- Updated `jackson-module-jaxb-annotations` dependency from version `2.16.1` to `2.17.1`
- Updated `jackson-datatype-joda` dependency from version `2.16.1` to `2.17.1`
- Updated Amazon `sqs` dependency from version `2.24.12` to `2.26.4`
- Updated `amqp-client` dependency from version `5.20.0` to `5.21.0`
- Updated `slf4j-api` dependency from version `2.0.12` to `2.0.13`
- Updated `slf4j-simple` dependency from version `2.0.12` to `2.0.13`
- Updated `maven-compiler-plugin` dependency from version `3.12.1` to `3.13.0`
- Updated `maven-source-plugin` dependency from version `3.3.0` to `3.3.1`
- Updated `maven-javadoc-plugin` dependency from version `3.6.3` to `3.7.0`
- Updated `maven-shade-plugin` dependency from version `3.5.2` to `3.6.0`

## [1.1.2] - 2024-03-21

### Changed in 1.1.2

- Updated `senzing-listener` dependency to version `0.5.7` to get fix for PostgreSQL v13.x
  when using `com.senzing.listener.communication.sql.PostgreSQLClient`.

## [1.1.1] - 2024-03-20

### Changed in 1.1.1

- Added support for PostgreSQL v13.x by changing changing `CREATE OR REPLACE TRIGGER`
  to `DROP TRIGGER` and `CREATE TRIGGER`

## [1.1.0] - 2024-03-05

### Changed in 1.1.0

- Added tracking of the "Principle" (`ERRULE_CODE`) with replicated relationships
- Added tracking of the Match Key (`MATCH_KEY`) and "Principle" (`ERRULE_CODE`)
  with replicated records
- Modified index on `sz_dm_relation` table for `related_id` + `entity_id`
- Added indexes on `sz_dm_relation` for `match_key` and `principle`
- Added indexes on `sz_dm_record` for `match_key` and `principle`
- Added tracking of Principle and Match Key variants of summary statistics
- Added configuration for `maven-compiler-plugin`
- Updated dependency versions:
  - Updated AWS dependencies to version `2.24.12`
  - Updated `maven-javadoc-plugin` to version `3.6.3`
  - Updated `senzing-listener` to version `0.5.5`
  - Updated `senzing-commons-java` to version `3.2.0`
  - Updated Jackson dependencies to version `2.16.1`
  - Updated SLF4J dependencies to version `2.0.12`

## [1.0.0] - 2023-12-08

### Changes in version 1.0.0

- Initial revision
