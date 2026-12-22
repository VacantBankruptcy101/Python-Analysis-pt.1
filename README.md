# Python Analysis Pt. 1 — ICCAD 2026 Contest Problem A

Portfolio showcase by **Daniel Fowler**, part one of the Python analysis series.

This repository showcases the project at [VacantBankruptcy101/ICCAD](https://github.com/VacantBankruptcy101/ICCAD): **cada0001_alpha**, a submission to Problem A of the 2026 CAD Contest at ICCAD, "LLM-Assisted Netlist Exploration and Transformation." The system accepts natural-language requests about a gate-level Verilog netlist and executes electronic design automation (EDA) operations in response.

## Key findings

| Aspect | Finding |
| --- | --- |
| Architecture | Hybrid interpretation: local regex heuristics first, LLM only as fallback for novel phrasings |
| Heuristic coverage | Project documentation estimates ~90% of contest request patterns handled with no LLM API call |
| LLM fallback | Provider-configurable (OpenAI gpt-4o-mini or Anthropic claude-haiku-4-5, temperature 0.2), returns structured tool calls |
| Operation surface | 18 dispatched operations: depth/path/cone/clock-domain analysis plus buffer insertion, gate replacement, dead-logic removal, and cone-depth optimization |
| Engine size | ~2,100 lines of Python across six modules (main loop, agent, dispatcher, netlist, analysis, transform) |
| Timing semantics | Flip-flops treated as combinational cut points, matching real timing analysis |
| Statefulness | Remembers the last gate search so follow-ups like "replace the found buffers" resolve in context |
| Evidence gap | No tests, benchmarks, or contest results in the repo, so coverage and correctness claims are unverified |

The central design finding: deterministic tools do the engineering, and the language model only interprets what rules cannot. A misinterpretation can select the wrong operation, but it cannot invent an invalid transformation, because every executable operation is a bounded function in the dispatcher.

## Contents

- `research-paper.md` — APA 7th edition research paper documenting the key findings
- `research-paper.docx` — the same paper as a formatted Word document
- `docs/analysis.md` — analysis notes: architecture, module inventory, limitations
- `data/module-inventory.csv` — the source project's modules and sizes

## Source project

- Repository: https://github.com/VacantBankruptcy101/ICCAD
- Contest: 2026 CAD Contest @ ICCAD, Problem A (Cadence Design Systems)
- Dependencies: Python 3.8+, networkx, pyyaml; standard library only for LLM API calls
