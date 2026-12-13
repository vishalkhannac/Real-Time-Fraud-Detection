# Chapters: Testing Strategy, Verification Results, and DevOps Lifecycle

This document covers the testing strategy, measured verification results, test limitations, and end-to-end DevOps CI/CD architecture of the **Real-Time Fraud Detection & Transaction Monitoring System**. Every metric, build number, coverage figure, and artifact path cited below comes directly from stored repository evidence under [`docs/evidence/`](../evidence/).

---

## Part I — Testing Strategy and Results

### 1. Multi-Layer Testing Strategy

The system follows a defense-in-depth testing pyramid aligned with [TECH_RULES.md §10](../planning/TECH_RULES.md) and [PRD.md](../planning/PRD.md), combining fast isolated unit checks, real PostgreSQL integration suites, frontend component/routing tests, API contract verification, load/concurrency benchmarking, query-plan inspection, and end-to-end workflow validation:

| Test Layer | Scope & Tooling | Execution Basis | Stored Evidence |
|---|---|---|---|
| **Backend Unit Tests (`*Test`)** | Maven Surefire `3.5.6` / JUnit 6; pure business logic (fraud rules, scoring, validation, sanitization, services) with no Spring context or DB | Fast isolated runs on JDK 21 (`./mvnw -B -ntp test`) | [`release-test-evidence.md`](../evidence/release-test-evidence.md), [`coverage-gap-and-10.3-traceability.md`](../evidence/coverage-gap-and-10.3-traceability.md) |
| **Backend Integration Tests (`*IT`)** | Maven Failsafe `3.5.6` / Spring Boot Test against real PostgreSQL `17.12` (`frauddb_test`) with Flyway `V1`–`V5` (never H2) | Single-threaded (`-DskipUnitTests=true verify`) to match production locking, indexes, and timezone SQL | [`release-test-evidence.md`](../evidence/release-test-evidence.md), [`phase-6-gate.md`](../evidence/phase-6-gate.md) |
| **Frontend Component & Routing Tests** | Vitest `5.1.2` + React Testing Library + `jsdom` (`T6-018`, `T6-019`) | Auth guards, UI primitives, badges/score indicators, login form, customer/admin tables, simulator panels, alert investigation modal | [`release-test-evidence.md`](../evidence/release-test-evidence.md), [`phase-7-gate.md`](../evidence/phase-7-gate.md) |
| **API Contract & Workflow Suite (P1)** | Postman collection + Newman CLI (`T6-008`, `T6-009`) | Live `dev`-profile Spring Boot + PostgreSQL `frauddb` covering auth, transactions, alerts, notifications, simulator, analytics, rules, cases, audit, RBAC | [`postman-run-summary.json`](../evidence/postman-run-summary.json) |
| **Load & Concurrency Testing (P1)** | Apache JMeter `5.6.3` (`T6-010`, `T6-011`) | 10, 25, and 50 virtual users across unique-customer screening and same-customer `FOR UPDATE` contention | [`jmeter-baseline-results.md`](../evidence/jmeter-baseline-results.md), [`jmeter-load-results.md`](../evidence/jmeter-load-results.md) |
| **Database Query-Plan Profiling (P1)** | PostgreSQL `EXPLAIN ANALYZE` (`T6-014`, `T6-017`) | 100 synthetic customers, `100,000` transactions, `10,000` assessments, `10,000` alerts | [`db-explain-analyze.md`](../evidence/db-explain-analyze.md) |
| **Concurrency, Security, Boundaries & E2E** | Dedicated ITs + checklists (`T6-007`, `T6-012`, `T6-015`, `T6-016`) | 20-run simulation capacity, 38-endpoint authorization matrix, module DAG review, Vite-proxied E2E workflow | [`concurrent-simulation-validation.md`](../evidence/concurrent-simulation-validation.md), [`security-review-checklist.md`](../evidence/security-review-checklist.md), [`module-boundary-review.md`](../evidence/module-boundary-review.md), [`e2e-workflow-validation.md`](../evidence/e2e-workflow-validation.md) |

---

### 2. Automated Test Execution Results

#### 2.1 Release Baseline (`T8-004`, commit `aae6113`) and Final Post-Merge CI Run (`T7-012` / `T7-015`)

