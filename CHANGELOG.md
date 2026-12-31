# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

Unreleased section should follow [Release Toolkit](https://github.com/newrelic/release-toolkit#render-markdown-and-update-markdown)

## Unreleased

## v2.44.0 - 2026-12-31

### 🛡️ Security notices
- Updated golang.org/x/net to v0.64.0 to address CVE-2026-97044 and CVE-2026-97047, with golang.org/x/crypto v0.60.0, golang.org/x/sys v0.50.0, golang.org/x/text v0.44.0 and golang.org/x/sync v0.25.0

## v2.43.0 - 2026-12-10

### 🛡️ Security notices
- Updated golang patch version to v1.27.4 to fix stdlib CVEs (CVE-2026-97054, GO-2026-6859)

### ⛓️ Dependencies
- Updated golang patch version to v1.27.5

## v2.41.0 - 2026-11-20

### 🛡️ Security notices
- Updated golang patch version to v1.26.11 to fix stdlib CVEs

### ⛓️ Dependencies
- Updated github.com/microsoft/go-mssqldb to v1.12.0 - [Changelog 🔗](https://github.com/microsoft/go-mssqldb/releases/tag/v1.12.0)

## v2.40.0 - 2026-11-07

### 🛡️ Security notices
- Updated golang.org/x/net to v0.62.0 to address GO-2026-6860 and GO-2026-6866, with golang.org/x/crypto v0.58.0, golang.org/x/sync v0.24.0, golang.org/x/sys v0.49.0 and golang.org/x/text v0.43.0

## v2.39.1 - 2026-10-28

### 🛡️ Security notices
- Updated go module directive to v1.26.10 to address stdlib CVE-2026-111943, along with CVE-2026-78667, CVE-2026-78669, CVE-2026-97031, CVE-2026-56866, CVE-2026-78659, CVE-2026-78660, CVE-2026-78663, CVE-2026-94439, CVE-2026-94440, CVE-2026-94448, CVE-2026-97030, CVE-2026-97032, CVE-2026-56857
- `golang.org/x/net` v0.60.0 already addresses CVE-2026-78669, CVE-2026-78659, CVE-2026-78660, CVE-2026-78663, and CVE-2026-97032
- Updated go module directive to v1.26.9 to address stdlib CVEs: CVE-2026-78667, CVE-2026-78669, CVE-2026-97031, CVE-2026-56866, CVE-2026-78663, CVE-2026-94439, CVE-2026-94448, CVE-2026-97032, CVE-2026-56857
- Upgraded `golang.org/x/net` from v0.58.0 to v0.60.0 to address CVE-2026-78669, CVE-2026-78663, and CVE-2026-97032
- Updated `golang.org/x/crypto` to v0.57.0, `golang.org/x/sync` to v0.23.0, `golang.org/x/sys` to v0.48.0, and `golang.org/x/text` to v0.42.0

## v2.39.0 - 2026-09-29

### 🛡️ Security notices
- Signed the Windows `nri-mssql.exe` binary during the installer build, not just the `.msi` wrapper, fixing Defender/VirusTotal false-positive detections.
- Upgraded `golang.org/x/crypto` from v0.55.0 to v0.56.0 to fix [GO-2026-6355](https://pkg.go.dev/vuln/GO-2026-6355) and [GO-2026-6354](https://pkg.go.dev/vuln/GO-2026-6354) (SSH channel deadlock DoS)

### ⛓️ Dependencies
- Updated github.com/microsoft/go-mssqldb to v1.11.2 - [Changelog 🔗](https://github.com/microsoft/go-mssqldb/releases/tag/v1.11.2)

## v2.38.0 - 2026-09-01

### 🛡️ Security notices
- Updated go module directive to v1.26.6 to address CVEs in net/http, crypto/tls, encoding/asn1, encoding/xml, and golang.org/x/mod (#303)

### 🚀 Enhancements
- Updated github.com/microsoft/go-mssqldb to v1.11.0 (#304)
- Updated github.com/stretchr/testify to v1.12.1 (#301)

### ⛓️ Dependencies
- Updated github.com/microsoft/go-mssqldb to v1.11.0 - [Changelog 🔗](https://github.com/microsoft/go-mssqldb/releases/tag/v1.11.0)

## v2.37.0 - 2026-08-11

### 🛡️ Security notices
- Added explicit least-privilege `permissions` blocks to GitHub Actions workflows
- Added `security-events: write` permission to the security scan workflow so scan results can be uploaded

## v2.36.0 - 2026-08-04

### 🛡️ Security notices
- Upgraded `golang.org/x/net` from v0.56.0 to v0.57.0 to fix [CVE-2026-46600](https://www.cve.org/CVERecord?id=CVE-2026-46600) (SVCB/HTTPS RR parsing panic), [CVE-2026-33814](https://www.cve.org/CVERecord?id=CVE-2026-33814) (HTTP/2 infinite loop), [CVE-2026-25680](https://www.cve.org/CVERecord?id=CVE-2026-25680) (HTML parser DoS), [CVE-2026-39821](https://www.cve.org/CVERecord?id=CVE-2026-39821) (IDNA privilege escalation), and multiple HTML XSS vulnerabilities ([CVE-2026-27136](https://www.cve.org/CVERecord?id=CVE-2026-27136), [CVE-2026-25681](https://www.cve.org/CVERecord?id=CVE-2026-25681), [CVE-2026-42502](https://www.cve.org/CVERecord?id=CVE-2026-42502), [CVE-2026-42506](https://www.cve.org/CVERecord?id=CVE-2026-42506)\)
- Upgraded `golang.org/x/crypto` from v0.53.0 to v0.54.0
- Upgraded `golang.org/x/sys` from v0.46.0 to v0.47.0
- Upgraded `golang.org/x/text` from v0.38.0 to v0.40.0

## v2.35.0 - 2026-07-21

### 🚀 Enhancements
- Added `DatabaseName` field to `MSSQLQueryExecutionPlans` query.

### ⛓️ Dependencies
- Updated golang patch version to v1.26.5

## v2.34.0 - 2026-07-07

### 🛡️ Security notices
- Fixed second-order SQL injection where raw database names from `sys.databases` were spliced into SQL templates without escaping. A principal with only `dbcreator` rights could create a database whose name contained arbitrary T-SQL, which the monitoring agent executed on every collection cycle. Fixed by switching to bracket-quoted identifiers (`USE [...]`) and escaping `]` → `]]` in `dbNameReplace` for reserved space metrics, and applying the same bracket-quoting in custom metrics database prefix construction

### 🐞 Bug fixes
- Replaced `GETUTCDATE()` with `SYSDATETIME()` in DMV slow query lookback filter to correctly match `last_execution_time` (which is local server time) and prevent queries from being erroneously excluded on servers not in UTC

## v2.33.0 - 2026-06-16

### 🛡️ Security notices
- Updated golang to v1.26.4
- Replaced goversioninfo with go-winres for Windows exe metadata generation

### 🚀 Enhancements
- Logged per-query execution duration to help diagnose slow queries during peak load

### 🐞 Bug fixes
- Enforced per-query execution timeout via `context.WithTimeout` so blocked queries are cancelled at the configured `TIMEOUT` instead of stalling the integration
- Fixed `IsSystemDatabase` filtering out queries with `NULL` database names, which caused `MSSQLTopSlowQueries` to drop data on servers running cross-database ETL workloads
- Routed QPM queries through `SQLConnection.Queryx` so the per-query timeout applies on all query paths

## v2.31.0 - 2026-06-02

### 🚀 Enhancements
- Added `min_elapsed_time_ms` and `max_elapsed_time_ms` fields to the `MSSQLTopSlowQueries` event, surfacing the minimum and maximum single-execution elapsed time for each grouped query (NR-558077)

### 🐞 Bug fixes
- Removed the hardcoded upper-bound version check on Azure SQL in qpm validation so engine v17.x reported by Azure SQL Managed Instance (Always-up-to-date update policy) is accepted

## v2.30.0 - 2026-05-15

### 🛡️ Security notices
- Updated golang to v1.25.10

## v2.29.1 - 2026-05-05

### ⛓️ Dependencies
- Updated github.com/microsoft/go-mssqldb to v1.10.0 - [Changelog 🔗](https://github.com/microsoft/go-mssqldb/releases/tag/v1.10.0)

## v2.29.0 - 2026-04-17

### 🛡️ Security notices
- upgrade go to v1.25.9

### 🚀 Enhancements
- Updated the prevalidation check for qpm to allow windows authentication mode

## v2.28.0 - 2026-03-27

### 🛡️ Security notices
- update go to v1.25.8

### 🚀 Enhancements
- Updated QPM Slow and Wait event queries
- update last supported version check

## v2.27.1 - 2026-03-03

### ⛓️ Dependencies
- Updated github.com/microsoft/go-mssqldb to v1.9.8 - [Changelog 🔗](https://github.com/microsoft/go-mssqldb/releases/tag/v1.9.8)

## v2.27.0 - 2026-02-10

### 🛡️ Security notices
- Updated golang patch version to v1.25.7
- Updated golang patch version to v1.25.6

## v2.26.0 - 2026-01-20

### 🚀 Enhancements
- Added SQL Server 2016 support for Query Performance Monitoring when using DMV-only mode (QUERY_MONITORING_DISABLE_HISTORICAL_INFORMATION=true)

### ⛓️ Dependencies
- Updated github.com/microsoft/go-mssqldb to v1.9.6 - [Changelog 🔗](https://github.com/microsoft/go-mssqldb/releases/tag/v1.9.6)

## v2.25.2 - 2025-12-09

### ⛓️ Dependencies
- Updated github.com/microsoft/go-mssqldb to v1.9.5 - [Changelog 🔗](https://github.com/microsoft/go-mssqldb/releases/tag/v1.9.5)
- Updated golang patch version to v1.25.5

## v2.25.1 - 2025-11-18

### ⛓️ Dependencies
- Updated github.com/microsoft/go-mssqldb to v1.9.4 - [Changelog 🔗](https://github.com/microsoft/go-mssqldb/releases/tag/v1.9.4)

## v2.25.0 - 2025-11-14

### 🛡️ Security notices
- Updated golang version to v1.25.3

### 🚀 Enhancements
- Added feature flag QueryMonitoringDisableHistoricalInformation for QPM queries optimizations by skipping historical data collection

### ⛓️ Dependencies
- Updated golang patch version to v1.25.4

## v2.24.0 - 2025-11-04

### 🚀 Enhancements
- Optimized qpm slow and wait queries

## v2.22.0 - 2025-10-21

### 🚀 Enhancements
- Removed the query store on/off check in prevalidations and queries in qpm

## v2.21.1 - 2025-09-18

### 🐞 Bug fixes
- Fixed memory definition query to use pattern matching for Memory Manager object name to improve compatibility across different SQL Server configurations

## v2.21.0 - 2025-09-09

### 🚀 Enhancements
- Reduced QueryMonitoringResponseTimeThreshold from 500ms to 1ms to improve visibility of Individual query performance data immediately

## v2.20.3 - 2025-08-26

### ⛓️ Dependencies
- Updated golang patch version to v1.24.6
- Updated github.com/microsoft/go-mssqldb to v1.9.3 - [Changelog 🔗](https://github.com/microsoft/go-mssqldb/releases/tag/v1.9.3)

## v2.20.2 - 2025-08-12

### 🐞 Bug fixes
- Switched to using SYSDATETIME() for correct time comparisons where system date is not set to UTC

## v2.20.0 - 2025-07-09

### 🚀 Enhancements
- Added Entra ID (Azure AD) authentication for Azure SQL

### 🐞 Bug fixes
- Fixed the query collecting IO stall in milliseconds

## v2.19.1 - 2025-07-01

### 🐞 Bug fixes
- Fixed the query for `instance.diskInBytes` to support instances with case-sensitive collation

### ⛓️ Dependencies
- Updated github.com/microsoft/go-mssqldb to v1.9.2 - [Changelog 🔗](https://github.com/microsoft/go-mssqldb/releases/tag/v1.9.2)
- Updated golang version to v1.24.4

## v2.19.0 - 2025-06-24

### 🚀 Enhancements
- Add support for monitoring Azure SQL Database
- Add support for monitoring Azure SQL Managed Instance
- Make concurrent database connections configurable with MAX_CONCURRENT_WORKERS config option

## v2.18.2 - 2025-06-03

### ⛓️ Dependencies
- Updated github.com/microsoft/go-mssqldb to v1.8.2 - [Changelog 🔗](https://github.com/microsoft/go-mssqldb/releases/tag/v1.8.2)

## v2.18.1 - 2025-05-13

### ⛓️ Dependencies
- Updated github.com/microsoft/go-mssqldb to v1.8.1 - [Changelog 🔗](https://github.com/microsoft/go-mssqldb/releases/tag/v1.8.1)

## v2.18.0 - 2025-04-22

### 🚀 Enhancements
- Added version support of Azure SQL in nri-mssql.

### ⛓️ Dependencies
- Upgraded golang.org/x/crypto from 0.31.0 to 0.35.0

## v2.17.2 - 2025-03-12

### 🐞 Bug fixes
- handle null values while populating custom query metrics

## v2.17.1 - 2025-03-11

### 🐞 Bug fixes
- handle null values while populating custom query metrics

## v2.17.0 - 2025-02-19

### 🚀 Enhancements
- Introduced Query Performance Monitoring
- Enabled reporting for Slow Running Queries
- Added detailed Query Execution Plan analysis for Slow Running Queries
- Added Reporting for Wait Events
- Added Reporting for Blocking Sessions

### ⛓️ Dependencies
- Updated golang patch version to v1.23.5

## v2.16.0 - 2024-12-19

### 🚀 Enhancements
- Updated golang.org/x/net to v0.33.0

## v2.15.0 - 2024-12-17

### 🚀 Enhancements
- Updated goreleaser to v2.4.4
- Added FIPS compliant packages and archives

## v2.14.1 - 2024-12-17

### dependency
- Updated golang.org/x/crypto to v0.31.0
- Updated golang.org/x/text to v0.21.0

### ⛓️ Dependencies
- Updated golang patch version to v1.23.4
- Updated github.com/microsoft/go-mssqldb to v1.8.0 - [Changelog 🔗](https://github.com/microsoft/go-mssqldb/releases/tag/v1.8.0)

## v2.14.0 - 2024-12-03

### 🚀 Enhancements
- Add `enable_disk_metrics_in_bytes` argument (default true), allows disabling disk-space-metrics

### ⛓️ Dependencies
- Updated golang patch version to v1.23.3

## v2.13.0 - 2024-10-08

### dependency
- Upgrade go to 1.23.2

### 🚀 Enhancements
- Upgrade integrations SDK so the interval is variable and allows intervals up to 5 minutes

## v2.12.8 - 2024-09-17

### 🐞 Bug fixes
- Handle DECIMAL values in custom queries

## v2.12.7 - 2024-09-10

### ⛓️ Dependencies
- Updated golang version to v1.23.1
- (deps) move from github.com/denisenkom/go-mssqldb to github.com/microsoft/go-mssqldb

## v2.12.6 - 2024-07-09

### ⛓️ Dependencies
- Updated golang version to v1.22.5

## v2.12.5 - 2024-06-18

### 🐞 Bug fixes
- Avoid int overflow for big numeric values

## v2.12.3 - 2024-05-14

### ⛓️ Dependencies
- Updated golang version to v1.22.3

## v2.12.2 - 2024-04-30

### ⛓️ Dependencies
- Updated github.com/jmoiron/sqlx to v1.4.0 - [Changelog 🔗](https://github.com/jmoiron/sqlx/releases/tag/v1.4.0)

## v2.12.1 - 2024-04-16

### ⛓️ Dependencies
- Updated golang version to v1.22.2

## v2.12.0 - 2024-02-22

### 🚀 Enhancements
- Improve debug logs

### ⛓️ Dependencies
- Updated github.com/newrelic/infra-integrations-sdk to v3.8.2+incompatible

## v2.11.0 - 2024-02-07

### 🚀 Enhancements
- Improve performance of query listing `instance_active_connections` by only counting on `sys.sysprocesses`.

## v2.10.3 - 2024-01-30

### ⛓️ Dependencies
- Updated golang.org/x/crypto

## v2.10.2 - 2023-10-31

### ⛓️ Dependencies
- Updated golang version to 1.21

## v2.10.1 - 2023-08-08

### ⛓️ Dependencies
- Updated golang to v1.20.7

## v2.10.0 - 2023-07-25

### 🚀 Enhancements
- bumped golang version pinning 1.20.6

## 2.9.0 (2023-06-06)
### Changed
- Update Go version to 1.20

## 2.8.7  (2022-12-31)
### Changed
- Modified bufferPoolHitPercent to avoid issue during the computation of the ratio.
- Updated dependencies and go version

## 2.8.6  (2022-10-03)
### Changed
- Optimized Buffer Pool queries for additional performance. Issue [#82](https://github.com/newrelic/nri-mssql/issues/82)

## 2.8.5  (2022-09-15)
### Changed
- Fixed issue parsing custom-queries results

## 2.8.4  (2022-08-17)
### Changed
- Avoid potential deadlocks in disk space query

## 2.8.3  (2022-08-17)
### Changed
- Improve error handling and debug logs for custom queries

## 2.8.2  (2022-06-27)
### Changed
- Bump dependencies
### Added
Added support for more distributions:
- RHEL(EL) 9
- Ubuntu 22.04

## 2.8.1 (2021-10-20)
### Added
Added support for more distributions:
- Debian 11
- Ubuntu 20.10
- Ubuntu 21.04
- SUSE 12.15
- SUSE 15.1
- SUSE 15.2
- SUSE 15.3
- Oracle Linux 7
- Oracle Linux 8

## 2.8.0 (2021-08-27)
### Changed

Moved default config.sample to [V4](https://docs.newrelic.com/docs/create-integrations/infrastructure-integrations-sdk/specifications/host-integrations-newer-configuration-format/), added a dependency for infra-agent version 1.20.0

Please notice that old [V3](https://docs.newrelic.com/docs/create-integrations/infrastructure-integrations-sdk/specifications/host-integrations-standard-configuration-format/) configuration format is deprecated, but still supported.

## 2.7.1 (2021-08-01)
### Fixed
- Fixing issue related to denisenkom/go-mssqldb#639

## 2.6.2 (2021-07-09)
### Fixed
- Ignore model_msdb and model_replicatedmaster system databases (#72)

## 2.6.1 (2021-06-08)
### Changed
- Support for ARM

## 2.6.0 (2021-06-05)
### Changed
- Update Go to v1.16.
- Migrate to Go Modules
- Update Infrastracture SDK to v3.6.7.
- Update other dependecies.
## 2.5.4 (2021-04-06)
### Added
- `ExtraConnectionURLArgs` argument allowing to specify custom connection strings

## 2.5.3 (2021-03-23)
### Changes
- Adds arm packages and binaries

## 2.5.2 (2020-11-16)
### Fixed
- Add connection timeout to connection params to mitigate a zombie request bug in the driver

## 2.5.1 (2020-07-29)
### Fixed
- MSSQL instances were being reported with only the host name instead of the full instance name

## 2.5.0 (2020-07-13)
### Changed
- Updated the MSSQL driver
- Username is no longer required to open up support for Windows auth

## 2.4.2 (2020-07-13)
### Changed
- Rename bufferPoolHit to bufferPoolHitPercent

## 2.4.1 (2020-03-12)
### Changed
- Skip system databases that we don't get permissions for by default

## 2.4.0 (2020-03-05)
### Added
- `EnableDatabaseReserveMetrics` argument

## 2.3.1 (2020-02-12)
### Fixed
- Missing vendored dependency

## 2.3.0 (2020-02-11)
### Added
- Support for custom metrics query file with `custom_metrics_config`

## 2.2.1 (2020-01-13)
### Fixed
- Make sample query a valid MSSQL query

## 2.2.0 (2020-01-13)
### Added
- Support for custom metrics with `custom_metrics_query`

## 2.1.0 (2019-11-18)
### Changed
- Renamed the integration executable from nr-mssql to nri-mssql in order to be consistent with the package naming. **Important Note:** if you have any security module rules (eg. SELinux), alerts or automation that depends on the name of this binary, these will have to be updated.

## 2.0.7 - 2019-11-11
### Changed
- Add `enable_buffer_metrics` (default true) option, which allows disabling resource-intensive buffer metrics

## 2.0.6 - 2019-09-26
### Fixed
- Add instance name fallbacks with COALESCE

## 2.0.4 - 2019-09-16
### Fixed
- Add NOLOCK hints to avoid deadlocking

## 2.0.3 - 2019-07-30
### Changed
- Windows build scripts for packaging

## 2.0.2 - 2019-07-17
### Changed
- Fixed bug causing host to be collected as a database

## 2.0.0 - 2019-05-06
### Changed
- Updated SDK
- Made entity keys more unique

## 1.1.2 - 2019-02-04
### Changed
- Updated Definition file protocol version to 2

## 1.0.1 - 2018-11-29
### Changes
- Fixed MSI install location

## 1.0.0 - 2018-11-29
### Changes
- Bumped version for GA release

## 0.1.5 - 2018-11-15
### Added
- Instance as an attribute to WaitGroup and Instance samples
- Host as an attribute to all samples

## 0.1.4 - 2018-11-14
### Changed
- Made sub query for Instance errors more generic

## 0.1.3 - 2018-11-14
### Fixed
- Issue where if no rows were returned for an instance query then a panic would occur

## 0.1.2 - 2018-11-08
### Changed
- If both port and instance are not specified will default to port 1433

## 0.1.1 - 2018-10-18
### Removed
- Comment from definition file

## 0.1.0 - 2018-09-20
### Added
- Initial version: Includes Metrics and Inventory data
