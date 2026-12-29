# João Victor Mendes

**Site Reliability & Production Support Engineer · Cloud · PostgreSQL · Linux · AI-Ops**

~4 years running and debugging production infrastructure across 500+ corporate environments and FinTech/AI cloud platforms. Focused on PostgreSQL/Aurora internals, saturation triage, Terraform-codified alerting, and keeping small Linux hosts alive under load.

<p>
  <a href="https://rioiguacu.jornalocomercio.com"><img src="https://img.shields.io/badge/Live_Production-Rio_Igua%C3%A7u_Monitor-0f766e?style=flat-square" alt="Live Production"/></a>
  <a href="https://github.com/victormends/curriculum-victor-mendes/blob/main/Joao_Victor_Mendes_Resume.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF_(EN)-1e293b?style=flat-square" alt="Résumé EN"/></a>
  <a href="https://github.com/victormends/curriculum-victor-mendes/blob/main/Joao_Victor_Mendes_Curriculo.pdf"><img src="https://img.shields.io/badge/Curr%C3%ADculo-PDF_(PT--BR)-334155?style=flat-square" alt="Currículo PT-BR"/></a>
  <a href="https://linkedin.com/in/mendes-victor"><img src="https://img.shields.io/badge/LinkedIn-mendes--victor-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Brazil-UTC--3-475569?style=flat-square" alt="Brazil UTC-3"/>
</p>

## In Production

**[Monitoramento do Rio Iguaçu](https://rioiguacu.jornalocomercio.com)** *(live since Sep 2026)* — Autonomous `systemd` hydrological telemetry pipeline integrating 5 telemetric stations, ANA historical series (since 1930), and Copel/ONS data (**>3.28M records**). Served **2.7M+ requests** and absorbed **43k req/hr** (**>20x baseline**) during a 5.5m flood with zero downtime on a **4 GB RAM / 2 vCPU** VPS using Nginx caching (`ETag`/`Cache-Control`), Python `singleflight` coalescing, `systemd` hardening (`ProtectSystem=strict`), and **120+ immutable symlink releases**.

## Selected Public Work

| Repository | Focus | Verifiable Proof |
|---|---|---|
| [`pg-linux-diagnostics`](https://github.com/victormends/pg-linux-diagnostics) | PostgreSQL 16 (Linux) | Live Docker CI (`shellcheck` + PG16): slot guard, `pg_blocking_pids`, `pg_toast`, `scram-sha-256`, `EXPLAIN ANALYZE` (`1924 -> 52` blocks) |
| [`terraform-sre-observability-guardrails`](https://github.com/victormends/terraform-sre-observability-guardrails) | Detection IaC & K8s HA | Terraform `fmt`/`validate` + Kustomize CI: NRQL deadman & distinct-session alerts, CloudWatch Metric Stream allowlists, EKS Spot `DoNotSchedule` |
| [`linux-bounded-service-ops`](https://github.com/victormends/linux-bounded-service-ops) | Linux SRE | `pytest` CI for `singleflight` deduplication, `systemd` hardening, SQLite GFS backups, and symlink releases backing Rio Iguaçu |
| [`llm-resilience-gateway`](https://github.com/victormends/llm-resilience-gateway) | AI-Ops Resilience | Zero-dependency Node.js LLM proxy with circuit breakers, token-bucket limits, prompt-injection guards, and fault-injection evals |
| [`incident-response-runbook`](https://github.com/victormends/incident-response-runbook) | P1/P2 Playbooks & RCA | Sanitized playbooks (`pg_wal`, Aurora MySQL, EKS Spot, `systemd`) with automated markdown/link/secret-hygiene CI |
| [`atomic-sqlite-fts5-engine`](https://github.com/victormends/atomic-sqlite-fts5-engine) | Storage & Indexing | Atomic SQLite FTS5 builder (`_fsync_file` + `os.replace`) with deferred B-tree indexes, reader-safe swaps, and benchmarks |

## Experience Snapshot

- **Monest** *(SRE & Production Support, Aug 2026–Present)* — Cut live Aurora CPU alert openings **~84%** (`2.5 -> 0.4/day`) via Terraform/NRQL; triaged Aurora write contention (Performance Insights / RDS Proxy) and Redis ElastiCache OOMs; shipped CloudWatch Metric Stream allowlists (**~95%** fewer metric series); recovered EC2 root-disk exhaustion via SSM and fixed single-node EKS Spot SPOFs via ArgoCD GitOps.
- **Pedroso Automação** *(Technical Support L2/L3, Jun 2024–Aug 2026)* — Sustained 500+ environments; eliminated PG WAL disk exhaustion (`pg_replication_slots` + `max_slot_wal_keep_size`), cut 30-DB crash recovery **~3h -> <5 min** and restores **17 -> 7 min** ([`pg-restore-tool`](https://github.com/victormends/pg-restore-tool), `pg_restore -j 4`), and built a 70M+ row `UNLOGGED` PL/pgSQL ETL (**-60%** runtime).
- **Girafa Comunicação** *(AWS Support, Sep 2022–Apr 2024)* — Operated EC2, RDS MySQL, CloudFront, and Route 53 across **~60 domains**, executing 15+ zero-downtime DNS migrations (`SPF/DKIM/DMARC`), 24h multi-environment security containment, and English technical liaison with US/EU vendors.

## Stack

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=aws,kubernetes,terraform,docker,linux,postgres,mysql,redis,python,bash,nginx,git&perline=12&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=aws,kubernetes,terraform,docker,linux,postgres,mysql,redis,python,bash,nginx,git&perline=12&theme=light" />
    <img src="https://skillicons.dev/icons?i=aws,kubernetes,terraform,docker,linux,postgres,mysql,redis,python,bash,nginx,git&perline=12" height="32" alt="AWS, Kubernetes, Terraform, Docker, Linux, PostgreSQL, MySQL, Redis, Python, Bash, Nginx, Git" />
  </picture>
</p>

**Observability & Ops:** New Relic (`NRQL` · `NerdGraph`) · ArgoCD · Karpenter · `systemd` · AWS SSM · CloudWatch Metric Streams · Playwright

## Background

- **OBMEP** Silver Medalist *(top 0.01% of 18M+)* · **FGV** Data Science & Economics *(full-ride merit scholarship, 4 sem.)* · **IFPR** Systems Analysis *(3 sem.)*
- **Languages:** English *(Professional Working Proficiency)* · Portuguese *(Native)*

*CI-verified proofs are public; employer metrics are summarized under NDA. All public repositories are sanitized (no client data, private hostnames, credentials, or internal tickets).*