| Test Layer | Release Baseline (`T8-004`, `aae6113`) | Final CI Pipeline (`Build #27` on `3dd4d45` & `Build #78` on `baa76b9`) | Failures / Skipped |
|---|---|---|---|
| **Backend Unit Tests (`*Test`)** | `51` classes / `140` tests (`13.22 s`) | **`146` tests** | `0` / `0` |
| **Backend Integration Tests (`*IT`)** | `58` classes / `142` tests (`80.72 s`) | **`144` tests** | `0` / `0` |
| **Frontend Vitest + RTL (`npm test`)** | `4` files / `17` tests (`7.98 s`, `T6-018`) | **`9` files / `27` tests** (`10.47 s`, expanded in `T6-019`) | `0` / `0` |
| **Combined Automated Suite** | **`299` tests** | **`317` tests** | **`0` / `0`** |

*(The increase from `299` tests at `T6-020`/`T8-004` to `317` tests in Phase 7 CI reflects the additional `T6-019` frontend tests (`+5` files / `+10` tests), disabled-account auth hardening (`T1-017`, `T4-012`), and `AuthorizationMatrixIT` coverage updates merged prior to the Phase 7 gate.)*

#### 2.2 JaCoCo Code Coverage (`jacoco-maven-plugin 0.8.16`, `T8-004`)

Class-level metrics are archived in [`docs/evidence/jacoco-coverage.csv`](../evidence/jacoco-coverage.csv) and summarized in [`docs/evidence/release-test-evidence.md`](../evidence/release-test-evidence.md) (`221` analyzed classes):

| Scope / Enforced Gate (`TECH_RULES §10.4`) | Covered Lines | Total Lines | Measured Coverage | Enforced Floor | Result |
|---|---:|---:|---:|---:|---|
| **Overall Backend Bundle** | `3,355` | `3,557` | **`94.32%`** | `>= 70.00%` | **PASS** |
| **`com.frauddetection.fraud..`** | `497` | `535` | **`92.90%`** | `>= 90.00%` | **PASS** |
| **`com.frauddetection.risk..`** | `276` | `286` | **`96.50%`** | `>= 90.00%` | **PASS** |

Additional bundle-level counters from the same release run: **Instruction `94.08%`** (`15,819 / 16,814`), **Branch `72.60%`** (`710 / 978`), **Complexity `78.07%`** (`1,029 / 1,318`), **Method `93.16%`** (`763 / 819`), and **Class `100.00%`** (`221 / 221`). All three enforced Maven JaCoCo `check` goals continued to pass on every subsequent Jenkins `main` build (`#9`, `#14`, `#16`, `#27`, `#53`, `#78`).

#### 2.3 Mandatory Edge-Case Traceability (`TECH_RULES §10.3`)

[`docs/evidence/coverage-gap-and-10.3-traceability.md`](../evidence/coverage-gap-and-10.3-traceability.md) maps every mandatory edge case to named test classes and methods:
- **Fraud Rules & Scoring:** Strict `>` comparisons (`+0.01` trigger vs exact-limit non-trigger), inclusive millisecond history window boundaries (`now - windowSeconds` vs `1 ms` older), `0%` vs positive amount tolerance, case/whitespace normalization in PostgreSQL, fallback threshold vs even-count half-up median rounding, exclusion of `FLAGGED`/`BLOCKED` history from spending/location baselines while including all statuses in `REPEATED_TXN`/`HIGH_FREQUENCY`, disabled-rule skipping, score capping at `100`, and `29/30/59/60` classification boundaries.
- **Configuration & Immutability:** Min/max/out-of-range/unknown-key validation (`RuleConfigValidatorTest`), optimistic-lock `409` on stale version (`AdminRuleControllerIT`), and immutability of prior `RiskAssessment` snapshots when rule weights change (`ConfigChangeIT`, `PipelineIT`).
- **Atomic Pipeline & Concurrency:** Injected failure rollback leaving zero orphan assessments/alerts/notifications (`PipelineIT`, `PipelineAlertIntegrationIT`), client spoofed-field rejection, `20`-run parallel same-customer determinism, and held-lock `10 s` timeout mapping to HTTP `503 PROCESSING_BUSY` (`ConcurrencyIT`).
- **Auth & RBAC:** Registration role-escalation rejection, expired/tampered/wrong-issuer JWT `401`, immediate rejection of disabled accounts, `5`-failure `429 ACCOUNT_LOCKED` throttling (`LoginThrottlingIT`), foreign-resource `404` isolation, and all **`38` registered endpoints** verified across `{anonymous, customer A, customer B, admin}` (`AuthorizationMatrixIT`).
- **Investigation & Simulation:** Legal/illegal status transitions leaving risk score/transaction status immutable (`FALSE_POSITIVE` keeps `BLOCKED` blocked), single-creation mirrored `FraudCase`, bounded `AutoSimulationService` (`20` concurrent runs, `21st` rejected with `409 SIMULATION_CAPACITY_REACHED`, `1,000`-transaction per-customer cap, clean `@PreDestroy` shutdown leaving `0` live `auto-sim-*` threads and `0` active HikariCP connections in [`concurrent-simulation-validation.md`](../evidence/concurrent-simulation-validation.md)), and all `8` deterministic fraud scenarios.

