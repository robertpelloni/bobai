# bobai

**bobai — the ML / inference runtimes category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/llama-cpp | ggml-org/llama.cpp | 9bd3b96119d01ed10b26b7946d049c4a040a7d97 |
| libs/ggml | ggml-org/ggml | 1b7fc2e968acd728a254926a97e673ce375e0942 |
| libs/onnxruntime | microsoft/onnxruntime | f0fa76651e9c6fa607bdef2dab12985e65507512 |
| libs/whisper-cpp | ggml-org/whisper.cpp | c331e9ca30b539cb5104150cabd654b6d6cd011c |
