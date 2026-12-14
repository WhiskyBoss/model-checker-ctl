# 模型檢驗 CTL Model Checker

Single-file, zero-dependency interactive CTL model checker (zh-Hant, mobile-first).

- Kripke-structure editor (text DSL), dead ends auto-completed with self-loops (labelled)
- CTL parser: boolean ops, EX/AX/EF/AF/EG/AG, E[φ U ψ], A[φ U ψ]
- Fixpoint labelling (least μ / greatest ν) with per-subformula satisfying sets and iteration log
- Witness paths and counterexample lassos, animated on the state graph
- `window.__app` exposes `parseModel`, `parseCTL`, `check`, `witness`

Open `index.html` in a browser. Non-profit educational use; explicit-state, teaching scale.
