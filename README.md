# João Victor Mendes

**Site Reliability & Database Reliability Engineer · PostgreSQL · AWS · Kubernetes · Terraform · Linux**

Site Reliability & Database Reliability Engineer (4+ years in cloud, Linux, and database operations) focused on high-availability AWS infrastructure (EKS, Aurora MySQL, ElastiCache Redis), relational database internals (PostgreSQL, Aurora MySQL), saturation diagnostics, P1/P2 incident response, and Terraform-codified detection engineering. Experience sustaining 500+ corporate database environments and a FinTech/AI cloud platform.

<p>
  <a href="https://rioiguacu.jornalocomercio.com"><img src="https://img.shields.io/badge/Live_Production-Rio_Igua%C3%A7u_Monitor-0f766e?style=flat-square" alt="Live Production"/></a>
  <a href="https://github.com/victormends/curriculum-victor-mendes/blob/main/Joao_Victor_Mendes_Resume.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF_(EN)-1e293b?style=flat-square" alt="Résumé EN"/></a>
  <a href="https://github.com/victormends/curriculum-victor-mendes/blob/main/Joao_Victor_Mendes_Curriculo.pdf"><img src="https://img.shields.io/badge/Curr%C3%ADculo-PDF_(PT--BR)-334155?style=flat-square" alt="Currículo PT-BR"/></a>
  <a href="https://linkedin.com/in/mendes-victor"><img src="https://img.shields.io/badge/LinkedIn-mendes--victor-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Brazil-UTC--3-475569?style=flat-square" alt="Brazil UTC-3"/>
</p>

---

## Flagship System in Production

