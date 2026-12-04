# Davis Rens

Physicist and engineer working on AI for materials science: data, evals and the checks that show when a model's answer can be trusted. Berkeley, California. [LinkedIn](https://www.linkedin.com/in/davisrens/)

## Background
- Co-founded SuperMatics and was its Chief Scientific Officer from February 2026 until it was acquired in November 2026. Built ML models for materials properties, verifiable evals and RL environments for scientific AI agents, and a research pipeline where AI-written code, proofs and drafts had to pass executable checks and Lean 4.
- Rigetti Computing, intern to Senior Quantum Engineer (2024 to 2026): dilution-refrigerator cooldowns, wiring and installs, e-beam and ALD thin-film deposition, and thermal models built on live telemetry, from room temperature down to 10 mK.
- UC Berkeley, B.S. Chemistry and B.A. Physics (2024). Earlier research at Berkeley Lab (carbon nanotube device modeling) and in Peidong Yang's group (nanoparticle synthesis).

## Materials ML contributions

Selected upstream contributions:

- [CHGNet #255](https://github.com/CederGroupHub/chgnet/pull/255): Missing-label batches produced NaN losses and biased energy metrics; the fix handles empty targets and counts valid energy labels.
- [MACE #1798](https://github.com/ACEsuit/mace/pull/1798): Per-atom energies omitted learned interactions; the fix includes each learned contribution in the node-energy decomposition.
- [orb-models #181](https://github.com/orbital-materials/orb-models/pull/181): Zero-volume cells produced NaN stress gradients; the fix uses a safe denominator while preserving zero stress.
- [fairchem #2272](https://github.com/facebookresearch/fairchem/pull/2272): Hessian inference and training lost needed autograd graphs; the fix retains them when higher-order derivatives are requested.

## Theory
Sole-author preprints on Eliashberg and Holstein superconductivity. These are mathematical results with computer-assisted certificates, not experimental measurements.
- [Sharp bounds on the Eliashberg critical temperature](https://arxiv.org/abs/2611.20496) (arXiv:2611.20496), with [code and certificates](https://github.com/davrens101/eliashberg-tc-bounds)
- [Hidden convexity of the Eliashberg condensation energy](https://arxiv.org/abs/2611.21773) (arXiv:2611.21773)
- [Bare oscillator cutoffs, clustering and thermodynamic limits in the Holstein model](https://arxiv.org/abs/2612.03342) (arXiv:2612.03342)

## Merged open-source pull requests
65 pull requests merged across 40 open-source projects, mostly bug fixes in ML and scientific software. A selection:

<!--CONTRIBUTIONS:START-->
| Project | Pull request | Status |
| --- | --- | --- |
| [**CHGNet**](https://github.com/CederGroupHub/chgnet)<br><sub>Interatomic potentials</sub> | [Fix empty missing-label losses and valid-energy MAE weighting](https://github.com/CederGroupHub/chgnet/pull/255) | **Merged** |
| [**MACE**](https://github.com/ACEsuit/mace)<br><sub>Interatomic potentials</sub> | [Fix learned-interaction omission in EnergyDipolesMACE node energies](https://github.com/ACEsuit/mace/pull/1798) | **Merged** |
| [**fairchem**](https://github.com/facebookresearch/fairchem)<br><sub>Interatomic potentials</sub> | [Preserve autograd graphs for UMA Hessian inference and training](https://github.com/facebookresearch/fairchem/pull/2272) | **Merged** |
| [**Orb Models**](https://github.com/orbital-materials/orb-models)<br><sub>Interatomic potentials</sub> | [Avoid NaN stress gradients for zero-volume molecular cells](https://github.com/orbital-materials/orb-models/pull/181) | **Merged** |
| [**xrayutilities**](https://github.com/dkriegner/xrayutilities)<br><sub>X-ray scattering</sub> | [Preserve ionic scattering factors in mixed-valence crystals](https://github.com/dkriegner/xrayutilities/pull/254) | **Merged** |
| [**OpenCLIP**](https://github.com/mlfoundations/open_clip)<br><sub>Machine learning</sub> | [Don't treat scalar mean/std of 0 as unset in image_transform](https://github.com/mlfoundations/open_clip/pull/1246) | **Merged** |
| [**Sentence Transformers**](https://github.com/huggingface/sentence-transformers)<br><sub>Machine learning</sub> | [Ensure non-negative distances and zero diagonal in cosine_distance](https://github.com/huggingface/sentence-transformers/pull/4334) | **Merged** |
| [**TorchGFN**](https://github.com/GFNOrg/torchgfn)<br><sub>Machine learning</sub> | [Fix backward probabilities and gradients for resumed trajectories](https://github.com/GFNOrg/torchgfn/pull/535) | **Merged** |
| [**BayBE**](https://github.com/emdgroup/baybe)<br><sub>Experimental design</sub> | [Fix desirability posterior offsets for minimized targets](https://github.com/emdgroup/baybe/pull/956) | **Merged** |
| [**Amazon Braket SDK**](https://github.com/amazon-braket/amazon-braket-sdk-python)<br><sub>Quantum computing</sub> | [Match controlled PhaseShift with CPhaseShift in noise models](https://github.com/amazon-braket/amazon-braket-sdk-python/pull/1376) | **Merged** |
| [**Qibo**](https://github.com/qiboteam/qibo)<br><sub>Quantum computing</sub> | [Fix dagger implementation for the DEUTSCH gate](https://github.com/qiboteam/qibo/pull/2096) | **Merged** |
| [**Mitiq**](https://github.com/unitaryfoundation/mitiq)<br><sub>Quantum computing</sub> | [Fix empty observable expectation in executor](https://github.com/unitaryfoundation/mitiq/pull/3180) | **Merged** |
<!--CONTRIBUTIONS:END-->

Some of this work was AI-assisted: AI tools helped with research, implementation, tests and drafting. Limits of AI assistance and verification are disclosed in the individual pull requests, and independent human review is not implied.
