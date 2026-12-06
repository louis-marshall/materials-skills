# PRD: reusable second-order physical response for crystal generation

Status: proposed research MVP; no implementation or scientific performance claimed.

## Objective

Determine whether fast SuperLinear/SUS2 physical responses can improve crystal generation beyond energy/force guidance and post-generation relaxation, while preserving valid structural diversity at matched compute cost.

## Scope and deliverables

| Priority | Capability | Observable output |
| --- | --- | --- |
| P0 | EFS adapter and applicability gate | Model identity, chemistry/geometry checks, energy, forces, stress, validity |
| P0 | FastElastic | Local bulk and directional shear response; perturbation size, units, validity |
| P0 | CurvatureProbe | Directional HVP/curvature, perturbation and diagnostics |
| P1 | SoftModeDetector | Optional estimate of low/negative curvature modes near equilibrium; explicit scope |
| P1 | BatchPhysicsEvaluator | Bounded batch evaluation, failures, per-structure timing and EFS counts |
| P1 | Generator adapter | One lightweight generator (prefer existing DiffCSP integration if available), configurable probe schedule and guidance policy |
| P1 | Offline validation | Relaxed-ion elastic reference, full phonon checks where applicable, independent evaluator/DFT reference subset, matched-budget comparisons |

## Architecture constraints

Physical evaluator -> response estimators -> typed response records -> guidance policy -> generator-specific adapter. Offline validation consumes exported structures and records independently. Depend on capabilities rather than a specific generator, scheduler, agent framework, or global calculator. Allow backend replacement; keep policy and sampling state out of the physical layer. Reuse upstream EFS and existing project interfaces before introducing new abstractions.

Input: composition, periodic cell, coordinates, weight identifier, response request, perturbation and resource budget. Output: response, units, scope (local/clamped/relaxed), validity/failure reason, model/revision, call counts and wall time. Preserve source structure; explicit status for skipped or unsupported evaluation.

## Research gates

1. G0: Inspect current upstream and existing integration; demonstrate real EFS on an in-domain known crystal, including stress-sign/unit checks. Record exact revision/weights.
2. G1: Implement independently testable FastElastic and CurvatureProbe. Compare multiple perturbation sizes, symmetry/translation invariance and suitable reference values; compare local response with relaxed-ion elasticity and HVP with an independently constructed finite-difference reference. Include invalid geometry and out-of-domain rejection. Do not claim full phonon stability from local probes.
3. G2: Measure true latency, batch throughput and CPU/GPU transfer/synchronization; report incremental EFS calls, p50/p95 latency and end-to-end sampling overhead. Choose a sparse late-stage schedule only after measuring signal reliability and cost.
4. G3: Compare paired seeds for unguided, post-generation screening/relaxation, E/F/stress guidance and response-guided generation under matched compute budgets. Record valid unique candidates, target-property hit rate, independent endpoint stability/property errors and diversity; use an independent calculator and DFT subset where feasible. If response is only useful for screening, report that result and stop claiming online benefit.

Freeze reference set, tolerances and compute budget before comparative tests; justify values from reference precision and pilot measurements. Deliver actual runnable tests and results, not mock-only validation; report blockers rather than fabricated success.

## Non-goals

No mandatory model retraining, property neural surrogate, full phonon/thermal calculation at each step, universal generator framework, analytic third derivatives, or claims of a proven physical manifold. These are separate research decisions after MVP evidence.