---

### 3. API Contract, Load, Database, Security, and UI Verification Results

#### 3.1 Postman / Newman API Suite (`T6-009`, commit `a5c3d08`)
- Executed [`tests/postman/fraud-detection.postman_collection.json`](../../tests/postman/fraud-detection.postman_collection.json) via Newman against live Spring Boot + PostgreSQL (`frauddb`).
- **Result:** **`43` requests / `83` assertions passed, `0` failed** ([`postman-run-summary.json`](../evidence/postman-run-summary.json)); average response time `65.3 ms` (`min 6 ms`, `max 491 ms` during BCrypt-12 customer registration).

#### 3.2 JMeter Load & Concurrency Runs (`T6-011`)
Executed [`tests/jmeter/fraud-detection-load-plan.jmx`](../../tests/jmeter/fraud-detection-load-plan.jmx) with Apache JMeter `5.6.3` against `dev`-profile Spring Boot (`BCrypt-12`, HikariCP pool `10`, PostgreSQL `lock_timeout=10s`) on a local 6-core / 15.78 GiB Windows 11 host ([`jmeter-load-results.md`](../evidence/jmeter-load-results.md)):

| Load Level | Total Samples | Errors | Error Rate | Avg (ms) | p50 (ms) | p95 (ms) | p99 (ms) | Throughput (req/s) | Unique `POST /transactions` p95 | Same-Customer `POST` p95 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **10 Users** *(cold JVM)* | `117` | `0` | `0.00%` | `183.9` | `63` | `514` | `1,318` | `16.92` | `270 ms` | `405 ms` |
| **25 Users** *(warm JVM)* | `237` | `0` | `0.00%` | `80.0` | `25` | `285` | `315` | `21.17` | `35 ms` | `57 ms` |
| **50 Users** *(warm JVM)* | `472` | `0` | `0.00%` | `82.4` | `22` | `289` | `382` | `29.02` | `32 ms` | `99 ms` |

Across all `826` requests, error rate was **`0.00%`** with zero `503 PROCESSING_BUSY` lock timeouts and zero HikariCP pool timeouts. Warmed unique-customer transaction screening completed in `23.6–26.4 ms` average (`p95 = 32–35 ms`); auth endpoints averaged `267–355 ms` due to intentional BCrypt cost `12` work.

#### 3.3 Database `EXPLAIN ANALYZE` on 100,000 Rows (`T6-014`, `T6-017`)
Profiled all `13` hot queries in PostgreSQL `17.12` on `100,000` synthetic transactions ([`db-explain-analyze.md`](../evidence/db-explain-analyze.md)):
- All `7` `JpaTransactionHistoryAdapter` queries used their `V2` composite indexes (`idx_txn_customer_ts`, `idx_txn_customer_status_ts`, `idx_txn_customer_merchant_ts`) in **`0.050 ms – 6.334 ms`**.
- All `3` paginated list queries (customer transactions, admin transactions, admin alerts) executed via `Index Scan` in **`0.036 ms – 0.071 ms`**.
- Full-window 30-day admin analytics queries (`fetchAlertCounts`, `fetchTransactionCounts`, `fetchDailyTrend`) scanned `100%` of the window in **`5.075 ms – 133.709 ms`** (`fetchDailyTrend` spilled `2,096 kB` to disk sort). Per `T6-017`, **no `V6` index migration was needed** because adding indexes for full-window aggregations would add write overhead without improving full-range scans.

