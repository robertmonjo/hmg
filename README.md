# Hyperconical Modified Gravity reproducibility hub

Index of the reproducibility packages for the hyperconical modified gravity (HMG) papers. Each repository below rebuilds the figures and tables of one paper from its bundled data. They are grouped by the scale or observable each paper tests.

## Galaxies

- [galaxy_rotation_curve](https://github.com/robertmonjo/galaxy_rotation_curve)
  — *Galaxy rotation curve in hyperconical universes: a natural relativistic MOND* (CQG 40, 235002, 2023; [doi:10.1088/1361-6382/ad0422](https://doi.org/10.1088/1361-6382/ad0422))
  — Python and R scripts: radial-acceleration relation, baryonic Tully–Fisher (M ~ V^4), from a single scale c/t = 6.94e-10 m/s^2 (mean gamma0/pi = 3.81 over the SPARC sample).

- [vertical_gravity](https://github.com/robertmonjo/vertical_gravity)
  — *Radial--vertical gravity decoupling in the Milky Way: Modified gravity and dark matter tests using Gaia~DR3* 
  — Self-contained reproducible release: tests 11 model variants from 7 gravity frameworks (QUMOND, STVG, CDM NFW/Einasto, f(R) screened, Refracted Gravity, VEG, and HMG) against Wang+2026 rotation-curve and vertical-potential data. HMG is competitive with CDM Einasto in ~46% of baryonic realizations and outperforms it in ~28%.

- [hmg-udg-repro](https://github.com/robertmonjo/hmg-udg-repro)
  — *Gas-rich ultra-diffuse galaxies: alleviating the MOND tension with HMG* (MNRAS 549, 2026; [doi:10.1093/mnras/stag965](https://doi.org/10.1093/mnras/stag965))
  — Python and R scripts, Table 2, beardplot figure.

- [udg_self_vicinity](https://github.com/robertmonjo/udg_self_vicinity)
  — *Self-vicinity resolves gas-rich ultra-diffuse galaxies in modified gravity* (MNRAS Letters, submitted; [doi:10.5281/zenodo.24973257](https://doi.org/10.5281/zenodo.24973257))
  — Python scripts: Table 1, the 95 per cent limits on the vicinity scale and the chi-square figure, checked against the paper by `verify_results.py`.

## Weak lensing

- [weak_lensing_flat_rotation](https://github.com/robertmonjo/weak_lensing_flat_rotation)
  — *Comparison of HMG and flat rotation velocities inferred from galaxy-galaxy weak lensing* (ApJ 982, 70, 2025; [doi:10.3847/1538-4357/adb8d7](https://doi.org/10.3847/1538-4357/adb8d7))
  — Python and R scripts reproducing the paper's figures and the MOND, gamma-HMG and eps-HMG fits to the Mistele et al. weak-lensing velocities: a0 = 1.21e-10 m/s^2 (circular) and 1.60e-10 m/s^2 (flat, fitted on the 22 independent points).

- [lensing_RAR_KiDS](https://github.com/robertmonjo/lensing_RAR_KiDS)
  — *Weak-lensing radial acceleration relation of KiDS-1000 isolated galaxies: A test of hyperconical modified gravity* (A&A 716, A64, 2026; [doi:10.1051/0004-6361/202662683](https://doi.org/10.1051/0004-6361/202662683))
  — Python scripts: Figures 1, A.1 and A.2 and Tables 1, 2, A.1 and A.2, testing HMG against MOND and LambdaCDM (analytical halo model and MICE2 simulation) on the radial-acceleration relation of isolated galaxies from KiDS-1000 galaxy-galaxy weak lensing.

## Galaxy clusters

- [hydrostatic_equilibrium](https://github.com/robertmonjo/hydrostatic_equilibrium)
  — *Hydrostatic equilibrium constraints in X-COP galaxy clusters* (ApJ 981, 195, 2025; [doi:10.3847/1538-4357/adb723](https://doi.org/10.3847/1538-4357/adb723))
  — Python and R scripts: Figures 1 and 2 (acceleration profiles of the five complete and the twelve X-COP clusters) and Table 2 (per-cluster chi^2 and significance), testing HMG, MOND and Newton against X-COP mass profiles; plus a supplementary four-cluster test.

- [distinct_acceleration_relations](https://github.com/robertmonjo/distinct_acceleration_relations)
  — *Distinct acceleration relations of galaxies and galaxy clusters from hyperconical modified gravity* (ApJ 992, 35, 2025; [doi:10.3847/1538-4357/adfcc0](https://doi.org/10.3847/1538-4357/adfcc0))
  — R scripts: Figures 1, 2, 4, 5 and Table 1 (one-parameter general model and two-parameter cluster model), with a regression test against the published values.

- [bullet_cluster_lensing](https://github.com/robertmonjo/bullet_cluster_lensing)
  — *The Bullet Cluster without dark matter? Lensing and collision velocity in hyperconical gravity*
  — Python scripts testing HMG against MOND and LambdaCDM on two observables at once: the strong-lensing deflections around the three core regions, and the collision velocity. The acceleration scale is fixed by the lensing and held fixed, so the velocity is a prediction; the timing argument is calibrated against MICE halo pairs and the bow shock is carried through as a second anchor.

- [cluster_galaxy_relation](https://github.com/robertmonjo/cluster_galaxy_relation)
  — *Hyperconical gravity from galaxy to cluster scales* (in preparation)
  — Python package: Tables 1, 2 and 3 and Figure 1, fitting the one- and two-parameter forms to 211 systems and 3936 measurements, from six ultra-diffuse galaxies to twenty lensing clusters, and scoring them against Milgromian dynamics and an NFW halo with a two-halo term on the same statistic. The acceleration scale is the cosmic 2c/t_0, with no new constant; the regression tests compare every table cell against the published values.

## Cosmology

- [inhomogeneous_cosmology](https://github.com/robertmonjo/inhomogeneous_cosmology)
  — *Study of the observational compatibility of an inhomogeneous cosmology with linear expansion according to SNe Ia* (PRD 96, 103505, 2017; [doi:10.1103/PhysRevD.96.103505](https://doi.org/10.1103/PhysRevD.96.103505))
  — Python and R scripts: SNe Ia (SCP Union2.1) distance-modulus and F_T fits, isochronous hypersurfaces, and chi^2 vs curvature for the three hyperconical projections; the three official figures are verified against arXiv:1710.09697 (v4).

- [bao_sn_bbn](https://github.com/robertmonjo/bao_sn_bbn)
  — *Coasting cosmology compatible with BAO and nucleosynthesis* (Physics Letters B, 2026, art. 141248; [doi:10.1016/j.physletb.2026.141248](https://doi.org/10.1016/j.physletb.2026.141248))
  — Python scripts: the hyperconical coasting universe (a(t) ~ t) fitted to DESI DR1 BAO, Pantheon+ SNe Ia, and primordial nucleosynthesis, with a two-parameter running projection index alpha(z) that reproduces the helium fraction Y_p and the D/H ratio (Table 1).

- [hippopede](https://github.com/robertmonjo/hippopede)
  — *Hippopede universe to model sector-dependent acceleration* (in preparation for EPJC; [doi:10.5281/zenodo.25330327](https://doi.org/10.5281/zenodo.25330327))
  — Python scripts (`run_all.py`) reproducing the figures, tables and quoted numbers from public data; an extended run adds the light-cone average, the quasar dipoles and the unbinned supernovae.

- [acceleration_theorem](https://github.com/robertmonjo/acceleration_theorem)
  — *Theorem: finite affine cosmic time produces an apparent acceleration for isotropic comoving observers* (in preparation; [doi:10.5281/zenodo.25634498](https://doi.org/10.5281/zenodo.25634498))
  — Python scripts (`run_all.py`, 109 checks) for every number of the paper, including the cosmic-chronometer test with its covariance, and a Lean 4 formalisation of the algebraic and analytic steps (139 results, no `sorry`).

## Scope

The studies span galaxy rotation, galaxy clusters, weak lensing and cosmology. New repositories join the list as papers come out.

## Citing

Cite the relevant paper together with the Zenodo DOI archived for its repository.
