# Analysis Notes — ICCAD cada0001_alpha

Source: [VacantBankruptcy101/ICCAD](https://github.com/VacantBankruptcy101/ICCAD), examined as committed June 15, 2026.

## Architecture

Requests arrive on stdin, one per line, and responses are emitted in the contest's `#RESPONSE N` / `#END N` format, mirrored to a per-testcase log. Interpretation has three layers: local detection of testcase boundaries and design read/write commands; a regex heuristic interpreter for common patterns (logic depth, path existence with exclusion, every-path-through, clock domains, cone counts, gate search, buffer replacement, dangling removal, fanout buffering, depth optimization, gate-type replacement); and an LLM agent fallback that returns a structured tool call. Both paths converge on one dispatcher, so execution is identical regardless of interpreter.

## Engine

- `netlist.py` — Verilog parser (primitives, DFFs, buses, constants, comments), NetworkX graph model, Verilog writer.
- `analysis.py` — fanin cones, logic depth with path reconstruction, path queries, clock domains, large-cone reporting, gate search, cone-signature equivalence check.
- `transform.py` — buffer replacement with two-input gates, dangling-gate removal, gate-type decomposition (e.g., OR from NAND+NOT), fanout buffer trees, depth balancing, inverter-buffer pair elimination, balanced-tree cone-depth optimization.
- Flip-flops are combinational cut points throughout.

## Limitations

- No tests, benchmark netlists, or contest results in the repository; the ~90% heuristic-coverage estimate is unmeasured.
- Documentation describes a `cada0001/` package layout with a shell-wrapper entry point; the committed layout is flat with no wrapper, so the documented invocation would not run as written from a fresh checkout.
- The source repo's committed `config.yaml` contains API credentials. They should be revoked/rotated and removed from history; the agent code already supports environment-variable fallback. No credential values are reproduced in this showcase.

Full write-up: `../research-paper.md` / `../research-paper.docx` (APA 7th edition).