#### 3.4 Security, Module Boundaries, E2E Workflow, and UI Screenshots
- **Security Checklist (`T6-007`):** All `13` `TECH_RULES §8` controls passed with zero open high/critical findings ([`security-review-checklist.md`](../evidence/security-review-checklist.md)).
- **Module Boundary Review (`T6-016`):** Zero cross-module `@Entity`/repository imports, zero controllers touching repositories, and zero circular dependencies across all `12` modules ([`module-boundary-review.md`](../evidence/module-boundary-review.md)).
- **End-to-End Workflow (`T6-015`):** All `14` steps — frontend shell, registration/login, all `8` fraud scenarios, admin note + `CONFIRMED_FRAUD` + reopen, `FALSE_POSITIVE`, rule tuning + revert, fraud cases, and audit trail — passed through the Vite proxy (`http://localhost:5173`) ([`e2e-workflow-validation.md`](../evidence/e2e-workflow-validation.md)).
- **Synthetic UI Screenshots (`T8-001`, `T8-002`):** `8` customer screens captured under [`docs/evidence/screenshots/`](../evidence/screenshots/) (`customer-login.png`, `customer-register.png`, `customer-overview.png`, `customer-transactions-drawer.png`, `customer-alerts.png`, `customer-simulator.png`, `customer-profile.png`, `customer-notification-bell.png`) and `8` administrator screens captured under [`docs/evidence/Admin Interface/`](../evidence/Admin%20Interface/) (`Overview_1.jpeg`, `Overview_2.jpeg`, `Transactions.jpeg`, `Fraud Transactions.jpeg`, `Customers.jpeg`, `Detection Rules.jpeg`, `Fraud Cases.jpeg`, `Audit logs.jpeg`), using synthetic data only with no secrets visible.

---

### 4. Stated Limitations of the Tests

To avoid overclaiming beyond measured evidence, the following testing limitations apply:
1. **Single-Host Load Benchmark Scope:** All JMeter runs executed JMeter, Spring Boot, and Dockerized PostgreSQL on the same 6-core / 15.78 GiB Windows 11 laptop over loopback (`127.0.0.1`). Latency numbers exclude real WAN/TLS overhead and **do not extrapolate beyond the measured `50`-user workload**.
2. **Cold-JVM Startup Effect:** The `10`-user JMeter run executed immediately after startup (cold JIT and pool warmup, `p95 = 514 ms`, `max = 1,571 ms`), whereas warmed `25`- and `50`-user runs achieved `p95 <= 289 ms`.
3. **Synthetic Data Only (No Real Fraud Predictive Validation):** Unit, integration, Postman, JMeter, and `100k`-row database tests use synthetic INR data. They verify **deterministic rule evaluation and software correctness**, not real-world fraud detection precision, recall, or false-positive rates on live card traffic.
4. **No Automated Headless-Browser E2E Suite:** Frontend automated tests (`9` files / `27` Vitest + RTL tests) run in `jsdom` with mocked API responses; `T6-015` verified the live end-to-end flow through Vite's HTTP proxy and manual UI inspection (`T8-001`/`T8-002`) rather than a Playwright or Cypress browser automation suite.
5. **Test-Profile BCrypt Cost vs. Runtime Cost:** Backend `*IT` tests use `application-test.yml` with BCrypt strength `4` to keep the 144-test suite fast, whereas `dev`/`prod` profiles (and JMeter) enforce BCrypt strength `12`.
6. **Branch Coverage Margin:** While line coverage is `94.32%`, overall branch coverage is `72.60%` (`710 / 978`), with uncovered lines concentrated in JPA entity boilerplate, the Spring Boot entry point, and defensive validation fallbacks ([`coverage-gap-and-10.3-traceability.md`](../evidence/coverage-gap-and-10.3-traceability.md)).
7. **Single-Instance Concurrency Scope:** Concurrency tests (`ConcurrencyIT`, `ConcurrentSimulationValidationIT`) validate PostgreSQL locking and bounded in-memory `AutoSimulationService` state on a single backend JVM instance, not a horizontally scaled multi-node deployment.

