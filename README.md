# Davis Rens

I'm a physicist and engineer in Berkeley working on materials ML and scientific software you can check for yourself. [Website](https://davrens101.github.io) · [LinkedIn](https://www.linkedin.com/in/davisrens/)

## Start here

- [Phonon-pairing ceiling map](https://github.com/davrens101/phonon-pairing-ceiling-map): the guide to 30+ related repositories. It separates upper bounds for Eliashberg models from bounds on electronic pair correlations in the Holstein lattice and shows where the low-frequency question is still open.
- [Sharp Eliashberg critical-temperature bounds](https://github.com/davrens101/eliashberg-tc-bounds): code and certificates for the [preprint](https://arxiv.org/abs/2611.20496) on comparison and sharp temperature bounds in the Eliashberg model.
- [Eliashberg uniqueness](https://github.com/davrens101/eliashberg-uniqueness): replay supplement for global uniqueness in multiband and anisotropic Eliashberg models without Coulomb repulsion.
- [Migdal-Eliashberg onset ceilings](https://github.com/davrens101/migdal-eliashberg-pairing-onset-ceilings): upper bounds for linear pairing onset on specified normal branches, with a one-command replay of the finite certificates.
- **Materials ML in practice:** [MACE #1798](https://github.com/ACEsuit/mace/pull/1798) fixes missing learned terms in per-atom energies; [CHGNet #255](https://github.com/CederGroupHub/chgnet/pull/255) fixes missing-label batches and energy metric weighting. Both are merged upstream.

The research links above each point to a preprint, sole author. They are mathematical results, not measurements. Where used, Lean covers the finite core only. AI agents drafted code, proofs and manuscripts under my review; disclosed in each paper.

<details>
<summary>More papers and merged contributions</summary>

- [Hidden convexity of the Eliashberg condensation energy](https://arxiv.org/abs/2611.21773) (preprint, sole author).
- [Bare oscillator cutoffs, clustering and thermodynamic limits in the Holstein model](https://arxiv.org/abs/2612.03342) (preprint, sole author).

Selected merged contributions to materials ML and scientific software:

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

These pull requests disclose AI assistance and its limits individually.

</details>
