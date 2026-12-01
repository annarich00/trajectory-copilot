# Trajectory CoPilot

Trajectory CoPilot is a research prototype for translating natural-language orbital-operations requests into explicit trajectory problems, deterministic physics calculations, and independently checked operator-facing results. The idea is to program an agentic AI framework that could be use-able in an operational setting, rather than just using agents for research/development. This means time is of the essence and deterministic measures must show what tools/information the agents accessed in order to produce a result.

The baseline contains:

- Pi skills under `.pi/skills/`
- controlled physics material in `reference/SOURCE.md`
- Pi tools under `.pi/extensions/`
- Pi subagents under `.pi/agents/`
- CW, two-body, optimization, and verification modules in `src/`
- baseline tests in `tests/`
- representative YAML cases in `examples/`
- formalizer evaluation artifacts in `evaluations/`

## Final Project Presentation
My final project presentation is accessible via Canva here: https://canva.link/rdqaq45rxhae2ey
- this presentation shows the framework used by the agent within each problem set-up

## Project Details
Other folders include useful looks into the development of this project:
- `artifacts` holds different runs, visuals from these runs, and evaluations I used to test the framework and source code
- `backlog` holds the break-up of tasks used throughout the semester to iterate upon the project
- `docs` includes an array of markdown files used during various times in the semester to implement many parts of the project and allowed for restarting sessions within pi so agents could refer to these files
- `evidence` was used during a check of my source code against a trusted, but deprecated, poliastro code base for astrodynamics calculations
- `examples` was used at the beginning of the semester to test the framework and wasn't used much later on, however, provided a useful first verification run without a sandbox
- `research` was used to gather a corpus of open source GMAT code examples for a subagent to review/check against throughout the typical flow
- `scripts` are accessed by various pi tools in order to run the source code and access GMAT correctly
- `site` allows the recorded demos to be available at the link below
  
## Recorded rendezvous demo

Open the [recorded rendezvous demo on GitHub Pages](https://annarich00.github.io/trajectory-copilot/) or, after cloning, open [`site/demo-visualization-pipeline.html`](site/demo-visualization-pipeline.html) directly. It replays three recorded rendezvous cases without a server or API key.

- **Demo A:** GMAT comparison is not verified (`NUMERICAL_DISAGREEMENT`).
- **Demo B:** GMAT comparison is verified at a 20 m position tolerance and 0.05 m/s velocity tolerance.
- **Demo C:** model selection is `UNSUPPORTED`, so it stops before a solve or GMAT verification.
- **Demo D:** Ran simulations over time periods up to 5 times the orbital period, showing the Pareto front trade-off of fuel versus time.

## Reproducible setup

From a clean checkout on a system with Python 3.12 or newer:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
.venv/bin/python -m pytest -q
```

On Windows, replace `.venv/bin/python` with `.venv\\Scripts\\python.exe`.

The recovered baseline was originally exercised with Python 3.12.14, NumPy 2.5.3, and pytest 9.1.1. See `docs/baseline-provenance.md` for origin and baseline results.

This project intentionally uses plain `venv`/`pip` (not `uv`) for the core environment; see `docs/uv-adoption-decision.md` for the recorded decision and rationale, including why `uv` is used elsewhere in this repo for the isolated Poliastro verification environment only.