---

## Part II — DevOps Lifecycle, CI/CD Pipeline, and Verification

### 5. DevOps Toolchain and Local Infrastructure Architecture

The DevOps stack runs locally via [`infra/docker-compose.yml`](../../infra/docker-compose.yml) across four Compose profiles (`db`, `sonar`, `artifactory`, `jenkins`) on an isolated Docker bridge network (`frauddetection-net`), with all host-published ports bound strictly to loopback (`127.0.0.1`) and all state persisted in Docker named volumes (`pgdata`, `sonar_data`, `sonar_extensions`, `sonar_logs`, `artifactory_data`, `jenkins_home`):

```mermaid
flowchart LR
    DEV["Developer Branch\n(SHA-256 Git + PR Review)"] -->|Push / Merge to main| GH["GitHub Team Repo\n(origin/main)"]
    GH -->|"SCM Poll H/5 * * * * +\nCLI git (CD-015)"| JEN["Jenkins LTS\n(fraud-jenkins\n127.0.0.1:8090)"]
    JEN -->|"Stages 3-6:\n./mvnw compile, test,\nverify, JaCoCo"| PG[("PostgreSQL 17.12\n(frauddb_test)\n127.0.0.1:5432")]
    JEN -->|"Stage 7: sonar:sonar\n(main only, CD-008)"| SQ["SonarQube 26.11\n(Fraud Detection Gate)\n127.0.0.1:9000"]
    SQ -->|"Stage 8 Webhook:\nwaitForQualityGate\nabortPipeline: true"| JEN
    JEN -->|"Stages 9-10 (main only):\nJAR + .sha256 -> deploy\n(deployer user)"| ART["JFrog Artifactory OSS 7.161\n(fraud-detection-maven-local)\n127.0.0.1:8082"]
    JEN -->|"Stage 11 (optional):\nnpm ci, lint, test, build\n(non-blocking D-21)"| FE["Frontend CI Report\n(Vitest + Vite)"]
```

#### 5.1 Git Workflow and SHA-256 Repository Handling (`DR-GIT-01`, `CD-015`)
- The team repository (`Yashwant-Vadhan/Real-Time-Fraud-Detection-and-Transaction-Monitoring-System`) and member forks use Git's **SHA-256** object format.
- Because Jenkins' default JGit client does not parse SHA-256 repositories, `Jenkinsfile` Stage 1 (`Checkout`) executes CLI `git` with `GIT_DEFAULT_HASH=sha256` (`CD-015`), cleanly cloning and resetting to the target branch (`main` or feature branch).
- Changes flow via feature branches, Pull Requests, peer review, and merge into `main`.

#### 5.2 Maven Build and Quality Controls (`DR-MVN-01`)
- All CI builds invoke the repository Maven Wrapper (`./mvnw -B -ntp`) on Eclipse Temurin JDK `21` (configured via Jenkins init Groovy scripts under [`infra/jenkins/`](../../infra/jenkins/)).
- Unit tests (`maven-surefire-plugin`), real PostgreSQL integration tests (`maven-failsafe-plugin`), enforced JaCoCo thresholds (`>= 70%` overall, `>= 90%` `fraud..` and `risk..`), SonarQube analysis (`sonar:sonar`), Spring Boot executable JAR packaging, and Artifactory deployment (`infra/jenkins/maven-settings.xml`) are decoupled into deterministic Maven phases.

---

### 6. Jenkins CI/CD Pipeline (`Jenkinsfile`)

#### 6.1 Pipeline Stage Architecture (Stages 1–10 Mandatory + Optional Stage 11)

