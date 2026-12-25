# Rust spike — runner-drift-rearm port (BEN-3291, 2026-12-25)

Benchmark card `rust-benchmark-suite-pinned-runner-tool-b130f5` (BEN-3291, done).
Question: does Rust earn a place in Chaba's runner/fleet tooling?

## Artifact

`drift_rearm.rs` — 167-line dependency-free Rust port of the
`runner-drift-rearm.py --audit-file --dry-run` path (audit transcript parser,
finding/report classifier, SHA-256 fingerprint, JSON writer). No crates —
hand-rolled SHA-256. Compile: `rustc -O -o drift_rearm drift_rearm.rs`
(stripped ≈ 382 KB single static binary).

`audit-sample.txt` — synthetic audit transcript used for parity + timing.

## Verified parity

`findings`, `report_findings`, and `fingerprint` byte-identical to the Python
implementation on synthetic and edge-case inputs (fingerprint `9212fa50a4fe490a`
on the UNCATALOGED-line fixture).

## Results (tony-dell, min-of-10 cold runs)

| Workload | Python | Rust | Ratio |
|---|---|---|---|
| dry-run, 336-line audit | ~0.09 s / 20.9 MB RSS | ~0.001 s / 2.1 MB | ~90x / ~10x |
| dry-run, 102k-line audit | 0.28 s / 42 MB | 0.09 s / 9.9 MB | ~3x / ~4x |

## Verdict

Speed alone does NOT justify porting existing tools — drift-rearm runs ~4x/day,
so 90x of 90 ms is still 90 ms. `dispatch_repos` import cost amortizes inside
long-lived runner-agent; runner-agent port is multi-week for a once-per-boot gain.

The real Rust argument is **dependency immunity**: a static binary needs no
python3/pyyaml on the host. Best fit = NEW tools on fragile hosts (edge/phone),
not retrofits.

## Deployment note

`runner-tooling.manifest.json` (schema v2) already accepts pinned binaries —
a Rust tool is just another sha256-pinned artifact via the existing
manifest → deploy-runner-tools.yml → audit path. Zero new machinery.

## Expansion candidates (from GitHub survey, same card)

- **glidesh** (github.com/alessiopcc/glidesh) — agentless SSH infra automation
  in Rust, idempotent two-phase, KDL config. Watch-list: possible Ansible
  alternative benchmark, but our Ansible loop works.
- **Vector** (vectordotdev/vector) — Rust log/metric pipeline, ~10x Logstash.
  Candidate for the log-shipper path if MDDB ingest ever becomes CPU-bound
  (needs HTTP sink or small bridge; MDDB has no native Vector sink).
- **logsender / witness** — tiny single-binary Rust log forwarders
  (OTLP/HTTP/ES senders). Could ship host logs to MDDB HTTP directly.
- **uv** (astral-sh/uv) — Rust Python package manager; candidate to replace
  pip/pipx on hosts (dependency-immunity at the ecosystem level, not per-tool).
- Standard Rust CLI arsenal for runner/dev UX: starship, eza, bat, fd, sd,
  dust, procs, bottom, hyperfine, just, watchexec, mise, topgrade, zellij.
- **pierre** — single-binary log indexer (Loki/ES intake, BM25+hybrid). Too
  young (1 star); watch-list only.