**Monitoramento do Rio Iguaçu** — Hydrological Telemetry & Flood Simulation ([`rioiguacu.jornalocomercio.com`](https://rioiguacu.jornalocomercio.com)) · *Jun 2026 – Present (live since Sep 2026)*
- **Ingestion & Data Integrity:** Autonomous 15-min `systemd` pipeline integrating 5 telemetric stations, ANA historical series (since 1930), and Copel/ONS operational data (**>3.28M immutable records**) with strict schema and freshness guards isolating upstream breaks.
- **Peak-Load Reliability:** Served **2.7M+ requests** on Jornal O Comércio and absorbed **43k req/hr** (**>20x baseline**) during a 5.5m flood event without recorded downtime on a **4 GB RAM / 2 vCPU** VPS via Nginx (`ETag`/`Cache-Control`), pre-computed GeoJSON layers, and Python `singleflight` concurrency; operated with **120+ immutable releases**, symlink rollbacks, Playwright E2E, and `systemd` hardening (`ProtectSystem=strict`).

---

## Upstream Open Source

- **Merged — [`open-telemetry/opentelemetry-collector-contrib#55050`](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/55050)** *(Go, CNCF, `+211/-9`, 5 files, Dec 2026)* — Fixed batch serialization failures on non-finite floats (`NaN`, `±Inf`) in the ClickHouse exporter under `json: true` via recursive OTLP JSON string marshaling and unit-test coverage across logs, spans, span events, and span links.

---

## Résumé Claims → Verifiable Public Evidence

| Résumé Claim | Public Repository | What Is Verifiable in CI vs. Field Context |
|---|---|---|
| Upstream Go / OTel Collector fix | [`opentelemetry-collector-contrib#55050`](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/55050) | **Merged upstream** with Go unit-test coverage across logs, spans, span events & span links |
| Live hydrological ops (`2.7M+` reqs, `43k req/hr`) | [`rioiguacu.jornalocomercio.com`](https://rioiguacu.jornalocomercio.com) & [`linux-bounded-service-ops`](https://github.com/victormends/linux-bounded-service-ops) | Live site online; `pytest` CI verifies `singleflight` coalescing, `systemd` hardening, SQLite GFS backup & 2-phase pruner |
| PostgreSQL WAL slots, locks, TOAST & auth (Linux) | [`pg-linux-diagnostics`](https://github.com/victormends/pg-linux-diagnostics) | **`v1.0.0` live PG 14–17 Docker CI** runs `shellcheck`, Alpine container smoke & `dist` check across 8 read-only checks, `--check triage` (`0/1/2`), Prometheus/JSON/Markdown output & slot guard |
| Terraform detection, CloudWatch, IAM & EKS Spot HA | [`terraform-sre-observability-guardrails`](https://github.com/victormends/terraform-sre-observability-guardrails) | **`v1.0.0` Terraform `fmt`/`validate` + `tflint` + `trivy` + `kubeconform` CI** checks NRQL deadman/session policies, Metric Stream filters, keyless Bedrock IAM guardrails & Spot `DoNotSchedule` |
| Multi-DB PG recovery & slot automation | [`pg-incident-recovery`](https://github.com/victormends/pg-incident-recovery) | PowerShell CI (`33/33` tests) verifies state machine, verified-dead stale PID cleanup & WAL triage; `~3h -> <5 min` field timings are non-reproducible in mocks |
| Parallel directory restores (`pg_restore -j 4`) | [`pg-restore-tool`](https://github.com/victormends/pg-restore-tool) | `pytest` CI verifies `-Fd`/`-Fc` `-j` dispatch (excluding `.tar`) & ships [`pg_toast_growth_audit.sql`](https://github.com/victormends/pg-restore-tool/blob/main/sql/pg_toast_growth_audit.sql); `17 -> 7 min` reported from field |
| P1/P2 playbooks (`pg_wal`, Aurora, EKS, `systemd`) | [`incident-response-runbook`](https://github.com/victormends/incident-response-runbook) | Automated validator CI checks markdown links, fences, sanitization & playbooks on every push |

---

## Production Track Record

**Monest** — *Site Reliability Engineer (SRE / Production Operations)* · `Aug 2026 – Present` *(Credit Recovery FinTech & AI, Remote)*
- **Detection Engineering & Alert Calibration:** Cut Aurora replica CPU incident-channel triggers **81%** (**63 → 12** over 63d, measured in parallel) via two-tier Terraform/NRQL policies and tuned voice-carrier `503/504` alerts (**~80 → 18** over 30d backtest, **100% recall** on validated carrier incidents); shipped tiered RDS free-storage alerts (flagging a projected storage-saturation trend **4 days before impact**) and an Airflow scheduler-heartbeat deadman watchdog (**~2h → ~10 min MTTD** in replay).
- **Database & Cache Reliability (Aurora MySQL / ElastiCache Valkey / Terraform):** Reconciled ElastiCache/Valkey Terraform configuration via `import` blocks (zero recreation/downtime) and rolled out tier-based memory alerting across **8 production clusters** with CloudWatch Metric Stream allowlists (network-allowance metrics + **est. >90% fewer** cache series, preserving live memory-pressure alerting); led a Redis memory-saturation RCA, diagnosed Aurora write contention via Performance Insights, modeled per-service pool budgets, and documented the RDS Proxy architecture.
- **Linux Host Reliability:** Ran SSM-based EC2 storage triage and hardened host recovery under least-privilege IAM (full container auto-recovery verified on reboot); improved Airflow scheduler resilience with heartbeat-based liveness checks, hardened `systemd` (`Wants=`/`After=network-online.target`) plus `/etc/fstab` `nofail`, and added `OnFailure` Slack alerts across core host services.
- **EKS Spot HA & Scaling:** Eliminated single-node EKS Spot co-location (**zero replica-loss alerts over 4 months**) via Argo CD GitOps (`topologySpreadConstraints` `DoNotSchedule`, 2 replicas) and scaled daytime LLM gateway capacity **+33%** via KEDA (**15 → 20 pods**, validated against database connection budgets and Karpenter ARM64 headroom).
- **Keyless IAM & Security Guardrails:** Configured EKS Pod Identity for AWS SES, hardened Terraform ECS task-role modules for keyless AWS Bedrock access via variable validation blocking wildcard `"*"` actions, and scoped temporary CI/CD grants using `aws:userid` IAM conditions (derived from CloudTrail `principalId`).
- **AI / LLM Production Reliability & Guardrails:** Audited conversational LLM workflows and statistical drift / LLM-as-a-Judge guardrails, surfacing silent behavioral regressions missed by infrastructure alerts (escalated to application owners and supported prompt rollbacks in **<30 min**), and reviewed **120** false-positive classifications to sharpen detection precision.

**Pedroso Automação** — *Technical Support Engineer (L2/L3)* · `Jun 2024 – Jul 2026` *(500+ environments, 1,500+ users)*
- **PostgreSQL Internals & Recovery:** Eliminated fleet-wide WAL disk exhaustion via PG12 orphaned `pg_replication_slots` auto-drop (>2 GB / >30 min without active consumer) and PG13+ `max_slot_wal_keep_size`; cut 30-instance crash recovery from **~3h to <5 min** (verified-dead `postmaster.pid` cleanup, wave-based parallel startup), standardized `pg_hba.conf` (`SCRAM-SHA-256` + IP-scoped MD5), automated provisioning (**2h → 7 min**), audited `pg_class`/`pg_toast` growth (~1 GB/mo, serialized audit logs), and cut restores **17 → 7 min** (`pg_restore -j 4` + session tuning).
- **ETL, Data Recovery & Triage:** Built a **70M+ row (15 GB+)** SQL + PowerShell pipeline using `UNLOGGED` staging tables and parallel pre-cleaning (**-60% runtime**, ~4h → ~1h30); reverse-engineered an undocumented Firebird DB to recover **20 years / 10,000+ items** with zero data loss; authored **20+ runbooks** and LLM-assisted triage with sanitized schemas (**30+ → <5 min** diagnosis).

**Girafa Comunicação Interativa** — *AWS Support Engineer | Cloud Infrastructure & Web Applications* · `Sep 2022 – Apr 2024`
- **AWS, DNS & Security Response:** Managed EC2, RDS MySQL 8, CloudFront, ACM, and Route 53 across **~60 corporate domains**, executing **15+ DNS zone migrations** (`SPF/DKIM/DMARC`) without reported downtime, containing a multi-environment security incident within **24h** across **10+ environments**, and acting as English technical liaison with US/EU vendors.

---

## Selected Public Repositories

### SRE, Cloud & Reliability

| Repository | Focus | Scope |
|---|---|---|
| [`terraform-sre-observability-guardrails`](https://github.com/victormends/terraform-sre-observability-guardrails) | Detection IaC, IAM & K8s Spot HA | `v1.0.0`: Terraform modules for NRQL deadman/session alerts, CloudWatch Metric Stream filters, keyless Bedrock IAM guardrails (no wildcard `*`), and RFC 6902 Spot HA overlay |
| [`linux-bounded-service-ops`](https://github.com/victormends/linux-bounded-service-ops) | Linux SRE & Concurrency | `systemd` hardening, atomic symlink releases, `singleflight` deduplication, and secret-hygiene guards for constrained VPS hosts |
| [`llm-resilience-gateway`](https://github.com/victormends/llm-resilience-gateway) | AI-Ops Resilience | Zero-dependency Node.js LLM proxy with circuit breakers, token-bucket limits, injection guards, and mock-upstream fault-injection evals |
| [`open-finance-resilient-client`](https://github.com/victormends/open-finance-resilient-client) | Resilient API Client | FastAPI + `httpx` Open Finance fault-injection sandbox modeling HTTP `428` MFA state binding, selective retries, and `request_id` correlation |
| [`resilient-batch-reconciler`](https://github.com/victormends/resilient-batch-reconciler) | Fault-Tolerant Batch Ops | Cross-process file-locked reconciler with fail-closed corruption quarantine, idempotent checkpoints, and multi-probe telemetry fusion |
| [`guarded-forecast-publisher`](https://github.com/victormends/guarded-forecast-publisher) | Data & Release Safety | Contract-gated artifact publisher with SHA-256 input fingerprinting and 200-seed conjugate Empirical Bayes shrinkage |

### Database Reliability (DBRE) & Data Pipelines

| Repository | Focus | Scope |
|---|---|---|
| [`pg-linux-diagnostics`](https://github.com/victormends/pg-linux-diagnostics) | Linux PG 14–17 Triage CLI | `v1.0.0`: Read-only Bash/SQL toolkit (8 checks, `--check triage`, Prometheus/JSON/Markdown, Docker, slot guard) tested live against PostgreSQL 14–17 in CI |
| [`incident-response-runbook`](https://github.com/victormends/incident-response-runbook) | Incident Response & RCA | P1/P2 playbooks (`pg_wal`, Aurora MySQL saturation, EKS Spot SPOFs, `systemd` watchdogs), post-mortems, and war-room comms |
| [`pg-incident-recovery`](https://github.com/victormends/pg-incident-recovery) | Crash-Recovery Orchestration | Multi-cluster PostgreSQL recovery with `pg_controldata` WAL triage, slot monitoring, verified-dead PID cleanup, and bounded retries |
| [`pg-restore-tool`](https://github.com/victormends/pg-restore-tool) | Restore Automation | Operator-controlled PostgreSQL rebuild/restore CLI (`pg_restore -j` directory/custom, tar, sql) with safe, fast, and unsafe execution profiles |
| [`atomic-sqlite-fts5-engine`](https://github.com/victormends/atomic-sqlite-fts5-engine) | Storage & Indexing | Atomic SQLite FTS5 index builder (`_fsync_file` + `os.replace`) with deferred B-tree indexes, reader-safe swaps, integrity checks, and benchmarks |
| [`receita-cnpj-etl-pipeline`](https://github.com/victormends/receita-cnpj-etl-pipeline) | High-Volume ETL | Autonomous ETL and PostgreSQL staging pipeline (`UNLOGGED` tables, `COPY`, parallel pre-cleaning) for large Brazilian federal CNPJ open-data dumps |

---

## Technical Stack

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=aws,kubernetes,terraform,docker,linux,postgres,mysql,redis,go,python,bash,nginx&perline=12&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=aws,kubernetes,terraform,docker,linux,postgres,mysql,redis,go,python,bash,nginx&perline=12&theme=light" />
    <img src="https://skillicons.dev/icons?i=aws,kubernetes,terraform,docker,linux,postgres,mysql,redis,go,python,bash,nginx&perline=12" height="34" alt="AWS, Kubernetes, Terraform, Docker, Linux, PostgreSQL, MySQL, Redis, Go, Python, Bash, Nginx" />
  </picture>
</p>

**Observability, GitOps & Reliability:** OpenTelemetry (OTel Collector) · New Relic (`NRQL` · `NerdGraph`) · CloudWatch Metric Streams · Argo CD · Karpenter · KEDA · Airflow · `systemd` · AWS SSM · RDS Proxy / Performance Insights

---

## Education, Digital Badges & Honors

- **FGV** — Data Science & Economics *(2020–2022, 4 semesters completed)* · Full-ride national merit scholarship
- **IFPR** — Systems Analysis & Development *(2023–2024, 3 semesters completed)*
- **Training & Digital Badges** — AWS Knowledge *(Amazon EKS, Networking Core)* · New Relic Verified Foundation *(NVF)* · Linux Foundation *(LFS148 OpenTelemetry, LFS146 Cilium)*
- **Honors & Languages** — **OBMEP** Silver Medalist *(2016, top 0.01% among 18M+ competitors)* · English *(Professional Working Proficiency)* · Portuguese *(Native)*

*All public artifacts are sanitized: no client data, private hostnames, credentials, or internal support tickets.*