| Stage | Name | Branch Scope | Core Action & Enforcement |
|---:|---|---|---|
| 1 | `Checkout` | All branches | CLI `git` checkout with `GIT_DEFAULT_HASH=sha256` (`CD-015`) |
| 2 | `Verify tooling` | All branches | Verifies JDK 21, `./mvnw -v`, PostgreSQL TCP `5432`, SonarQube `UP`, Artifactory `OK` |
| 3 | `Build` | All branches | `./mvnw -B -ntp clean compile` |
| 4 | `Unit tests` | All branches | `./mvnw -B -ntp test` (`146` Surefire unit tests) |
| 5 | `Integration tests & coverage check` | All branches | `./mvnw -B -ntp verify -DskipUnitTests=true` against `postgres:5432/frauddb_test` (masked `fraud-test-db`) + 3 JaCoCo checks (`144` ITs) |
| 6 | `Coverage & test reports` | All branches | Confirms `jacoco.xml`, Surefire XML, and Failsafe XML exist (`post { always }` publishes JUnit, JaCoCo, and archives reports/JAR/`.sha256`) |
| 7 | `SonarQube analysis` | **`main` only** (`CD-008`) | `./mvnw sonar:sonar` via `withSonarQubeEnv('SonarQube')` and masked `sonar-token` |
| 8 | `Quality Gate` | **`main` only** (`CD-008`) | `waitForQualityGate abortPipeline: true` (`10`-minute timeout) against `Fraud Detection Gate` |
| 9 | `Package` | All branches | Packages Spring Boot executable JAR and generates `sha256sum` checksum |
| 10 | `Publish to Artifactory` | **`main` only** (`DR-JEN-02`) | `./mvnw -s ../infra/jenkins/maven-settings.xml deploy` to `fraud-detection-maven-local` using masked least-privilege `artifactory-credentials` (`deployer`) |
| 11 | `Frontend CI (optional)` (`T7-014`) | All branches | `npm ci`, `npm run lint`, `npm test` (`9` files / `27` tests), `npm run build` wrapped in `catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE')` so frontend issues never block Stages 1–10 (`D-21`) |

#### 6.2 Reliability Controls and Flaky-Test Policy (`T7-010`)
Documented in [`docs/evidence/jenkins-pipeline-reliability.md`](../evidence/jenkins-pipeline-reliability.md):
- **Three Consecutive Green `main` Builds:** Verified in Builds `#32` (`228.9 s`), `#34` (`210.2 s`), and `#36` (`209.1 s`), all 10 mandatory stages green.
- **Guardrails:** Global `45`-minute timeout, `10`-minute Quality Gate timeout, `disableConcurrentBuilds()`, `buildDiscarder(logRotator(numToKeepStr: '20'))`, SCM polling (`pollSCM('H/5 * * * *')`) plus manual trigger, and **zero `retry(...)` wrappers**.
- **Flaky-Test Policy:** Fix root causes deterministically (injected `Clock`, explicit synchronization, clean test isolation) — never retry-to-green or ignore failures.

---

### 7. SonarQube Quality Gate and Findings Resolution (`T6-004`–`T6-006`, `T7-004`)

- **Server & Project:** SonarQube Community Build `26.11.0.134175` (`http://localhost:9000`), project key `fraud-detection-system`, webhook `jenkins -> http://jenkins:8080/sonarqube-webhook/`.
- **Custom Quality Gate (`Fraud Detection Gate`, [`sonarqube-quality-gate.md`](../evidence/sonarqube-quality-gate.md)):** Enforces `TECH_RULES §14.3` thresholds — `new_coverage >= 80%`, `new_duplicated_lines_density <= 3%`, `new_reliability_rating = A (1)`, `new_security_rating = A (1)`, `new_maintainability_rating = A (1)`, `new_security_hotspots_reviewed = 100%`, `new_violations = 0`, and overall `coverage >= 70%`.
- **Findings Remediation ([`sonarqube-findings-resolution.md`](../evidence/sonarqube-findings-resolution.md)):** Fixed `java:S2445` (dedicated monitor object in `AutoSimulationService`), `java:S8786`/`S5998` (linear email validation in `AdminBootstrapService`), and `@DirtiesContext` scheduler isolation in `AutoSimulationControllerIT`; documented two genuine false positives (`SecurityConfig` stateless JWT CSRF disable, `AnalyticsQueryRepository` hardcoded column literals with `?` bind parameters).
- **Verified Post-Merge Result (`Build #27`, CE task `0d5e19b4-2092-42a2-9cd6-191a8148581b`):** **`OK`**, **`89.6%` overall coverage**, **`0` new violations**, **A / A / A** ratings on reliability, security, and maintainability.

---

### 8. Artifactory Publishing and Runtime Verification (`T7-005`, `T7-009`)

