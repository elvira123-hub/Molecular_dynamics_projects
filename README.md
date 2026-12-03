# MD-ML | Molecular Dynamics and Machine-Learned Potentials

This repository collects computational chemistry examples in reactive molecular dynamics, machine-learned interaction potentials, and quantum chemistry. The main walkthrough simulates the oxidation of methane in a periodic box using the ReaxFF engine in the Amsterdam Modeling Suite (AMS).

## Repository contents

| File or directory | Purpose |
| --- | --- |
| [`Burning_Methane.run`](Burning_Methane.run) | AMS run script with initial coordinates, molecular dynamics settings, and the ReaxFF force field selection. |
| [`CuHe_NN_potential_Colab.ipynb`](CuHe_NN_potential_Colab.ipynb) | Google Colab notebook that fits neural-network potentials to a Cu⁺–He interaction energy curve from CCSD(T)/aug-cc-pVTZ data and compares them with Morse fits. |
| [`data_gaussian/crown_ether_6c2/`](data_gaussian/crown_ether_6c2/) | Gaussian 16 input and output files for MP2/def2-TZVPP geometry optimizations and vibrational frequency calculations involving a crown ether and helium. |

## Methane combustion with ReaxFF

The system starts with 50 methane molecules and 125 oxygen molecules in a cubic periodic cell. ReaxFF allows bonds to form and break during the simulation. The high temperature and initial density accelerate the chemistry so reactions can be observed on a picosecond timescale. The setup follows SCM’s [ReaxFF combustion tutorial](https://www.scm.com/doc.2026/Tutorials/MolecularDynamicsAndMonteCarlo/BurningMethane.html).

| Setting | Value |
| --- | --- |
| Initial composition | 50 CH₄ + 125 O₂ (500 atoms, 1:2.5 molecular ratio) |
| Periodic cell | Cubic, 18.9974 Å per side |
| Initial density | Approximately 1.163 g/cm³ |
| Force field | ReaxFF `CHO.ff` |
| Ensemble | NVT with a Nosé–Hoover chain thermostat |
| Initial and target temperature | 3500 K |
| Thermostat damping time | 100 fs |
| Time step | 0.25 fs |
| Number of steps | 30,000 |
| Simulated duration | 7.5 ps |

### Run the simulation

Use a POSIX shell in a writable checkout with a licensed AMS installation that includes ReaxFF. Set up the AMS shell environment so `$AMSBIN/ams` is available. The `CHO.ff` parameter file is distributed with AMS. See the [SCM command-line guide](https://www.scm.com/doc/Tutorials/GettingStarted/RunJobFromTheCommandLine.html) and the [included force fields](https://www.scm.com/doc/ReaxFF/Included_Forcefields.html).

Run this command from the repository root.

```bash
AMS_JOBNAME=burning_methane sh Burning_Methane.run > burning_methane.out
```

AMS writes the text output to `burning_methane.out` and places the trajectory in `burning_methane.results/ams.rkf`. Choose a fresh job name for each rerun to keep the previous results. In an AMS GUI session, open the results directory in AMSmovie to view the trajectory and plot quantities such as temperature and potential energy. Use molecular species counts to track CH₄ and O₂ consumption and look for CO₂ and H₂O formation. See the [SCM trajectory analysis walkthrough](https://www.scm.com/doc.2026/Tutorials/MolecularDynamicsAndMonteCarlo/BurningMethane.html).

### Recorded run

The AMS GUI job `burning_metane_project` reached step 30,000 at 7.5 ps and reported `NORMAL TERMINATION`. It ran in **533.75 seconds (8 min 54 s)** using one process in AMS 2026.108. This job used a 19.0000 Å cell. Wall-clock time varies with hardware and run settings.

## References

- Software for Chemistry & Materials. [Combustion simulation with ReaxFF](https://www.scm.com/doc.2026/Tutorials/MolecularDynamicsAndMonteCarlo/BurningMethane.html).
- Chenoweth, K., van Duin, A. C. T., and Goddard, W. A. III. *ReaxFF Reactive Force Field for Molecular Dynamics Simulations of Hydrocarbon Oxidation*. *Journal of Physical Chemistry A* **112**, 1040–1053 (2008). [DOI](https://doi.org/10.1021/jp709896w).
