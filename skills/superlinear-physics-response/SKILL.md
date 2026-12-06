---
name: superlinear-physics-response
description: SuperLinear/SUS2 capability audit and physical-response workflow for elastic response, local curvature, phonon stability, and physics-guided crystal generation.
---

# SuperLinear Physics Response

Use when assessing or extending SuperLinear/SUS2 physical responses for crystal generation, screening, or property calculation.

## Workflow

1. **Scope.** Identify the material system, model weights, target response, equilibrium conditions, generator (if any), and computation budget. Finish with explicit known inputs and unresolved prerequisites.
2. **Audit.** Inspect the actual upstream revision and the installed interface. Read [capabilities](references/CAPABILITIES.md) when locating EFS, elasticity, curvature, phonon, transport, or parallel execution capabilities. Finish with a capability matrix containing source paths, revision, supported/derived/unverified status, and model applicability.
3. **Qualify.** Establish energy/force/stress units and signs, periodic geometry, element mapping, and valid perturbation range. Compare the response against a suitable independent reference and record errors and failures. Finish with reproducible evidence or a stated blocker.
4. **Decouple.** Separate physical evaluator, response estimator, sampling policy, generator adapter, and offline validator. Expose results with provenance and validity; leave generator-specific state and timestep handling in its adapter. Finish with explicit dependency boundaries.
5. **Evaluate.** For online use, compare matched compute budgets, independent endpoint properties, valid unique structures, and failure rates against unguided and post-generation baselines. Report measured latency and coverage, not assumed speedups. Finish with a reproducible decision to proceed, revise, or stop.

## Branches

- Implementing the reusable response layer or first generator integration: read [PRD](references/PRD.md) for the proposed scope and acceptance gates.
- Starting a Codex implementation session: use [handoff prompt](references/CODEX-PROMPT.md).

## Guardrails

- Treat noisy, non-equilibrium response as a local proxy, not a certified material property. Qualify a predicted clean geometry before evaluation.
- Model-parameter derivatives are not structural derivatives; distinguish clamped-ion and relaxed-ion response, local curvature and full Brillouin-zone phonon stability.
- Use only model weights qualified for the relevant chemistry and configurations. Reject invalid or out-of-domain inputs; record abstentions explicitly.
- Keep code, weight access, license, and numerical qualification separate. Source availability does not imply a usable or scientifically validated model.