- **Repository & Least Privilege:** JFrog Artifactory OSS `7.161.26` (`http://127.0.0.1:8082/artifactory`), local Maven repository `fraud-detection-maven-local`, accessed by Jenkins exclusively via non-admin user `deployer` (`fraud-detection-maven-local-deploy` Read/Annotate/Deploy permission target).
- **Artifact Retrieval & Execution Verification ([`artifactory-artifact-verification.md`](../evidence/artifactory-artifact-verification.md)):**
  1. Unauthenticated `GET` to the published JAR returned HTTP **`401 Authentication is required`** (anonymous download refused).
  2. Authenticated download of `fraud-detection-backend-1.0.0-20261205.134624-6.jar` matched Jenkins `#53` archived `.sha256` byte-for-byte (`de747282114de76d1eabda19145a2507565cfc560551e1fff5a988a989b4e4da`).
  3. Launching the downloaded JAR via `java -jar` with environment configuration booted cleanly and returned HTTP `200` `{"groups":["liveness","readiness"],"status":"UP"}` from `/actuator/health`.
  4. On post-merge `main` Build `#27`, `HEAD` verification against `fraud-detection-backend-1.0.0-20261206.155036-10.jar` (`61,845,140` bytes) returned HTTP `200` with SHA-256 `27033cf8d47246864ef21bf7072d5fc01e0e97a7d786a7e2ec00ac969d77a117` matching Jenkins `#27`'s archived `.sha256`.

---

### 9. Mandatory Negative Failure Demonstrations (`T7-007` & `T7-008`)

Both required stop-the-line gate demonstrations are permanently recorded in `docs/evidence/`:

| Demonstration | Trigger & Temporary Setup | Observed Pipeline Failure | Artifactory State Before vs. After | Cleanup | Evidence |
|---|---|---|---|---|---|
| **Failing Test Blocks Publishing (`T7-007`)** | Deliberate `FailingPipelineGateDemoTest` on temporary branch `demo/t7-007-failing-test` (`a23c61e`) and temporary Jenkins job `#1` | Failed at **Stage 4 (`Unit tests`)** (`147` run, `1` failure, `55.5 s`); **Stages 5–10 skipped** | `4` snapshot builds before -> **`4` identical snapshot builds after (`0` new artifacts)** | Temp branch & temp job deleted; `main` untouched | [`failing-test-blocks-publishing.md`](../evidence/failing-test-blocks-publishing.md) |
| **Failed Quality Gate Blocks Publishing (`T7-008`)** | Temporary `Strict Demo Gate (T7-008)` (`coverage < 100%`) assigned to `fraud-detection-system` without editing `Fraud Detection Gate` | Jenkins `#50` aborted at **Stage 8 (`Quality Gate`)** (`CE task 5d0ad1b8-...` -> `ERROR`, `201.8 s`); **Package & Publish skipped** | `11` items before -> **`11` items after (`0` new artifacts)** | `Fraud Detection Gate` restored (all `7` conditions intact); demo gate deleted | [`failed-quality-gate-blocks-publishing.md`](../evidence/failed-quality-gate-blocks-publishing.md) |

---

### 10. Hardening, Restart Persistence, Team Walkthroughs, and Phase 7 Gate

#### 10.1 Exposure & Secret Hardening (`T7-011`)
Verified in [`docs/evidence/devops-hardening-checklist.md`](../evidence/devops-hardening-checklist.md):
- **Loopback-Only Binding:** Jenkins (`127.0.0.1:8090`), SonarQube (`127.0.0.1:9000`), Artifactory (`127.0.0.1:8082`), and PostgreSQL (`127.0.0.1:5432`) listen on loopback only (zero `0.0.0.0` exposure).
- **Access & Container Isolation:** Jenkins anonymous API access rejected (`Authentication required`); zero containers mount `/var/run/docker.sock`.
- **Zero Secret Leakage:** Scanned `456,309` characters of Jenkins `#53` console output, `657` archived artifact paths, and tracked Git history against all `.env` secrets -> **`0` secrets leaked**; `.env.example` contains `CHANGE_ME` placeholders only.

