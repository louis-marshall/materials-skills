# Codex handoff

Read ../SKILL.md, CAPABILITIES.md and PRD.md. Inspect the actual SuperLinear/SUS2 upstream revision and the existing target project's interfaces before proposing changes.

Implement the smallest reusable physical-response MVP from PRD gates G0–G1 first. Prioritize FastElastic and CurvatureProbe using existing EFS/stress capabilities. Separate calculator, response estimation, validity checks, sampling policy and generator adapter; keep the reusable response layer free of DiffCSP/MatterGen dependencies.

Find the actual calling conventions in source. Verify weights cover the chosen crystal chemistry, units, stress sign, coordinate/cell conventions and finite-difference convergence. Use real model execution on a qualified known structure; compare against independent references and record failures. If model weights or compute access are missing, report the blocker and required input; do not substitute mock results as scientific evidence.

After G0–G1 evidence, propose the smallest G2–G3 online integration, preferably using an existing lightweight generator. Do not begin large-scale experiments before fixing the budget and acceptance thresholds. Deliver source changes, reproducible tests, benchmark results, provenance, and a concise proceed/revise/stop decision. Keep implementation choices evidence-driven; do not modify upstream or unrelated modules without explicit authorization.
