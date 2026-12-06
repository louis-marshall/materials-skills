# Source map: SuperLinear/SUS2

Upstream: https://github.com/hu-yanxiao/superlinear

Static audit reference: 4da47ad41e3cfdb1a515e4c616082bad16597e9a. Recheck the actual revision before implementing. Source inspection is not runtime qualification.

| Capability | Evidence / source entry | Status |
| --- | --- | --- |
| EFS, virial, volume | [Python binding](https://github.com/hu-yanxiao/superlinear/blob/4da47ad41e3cfdb1a515e4c616082bad16597e9a/interfaces/python/bindings/core.cpp#L38-L103); interfaces/python/pysuperlinear/calculator.py | Native single-structure EFS and ASE interface; verify signs, units, species mapping |
| Local bulk/shear response | [Elastic driver](https://github.com/hu-yanxiao/superlinear/blob/4da47ad41e3cfdb1a515e4c616082bad16597e9a/dev_src/drivers/elastic_const.h#L50-L97) | Derivable from paired stress probes; legacy driver needs sign, symmetry and relaxation checks |
| HVP and local curvature | EFS interface; src/basic_mlip.h | Derivable from paired force probes; analytic structural second/third derivatives unverified |
| Phonon and lattice thermal conductivity | [phonons.py](https://github.com/hu-yanxiao/superlinear/blob/4da47ad41e3cfdb1a515e4c616082bad16597e9a/interfaces/python/pysuperlinear/phonons.py); interfaces/python/README.md | Existing finite-displacement workflows for relaxed periodic structures; offline reference, not per-step default |
| Parallel execution | core.cpp lines 82–83; phonons.py; [LAMMPS Kokkos](https://github.com/hu-yanxiao/superlinear/blob/4da47ad41e3cfdb1a515e4c616082bad16597e9a/interfaces/lammps/README.superlinear-kokkos.md) | Python retains GIL; independent CPU processes. Kokkos exists separately; direct batched PyTorch GPU integration unverified |

## Interpretation

- EFS gradients with respect to coefficients (CalcEFSGrads, CalcStressesGrads) are training derivatives, not position Hessians.
- Isotropic strain probes estimate local volumetric response; shear probes estimate directional response. On unrelaxed geometries these are not equilibrium moduli. Validate against relaxed-ion elasticity and independent references.
- A force-difference HVP estimates curvature along a selected perturbation; negative curvature can indicate an unstable direction near a stationary point. A primitive-cell probe cannot establish full phonon stability.
- Existing phonon/transport workflows require accepted relaxed structures and convergence checks; the transport implementation excludes several scattering contributions and does not itself certify convergence.
- Check finite differences over multiple step sizes, cutoff smoothness, stress sign and volume normalization. For model weights and licensing, inspect actual metadata and upstream terms.

Read upstream tests and current documentation for implementation details rather than copying invocation syntax here.
