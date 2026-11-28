# Governance: how Tycheon uses Keelgate

**For research and risk analytics. Not investment advice.**

[Keelgate](https://github.com/anilatambharii/keelgate) is the safety harness: capability-scoped
tools, a deterministic policy gate, human approvals, a tamper-evident audit chain and durable
budgeted loops. Tycheon depends on it as a library, and **every `keelgate` import lives in
`src/tycheon/governance/`**. A test fails if anything else imports it, if anything imports
Keelgate's internals, or if a `try/except ImportError` falls back to running a tool without it.

## The rule that matters

> The LLM proposes; deterministic code decides.

A language model in Tycheon can draft a plan and draft report text. It cannot call a tool,
choose the date, pick the portfolio, set a limit, approve anything, or publish a report. Every
tool call is made by deterministic code through Keelgate's gateway, and the gateway, not the
caller, decides.

## What the integration provides

| Concern | How |
|---|---|
| Tool registration | `governance/_tools.py` declares nine tools with a capability, side effect, timeout and cost. A `Tool` is not callable; only the gateway runs it. |
| Capability grants | One signed, expiring grant **per agent**, exact capabilities only (Keelgate refuses wildcards). The news agent holds `news:read` and nothing else. |
| Policy | Keelgate's `finance_basic` pack plus a small fail-closed overlay (below). |
| Approvals | A paper trade always waits for a human; the approval is bound to the exact arguments, single-use, tenant-scoped. |
| Audit | Every call, refusal and decision is a record in a hash-chained, per-tenant log; `verify_audit()` fails on tampering. |
| Loop | The draft, verify, revise cycle runs on Keelgate's `Loop`: revision limit, token and time budgets, checkpoints. |
| Telemetry | OpenTelemetry spans with GenAI attributes, using the OpenTelemetry API directly. Tycheon has not adopted `keelgate.telemetry` yet. |
| MCP | Keelgate's `GovernedMCPServer` exposes the same tools, over stdio only. |

### Capabilities per agent

| Agent | Capabilities |
|---|---|
| `forecast-agent` | `forecast:run`, `calibration:run` |
| `risk-agent` | `risk:compute` |
| `backtest-agent` | `backtest:run` |
| `news-agent` | `news:read` |
| `fundamentals-agent` | `fundamentals:read` |
| `report-composer` | `report:write` |
| `trade-proposer` | `trade:paper_execute` (never auto-approved) |
| `api-reader` (REST) | the six read-only analytics capabilities |
| `mcp-agent` (MCP) | the read-only analytics, plus `trade:paper_execute` (proposals wait for a human) |

A grant carries a spend cap and expires; the runtime re-issues it at half its lifetime, so a
long-running server neither stops at expiry nor runs out of budget (a bug the tests found).

### The policy overlay

`finance_basic` is deny-by-default and only knows the capabilities it was written for. The
overlay (`governance/_policy.py`) adds two things and removes none:

1. the read-only analytics capabilities are allowed, and only as `READ`;
2. a paper trade that the pack would `ALLOW` is raised to `REQUIRE_APPROVAL` (at least one
   click, more for large notionals). The overlay can raise a decision or deny; it never lowers one.

Anything wrong at all is a denial. A property test checks, over generated inputs, that a trade
capability is never `ALLOW`. The pack's own limits still apply: per-action cap, daily exposure,
restricted symbols, and trading hours (so a proposal as of a Saturday is denied, not queued).

## Trust boundaries

* **`as_of` is not an argument.** The harness binds it in a `ContextVar` around each call and the
  tool bodies read it there. A tool input that includes `as_of` is rejected as invalid.
* **News is untrusted data.** Documents are read only by deterministic code; only numeric scores
  leave. Instruction-like documents are flagged, excluded from the aggregate, and disclosed in
  the report. No document text reaches a prompt (a test inspects every request).
* **Tenants are isolated**: grants, approvals, audit chains, paper books and stored reports.

## Outcome metrics in Keelgate evals

With `tycheon[agents]` installed, `keelgate eval run` discovers five metrics through the
`keelgate.outcome_metrics` entry points: CRPS, the coverage gap of the 90% interval, MASE against
the random walk, the one-sided Diebold-Mariano p-value (squared error) and QLIKE. All are
lower-is-better.

```python
import json
from dataclasses import asdict

from tycheon.governance._outcome_metrics import records_from_scores

with open("records.jsonl", "w", encoding="utf-8") as out:
    for record in records_from_scores(model_scores, random_walk_scores):
        out.write(json.dumps(asdict(record)) + "\n")
```

```bash
keelgate eval run --suite outcome --outcomes records.jsonl
```

- The record format is described in `tycheon/governance/_outcome_metrics.py`.
- Each metric runs in a child process (`tycheon._metrics_worker`), because of the native-library
  conflict described under Known limits.
- **Coverage** is reported as the distance from 90%, because Keelgate compares in one direction.
  Achieved coverage is in the metric's details.
- Without Tycheon records (Keelgate's built-in samples), each metric shows `n=0` and `inf`.
  `report.json` then contains `Infinity`, which strict JSON parsers reject.
- A metric that cannot be computed, such as QLIKE without sample paths, is reported as a failure.

See [ADR 0013](adr/0013-keelgate-0.2-and-outcome-metric-adapters.md).

## Where Tycheon does not use Keelgate's version yet

| Area | What Tycheon does |
|---|---|
| Agent evals | pytest suites (marker `eval`) on the real gateway with `keelgate.testing.FakeLLM`, not Keelgate's eval suites. |
| Telemetry | The OpenTelemetry API, in `governance/_telemetry.py`. |
| MCP over HTTP | stdio only. This was decided against an earlier Keelgate, whose HTTP transport shared one grant across callers; it has not been re-evaluated since. |

## Known limits

- **A native-library conflict on Linux.** Keelgate's in-process Rego engine loads `regopy`, and `regopy` and `duckdb` (Tycheon's as-of store) corrupt each other's heap on Linux (found when CI crashed with exit code 134). With Keelgate 0.2.0, and again with 0.3.0, importing a library after `regopy` is enough to abort: DuckDB and torch on Python 3.12 and 3.14, and matplotlib on 3.14. `tycheon.governance` therefore imports DuckDB first, and the outcome-metric adapters, which load after `regopy` under `keelgate eval run`, import only Keelgate and compute in a child process. Tycheon therefore runs Keelgate's `RegoEngine` and `finance_basic` pack in a small worker process (`OutOfProcessRegoEngine`); any worker failure is a denial and the worker is restarted. `tycheon.governance` imports `duckdb` before `keelgate`, and pytest opts out of Keelgate's auto-loaded plugin (`-p no:keelgate`), which would load `regopy` in the test process. An application that creates a Keelgate `RegoEngine` in a process that also uses DuckDB can hit this on Linux; it is worth reporting upstream (to regopy / DuckDB).
- The verifier is rule-based: it catches wrong numbers, bad citations and missing disclosures, not
  a subtly misleading but numerically correct sentence.
- The signing key is generated per process unless one is supplied; multi-process deployments must
  supply a shared key and a shared state directory.
- Jobs are in memory; a restart loses them. There is no built-in rate limiting beyond bounded jobs
  and bounded inputs: put the API behind a proxy that does.
- Keelgate's provider clients are tested through mocked transports by Keelgate; Tycheon's real-model
  path was not run against a live provider in CI.
