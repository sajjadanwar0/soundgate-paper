# SOUNDGATE

Companion artifact for **"Stop Means Stop: Measuring and Repairing the
Enforcement Gap in Agent-Framework Control Primitives."**

LLM agent frameworks offer controls such as human approval, run cancellation and
timeouts. Their names and documentation suggest a barrier: while a run is paused,
cancelled or timed out, no gated side effect should execute.

This artifact measures that this does not hold across six frameworks. It then repairs
the gap with SOUNDGATE, a small gate in Rust that sits outside the framework. Its four
properties are mechanically verified over a model and differentially tested against the
deployed code.

## Reproduce in one command

```bash
./reproduce.sh --audit-only     # ~1 min: check every paper number against its committed receipt
./reproduce.sh                  # full offline reproduction (+ cargo build/test/bench)
./reproduce.sh --formal         # also re-run TLC / TLAPS / Verus / Loom (best-effort)
./reproduce.sh --live           # also re-run the live-model arms (needs API keys; see .env.example)
```

The offline path needs **no API keys**. Every check compares a committed file (raw JSONL
or an `evidence/` receipt) with the value claimed in the paper. If a receipt is missing or
different, the check fails.

## Repository layout

| Folder | What it is | Stack | Keys? |
|---|---|---|---|
| [`probes/`](probes/) | Model-free differential probes that **measure** the control-plane gap across LangGraph, LlamaIndex, MS Agent Framework, OpenAI Agents SDK, CrewAI | Python (uv) | No |
| [`probes-js/`](probes-js/) | The same probe design on **LangGraph.js** (Node), separating framework semantics from host-language concurrency | Node | No |
| [`probes-temporal/`](probes-temporal/) | The Section-3 predicates on **Temporal**, the durable-execution contrast arm (excluded from every recurrence denominator) | Python (uv) | No |
| [`exposure/`](exposure/) | The **model exposure** study: do real models emit the leak-triggering plan shape, and at what rate | Python (uv) | For live re-run |
| [`corpus/`](corpus/) | The verified **public-incident corpus** and the tracker sweep behind the occurrence lower bound | Python (uv) | No |
| [`soundgate/`](soundgate/) | The Rust **reference gate** that repairs the violations, its evidence receipts, the end-to-end integrations, eBPF/namespace mediation, and the Python (PyO3) bindings | Rust + Python | For live e2e |
| [`formal/`](formal/) | **Mechanized verification**: TLA+/TLC + TLAPS models and Verus model, with checker receipts | TLA+ / Verus | No |
| [`randgraph/`](randgraph/) | The **randomized structural sweep**: 1,000 generated workflows establishing the leak is deterministic, not incidental | Python (uv) | No |
| [`prevalence/`](prevalence/) | The **multi-effect prevalence** analysis over τ-bench gold solutions (how many tasks cross an approval gate twice) | Python | No |
| [`scripts/`](scripts/) | The static **mediation linter** (`mediation_lint.py`) | Python | No |

Each folder has its own `README.md` with exact commands.

## Python package (use the gate from Python agents)

The gate is language-independent (line-JSON over TCP). For Python-first
frameworks it also ships as a PyO3 extension and a zero-build pure-Python
client. See [`soundgate/README.md`](soundgate/README.md) and
`soundgate/python-bindings/`.

## What's committed as evidence

Raw per-run JSONL (`*/results/`) and per-claim receipts
(`soundgate/evidence/`, `formal/`) are committed on purpose, because they are the evidence.
`reproduce.sh --audit-only` derives the paper's main numbers from them again.

## Citation

The paper is published in IEEE Access: <https://doi.org/10.1109/ACCESS.2026.3740448>.
The preprint is on arXiv: <https://arxiv.org/abs/2607.14166>.

```bibtex
@article{khan2026stop,
  author  = {Khan, Sajjad},
  title   = {Stop Means Stop: Measuring and Repairing the Enforcement Gap
             in Agent-Framework Control Primitives},
  journal = {IEEE Access},
  volume  = {14},
  pages   = {168675--168700},
  year    = {2026},
  doi     = {10.1109/ACCESS.2026.3740448}
}
```

## License

MIT. See [LICENSE](LICENSE).
