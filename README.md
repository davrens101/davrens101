# Davis Rens

I'm a physicist and engineer in Berkeley working across AI, quantum computing, semiconductors, cryogenics and energy. I build models, scientific software and hardware, and I like work you can check for yourself. [Website](https://davrens101.github.io) · [LinkedIn](https://www.linkedin.com/in/davisrens/)

I co-founded SuperMatics, one of 11 startups in Plug and Play's Semiconductor Accelerator, and it was acquired nine months after we started. I led a cryogenic modeling contract for the National High Magnetic Field Laboratory, and the company signed an R&D statement of work with a leading AI-chip manufacturer. Before that I went from intern to Senior Quantum Engineer at Rigetti Computing in two years, and I finished a B.S. in Chemistry and a B.A. in Physics at Berkeley in three years with a 4.0.

In November 2026 I posted 40 sole-author preprints and reports on the mathematics of superconductivity, AI-assisted under my review and not peer reviewed. I've also had fixes merged into open-source projects including Meta's fairchem, Hugging Face's Sentence Transformers, Amazon Braket, RDKit, OpenMC and Proxima Fusion's ConStellaration.

## Start here

- [Phonon-pairing ceiling map](https://github.com/davrens101/phonon-pairing-ceiling-map): the guide to 30+ related repositories. It separates upper bounds for Eliashberg models from bounds on electronic pair correlations in the Holstein lattice and shows where the low-frequency question is still open.
- [Sharp Eliashberg critical-temperature bounds](https://github.com/davrens101/eliashberg-tc-bounds): code and certificates for the [preprint](https://arxiv.org/abs/2611.20496) on comparison and sharp temperature bounds in the Eliashberg model.
- [Eliashberg uniqueness](https://github.com/davrens101/eliashberg-uniqueness): replay supplement for global uniqueness in multiband and anisotropic Eliashberg models without Coulomb repulsion.
- [Migdal-Eliashberg onset ceilings](https://github.com/davrens101/migdal-eliashberg-pairing-onset-ceilings): upper bounds for linear pairing onset on specified normal branches, with a one-command replay of the finite certificates.
- **Open source in practice:** [MACE #1798](https://github.com/ACEsuit/mace/pull/1798) fixes missing learned terms in per-atom energies; [SQDMetal #94](https://github.com/sqdlab/SQDMetal/pull/94) corrects the transmon energy ratio used in qubit design. Both are merged upstream.
- **Beyond materials:** [ConStellaration #140](https://github.com/proximafusion/constellaration/pull/140) fixes how rotational transform is used in stellarator optimization runners, and [scikit-rf #1470](https://github.com/scikit-rf/scikit-rf/pull/1470) fixes two-port conversions for microwave engineering. Both are merged upstream.

The research links above each point to a preprint, sole author. They are mathematical results, not measurements. Where used, Lean covers the finite core only. AI agents drafted code, proofs and manuscripts under my review; disclosed in each paper.

<details>
<summary>More papers and merged contributions</summary>

- [Hidden convexity of the Eliashberg condensation energy](https://arxiv.org/abs/2611.21773) (preprint, sole author).
- [Bare oscillator cutoffs, clustering and thermodynamic limits in the Holstein model](https://arxiv.org/abs/2612.03342) (preprint, sole author).

Selected merged contributions across machine learning, quantum computing, fusion and materials software:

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
| [**qujax**](https://github.com/Quantinuum/qujax)<br><sub>Quantum computing</sub> | [Handle None parameter indices before JAX array conversion](https://github.com/Quantinuum/qujax/pull/140) | **Merged** |
| [**SQDMetal**](https://github.com/sqdlab/SQDMetal)<br><sub>Superconducting qubit design</sub> | [Correct the transmon Josephson-to-charging energy ratio](https://github.com/sqdlab/SQDMetal/pull/94) | **Merged** |
| [**scikit-rf**](https://github.com/scikit-rf/scikit-rf)<br><sub>RF and microwave engineering</sub> | [Respect scattering-wave definitions in physical two-port conversions](https://github.com/scikit-rf/scikit-rf/pull/1470) | **Merged** |
| [**RDKit**](https://github.com/rdkit/rdkit)<br><sub>Cheminformatics</sub> | [Fix H-bond acceptor definitions for N atoms in BaseFeatures.fdef](https://github.com/rdkit/rdkit/pull/9783) | **Merged** |
| [**OpenMC**](https://github.com/openmc-dev/openmc)<br><sub>Nuclear and fusion simulation</sub> | [Fix default origin handling in SphericalIndependent.from_xml_element](https://github.com/openmc-dev/openmc/pull/4219) | **Merged** |
| [**DESC**](https://github.com/PlasmaControl/DESC)<br><sub>Fusion stellarator design</sub> | [Preserve caller parameter dictionaries during coil evaluation](https://github.com/PlasmaControl/DESC/pull/2400) | **Merged** |
| [**ConStellaration**](https://github.com/proximafusion/constellaration)<br><sub>Fusion stellarator optimization</sub> | [Use rotational-transform magnitude consistently in optimization runners](https://github.com/proximafusion/constellaration/pull/140) | **Merged** |
<!--CONTRIBUTIONS:END-->

These pull requests disclose AI assistance and its limits individually.

</details>