#### 10.2 Full-Stack Restart Persistence (`T7-013`)
Independently validated on both YV's host ([`devops-persistence-validation.md`](../evidence/devops-persistence-validation.md)) and VK's host ([`devops-persistence-and-restart.md`](../evidence/devops-persistence-and-restart.md)):
- Executing full `docker compose down` followed by `up -d --wait` (preserving named volumes without `-v`) recreated all `4` containers cleanly while retaining all `4` PostgreSQL databases, Jenkins jobs/credentials/history, SonarQube project/Quality Gate/webhook, and Artifactory repositories/JARs.
- Post-restart `main` builds ran green end-to-end (`#64`, `221.1 s` on YV's host; `#16`, `213.7 s` all `11` stages on VK's host).

#### 10.3 All-Member End-to-End Lifecycle Walkthrough (`T7-012`) & Phase 7 Gate (`T7-015`)
All three team members completed a full branch -> PR -> peer review -> Jenkins -> SonarQube -> Artifactory walkthrough ([`devops-lifecycle-walkthrough.md`](../evidence/devops-lifecycle-walkthrough.md), [`vk-devops-walkthrough-note.md`](../evidence/vk-devops-walkthrough-note.md)):

| Member | Pull Request (Merged to `origin/main`) | Verified Jenkins Build | SonarQube Gate | Published Artifactory Artifact |
|---|---|---|---|---|
| **Yashwant Vadhan (`YV`)** | [PR #3](https://github.com/Yashwant-Vadhan/Real-Time-Fraud-Detection-and-Transaction-Monitoring-System/pull/3) (`cd282d5`) | `#53` (`SUCCESS`, 10 stages) | `OK` (`89.6%`) | `fraud-detection-backend-1.0.0-20261205.134624-6.jar` |
| **Sushil Kumar (`SK`)** | [PR #2](https://github.com/Yashwant-Vadhan/Real-Time-Fraud-Detection-and-Transaction-Monitoring-System/pull/2) (`3dd4d45`) | `#9` (`SUCCESS`, `217 s`, 10 stages) | `OK` (`89.4%`, `0` issues) | `fraud-detection-backend-1.0.0-20261205.102028-1.jar` |
| **Vishal Khanna (`VK`)** | [PR #1](https://github.com/Yashwant-Vadhan/Real-Time-Fraud-Detection-and-Transaction-Monitoring-System/pull/1) (`18f5ab0`) & [PR #4](https://github.com/Yashwant-Vadhan/Real-Time-Fraud-Detection-and-Transaction-Monitoring-System/pull/4) (`8d435ed`) | Branch `#18` (`145.5 s`), pre-merge `#16` (`213.7 s`), post-merge `#27` (`SUCCESS`, `223.0 s`, 11 stages on `3dd4d45`) | `OK` (`89.6%`, `0` new violations) | `fraud-detection-backend-1.0.0-20261206.155036-10.jar` (`HEAD 200`, SHA-256 `27033cf8...`; prior `-2.jar` retained) |

**Phase 7 Gate (`T7-015`):** Recorded **PASSED** on `2026-12-06` in [`docs/evidence/phase-7-gate.md`](../evidence/phase-7-gate.md), verifying green `main` execution through all 10 mandatory stages plus optional Stage 11 (`#78` `266.3 s` and `#27` `223.0 s`), Artifactory publishing and runtime health, both failure demonstrations (`T7-007`, `T7-008`), hardening, restart persistence, and all three team walkthroughs.

#### 10.4 DevOps Limitations & Deployment Scope
1. **Local Loopback-Only Infrastructure:** Jenkins, SonarQube, Artifactory, and PostgreSQL operate on each developer's local `127.0.0.1` Docker Compose stack rather than shared cloud-hosted DevOps servers; consequently, build numbers (`#9`, `#27`, `#53`, `#78`) and Artifactory snapshot sequences are scoped to each member's local instance.
2. **SonarQube Community Single-Branch Scope (`CD-008`):** Feature-branch builds run Stages 1–6, 9, and 11, while SonarQube analysis and Quality Gate enforcement execute on `main` only (matching Community Build licensing).
3. **No Public Cloud Deployment (`CD-016`):** Optional Phase 9 public deployment was explicitly decided **NO-GO** (`CD-016`), keeping the system cleanly scoped to local Docker Compose + `127.0.0.1` execution with zero external credential or data exposure.
