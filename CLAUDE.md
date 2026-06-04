# CLAUDE.md

This file guides Claude Code (claude.ai/code) when working in this repository.

## Overview

`stackone-defender` is the Python package for [Defender by StackOne](https://pypi.org/project/stackone-defender/): indirect prompt-injection defense for AI agents that use tool calls (MCP, CLI, or direct APIs). It detects and neutralizes attacks hidden in tool results (emails, documents, PRs, etc.) before they reach the LLM. It is aligned with the `@stackone/defender` npm package. CPU-only, no GPU; the ~22 MB int8 ONNX model is bundled in the wheel.

## Commands

Package manager: **uv** (Python, `uv.lock` present, `requires-python >=3.11`). Use only `uv` — do not invoke `pip`/`poetry` for dev workflows.

- `uv sync --group dev` — install all dev dependencies (includes onnxruntime, tokenizers, numpy, fasttext-ng).
- `uv run pytest` — run the full test suite (CI runs this on Python 3.11/3.12/3.13).
- `uv run pytest tests/test_integration.py` — run a single test file.
- `uv run pytest -k <expr>` — run tests matching an expression.

Build backend is `hatchling`; the wheel packages `src/stackone_defender`. There is no configured lint/typecheck step in this repo.

## Architecture

Source lives under `src/stackone_defender/` (src-layout). Public API is re-exported from `__init__.py`; the entry point is `create_prompt_defense(**kwargs) -> PromptDefense`.

- `core/prompt_defense.py` — `PromptDefense` class and `create_prompt_defense` factory. Orchestrates the two-tier defense. Key methods: `defend_tool_result(value, tool_name)`, `defend_tool_results(items)`, `analyze(text)` (Tier 1 only), `warmup_tier2()`. All synchronous (no `await`).
- `core/tool_result_sanitizer.py` — traverses tool-result structures, applies sanitization to risky string fields.
- `sanitizers/` — **Tier 1** pattern detection (sync, ~1 ms): `normalizer.py` (Unicode/homoglyph), `role_stripper.py` (`SYSTEM:`, `<system>`, `[INST]`…), `pattern_remover.py` ("ignore previous instructions"), `encoding_detector.py` (Base64/URL payloads), `leet_normalizer.py`, plus `sanitizer.py`.
- `classifiers/` — **Tier 2** ML classification: `onnx_classifier.py` (ONNX runtime, `get_default_model_path`), `tier2_classifier.py` (sentence-split → packed-chunk → batched MiniLM scoring), `pattern_detector.py`, `patterns.py`.
- `sfe/` — optional Semantic Field Extractor preprocessor (`preprocess.py`, FastText `model.ftz`); fails open if model/runtime unavailable.
- `utils/` — `field_detection.py` (risky-field config), `structure.py` (payload traversal), `boundary.py` (opt-in `[UD-…]` boundary wrappers + `generate_boundary_instructions`).
- `types.py` — `DefenseResult`, `Tier1Result`, `RiskLevel`, `MultiheadConfig`, `RiskyFieldConfig`.
- `config.py` — default configuration.

Bundled models: `src/stackone_defender/models/minilm-multihead-v5/` (the shipped int8 ONNX classifier) and `src/stackone_defender/sfe/model.ftz`. The top-level `models/` directory holds training/source model artifacts and is not part of the shipped package.

Optional extras: `[onnx]` (Tier 2 ML — onnxruntime, tokenizers, numpy) and `[sfe]` (fasttext-ng, needs NumPy 2.3+ / possibly a C++ toolchain). Tier 1 + Tier 2 are on by default; SFE is opt-in via `use_sfe=True`.

## Conventions

- Keep the Python API surface aligned with `@stackone/defender` (npm); the README maps Python snake_case kwargs to npm camelCase (e.g. `annotate_boundary` ↔ `annotateBoundary`).
- Releases are automated via release-please (`.release-please-config.json`, `.release-please-manifest.json`, `.github/workflows/release.yaml`); version is bumped in `pyproject.toml` and `CHANGELOG.md` is generated — do not hand-edit these for releases. Use Conventional Commit messages.
- `allowed` is the gating signal (when `block_high_risk=True`); `risk_level` is diagnostic and only escalates, never reduces.
