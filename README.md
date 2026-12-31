# Optimal Power Flow

Economic dispatch, DC optimal power flow (DC-OPF), and AC optimal power flow (AC-OPF) in Python using Pyomo.

## Contents

- `notebooks/01-dc-opf.ipynb` formulates economic dispatch and DC-OPF, solves both with HiGHS, and compares dispatch, operating costs, line loading, locational marginal prices (LMPs), and line shadow prices.
- `notebooks/02-ac-opf.ipynb` formulates nonlinear AC-OPF using branch π-model equations and solves it with IPOPT. It reports active and reactive dispatch, transmission losses, bus voltages, line loading, LMPs, and shadow prices. It also checks a line shadow price by relaxing the rating and solving again.

Both notebooks use the PGLib-OPF `pglib_opf_case5_pjm` test system: 5 buses, 5 generators, 6 lines, and 1,000 MW of demand on a 100 MVA base. The examples use linear generation costs. DC-OPF assumes lossless active power flow and treats line ratings as MW limits. AC-OPF includes reactive power, voltage limits, losses, and apparent-power limits at both ends of each line.

## How to run

**Colab or Kaggle.** Upload the notebook you want to run and execute the cells in order. The setup cells install the dependencies. Enable internet access if required by the environment. The AC notebook also downloads IDAES extensions to provide IPOPT.

**Locally.** Install Jupyter and the dependencies for the notebooks:

```bash
pip install jupyter pyomo highspy idaes-pse numpy pandas
idaes get-extensions
jupyter notebook
```

Open the notebooks in the `notebooks` folder and run the cells in order. Once dependencies are installed, skip the installation cells at the top of each notebook. The AC notebook adds the IDAES binary directory to `PATH` when available. If IDAES extensions are unavailable for your platform, install IPOPT separately and make sure its executable is on `PATH`.

## Credits

- Test system data are from [PGLib-OPF](https://github.com/power-grid-lib/pglib-opf), case `pglib_opf_case5_pjm`.
