# Perseus Computing

**Infrastructure for AI agents you can inspect.**

We build **[Telarch](https://telarch.ai)**: three small open-source libraries that control what an AI agent reads and remembers, and prove what it did, plus an app that gives ChatGPT and Codex the same tools. The libraries run on your own hardware, make no outbound network connections, and every benchmark figure we publish comes with its raw data.

## What's new

- **Benchmarks re-measured at the current releases** (telarch-benchmarks v0.1.0-alpha.13, 3 Dec 2026). Every microbenchmark was run again on Harpe 0.1.0-alpha.15, Kibisis 0.1.0-alpha.19 and Argus 0.1.0-alpha.11. Harpe's median call on the larger prompt got slower, beyond run-to-run noise, and the cause is not yet bisected; each figure that moved says so beside it. The multi-process lease test now counts overlapping holds; the earlier test script reported a fixed zero there.
- **The inspector shows your own data** (telarch-openai-plugin v0.3.0, 17 Nov 2026). The inspector tool now takes context items, memory records and sealed audit events and shows them, each run through the tool that owns that data. A refused call names the argument at fault and carries a code that does not change. ChatGPT picks up the new inputs when OpenAI next scans the server; until then its inspector shows demonstration data.
- **Telarch is in the ChatGPT plugin directory** (telarch-openai-plugin v0.2.2, 16 Nov 2026). OpenAI approved the Telarch plugin for the directory that ChatGPT and Codex share. It adds seven tools served from telarch.ai/mcp: fit context into a token budget, decide which memories are current, check a writer's lease, and seal or verify an audit chain.
- **Autopoiesis is open source** (autopoiesis v0.1.0, 4 Nov 2026). Early research code for software that repairs its own recurring failures. Version 0.1.0 has the telemetry grouping, Git worktree sandboxes and test gate; the step that writes fixes is not built yet.
- **Two-pass context selection** (harpe 0.1.0-alpha.12, 3 Nov 2026). The model first sees a one-line description of every candidate, then asks for the bodies it needs; Harpe expands them inside the budget and refuses what does not fit. Each selection can write one receipt to an Argus ledger.
- **Portable knowledge bundles** (kibisis 0.1.0-alpha.13, 2 Nov 2026). okf-export writes allowlisted vault rows to an Open Knowledge Format bundle, under an export profile that denies everything else. okf-import brings a bundle back in as unverified candidates. 0.1.0-alpha.14 adds the rule that matches a query to the rows it names.

## Telarch

| Library | What it does | Learn more |
|---|---|---|
| **[Harpe](https://github.com/Perseus-Computing-LLC/harpe)** | Chooses what goes into each model call under a token budget: pinned items first, then by priority or recency while they fit, with a report of what was kept and dropped. Since 0.1.0-alpha.12, two-pass mode lets the model ask for only the bodies it needs. | [telarch.ai/harpe](https://telarch.ai/harpe) |
| **[Kibisis](https://github.com/Perseus-Computing-LLC/kibisis)** | Local, encrypted memory for agents: recall by scope, trust state and date, tombstones for values that must not come back, one writer at a time with fencing tokens and, since 0.1.0-alpha.13, portable knowledge bundles for allowlisted rows. | [telarch.ai/kibisis](https://telarch.ai/kibisis) |
| **[Argus](https://github.com/Perseus-Computing-LLC/argus)** | A record of what the agent did that shows if anyone changed it: a linear SHA-256 hash chain that names the first edited event. | [telarch.ai/argus](https://telarch.ai/argus) |

### Use it

- In Rust or Python, each library is a crate on crates.io and a package on PyPI. See the [quickstart](https://telarch.ai/#quickstart).
- In ChatGPT, the Telarch app ([source](https://github.com/Perseus-Computing-LLC/telarch-openai-plugin)) serves seven tools from `https://telarch.ai/mcp`. It is in the [ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6aea976fdfb08191bda018482c7bc72e): open Plugins in ChatGPT, search for Telarch and install it.
- In Codex, the same directory lists it (Plugins in the ChatGPT desktop app, or `/plugins` in Codex CLI). To install from GitHub instead, add the repository as a plugin marketplace, then add a plugin:

  ```sh
  codex plugin marketplace add Perseus-Computing-LLC/telarch-openai-plugin
  codex plugin add telarch-local@perseus-telarch-plugins
  ```

  `telarch-local` runs on your machine against the Python libraries. Details: [telarch.ai/chatgpt](https://telarch.ai/chatgpt).

## Autopoiesis

**[Autopoiesis](https://github.com/Perseus-Computing-LLC/autopoiesis)** is early research on software that repairs its own recurring failures. Version 0.1.0 reads JSON Lines or Argus telemetry, groups recurring errors and gives each candidate a Git worktree where your tests run. Writing the fix, real challenge tests, the security checks and a command-line `cycle` that runs the engine are not built yet. The PyPI name belongs to another project, so install from GitHub:

```sh
pip install "git+https://github.com/Perseus-Computing-LLC/autopoiesis"
```

## Measured, with raw data

Medians of 5 runs of [telarch-benchmarks](https://github.com/Perseus-Computing-LLC/telarch-benchmarks) at release tag v0.1.0-alpha.13, with synthetic data on one EC2 m8azn.metal-12xl bare-metal server. Every run, its range and the command that reproduces it are on [telarch.ai/evidence](https://telarch.ai/evidence).

- **78.3%** fewer tokens sent to the model over 100,000 simulated agent turns, with 0 turns over the 1,200-token budget (Harpe).
- **0** times two holders had the same lease, in 64,000 contended attempts from 16 and 32 threads (Kibisis).
- **195.4 ms** to find one edited event among 1,000,000 (Argus).

### Standard long-term memory evaluations

Current release (kibisis 0.1.0a19, harpe 0.1.0a15, argus-ledger 0.1.0a11, shipped defaults), measured 2 December 2026. Telarch packs up to 8,000 tokens per question; full context sends the whole history, up to the reader's window; BM25 RAG is plain BM25 retrieval into the same budget. Judges: `gpt-4o-2024-08-06` for LongMemEval-S, `gpt-4o-mini` with the mem0 J prompt for LoCoMo (the same model family as the reader). Brackets are paired-bootstrap intervals at the 95 percent level.

| Benchmark | Reader | Questions | Telarch | Full context | BM25 RAG | Telarch vs. full context | Telarch vs. BM25 RAG |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **LongMemEval-S** | gpt-4o-mini | 500 | **72.40%** | 54.20% | 71.40% | **+18.20 pts** `[+13.80, +22.60]` | +1.00 pts `[-1.40, +3.60]`, tie |
| **LoCoMo (J)** | gpt-4o-mini | 1,540 | 71.49% | **75.06%** | 69.35% | **-3.57 pts** `[-5.42, -1.76]`, loss | +2.14 pts `[+0.90, +3.23]` |
| **LongMemEval-S**, offline | Qwen3-8B | 500 | **70.80%** | 27.20% (32K cap) | not run | **+43.60 pts** `[+38.60, +48.60]` | – |
| **LoCoMo (J)**, offline | Qwen3-8B | 1,540 | 68.90% | 67.73% (32K cap) | not run | +1.17 pts `[-1.47, +4.01]`, tie | – |

Telarch beats full context on LongMemEval-S but ties plain BM25 retrieval there. LoCoMo histories fit the reader whole, and full context wins; most of the loss is on multi-hop questions. The offline rows ran Qwen3-8B on one NVIDIA A10 with no outbound network (`unshare -n`); its 32K window cuts the full-context histories. LoCoMo is CC BY-NC 4.0. BEAM and MemoryAgentBench were last measured in October 2026 on kibisis 0.1.0a7 and have not been re-run; that table, fault-injection results and a 2-vCPU ARM footprint are on [telarch.ai/evidence](https://telarch.ai/evidence#evaluations).

A smaller comparison against BM25 retrieval and our own emulation of a flat-fact store (LongMemEval-S, 30 questions) is on [telarch.ai/evidence](https://telarch.ai/evidence#comparisons), with its limits.

## Plainly

- The libraries are alpha (latest releases Harpe 0.1.0-alpha.15 · Kibisis 0.1.0-alpha.19 · Argus 0.1.0-alpha.11), and interfaces will change. The microbenchmark figures under "Measured, with raw data" were measured at Harpe 0.1.0-alpha.15 · Kibisis 0.1.0-alpha.19 · Argus 0.1.0-alpha.11; the evaluation table names the releases it ran.
- No independent security review or certification of the libraries has been completed.
- Encryption at rest is in the Python Kibisis package. The Rust crate keeps memory in RAM and does not encrypt it.
- Leases coordinate one machine. They are not a network lock service.
- Argus detects edits and cannot prevent them. Keep the newest hash where the writer cannot change it, and verify against it.
- The hosted app tools are JavaScript versions of the methods. They keep nothing between calls; for persistent memory, use `telarch-local` or the libraries.

## Company

Perseus Computing LLC · Austin, Texas · CAGE 22JC5 · UEI PJS2LW7HAK35 · NAICS 541715

* **Joint Certification Program:** DD Form 2345 active through August 2031 (self-attested)
* **NIST SP 800-171:** SPRS score 110 of 110, self-assessed August 2026. Not a third-party assessment.

Software is released under the **MIT License**. **Contact:** [contact@perseuscomputing.com](mailto:contact@perseuscomputing.com) for integration, teaming and security reports.
