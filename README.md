# Hydrogen Lab for Linux

Explore how water and rock can generate hydrogen and how dissolved H₂ and free gas move through a reservoir. The desktop app works in English and Dutch. Select **ⓘ** beside a parameter or result to see its meaning, assumptions and sources without leaving the screen.

## Download 1.20.9

[**Download Hydrogen Lab 1.20.9 for Linux x86-64 (ZIP, 102.0 MB)**](https://github.com/Sander1999/hydrogen-lab-linux/releases/download/v1.20.9/Hydrogen-Lab-Linux-1.20.9.zip)

[Release notes and checksums](https://github.com/Sander1999/hydrogen-lab-linux/releases/tag/v1.20.9) · [Publisher signature](https://github.com/Sander1999/hydrogen-lab-linux/releases/download/v1.20.9/Hydrogen-Lab-Linux-1.20.9.zip.hlsig)

[Illustrated guide • Nederlands / English](https://github.com/Sander1999/hydrogen-lab-linux/releases/download/v1.20.9/Hydrogen-Lab-1.20.9-NL-EN.pdf) · [Heat, flow and temperature examples](https://github.com/Sander1999/hydrogen-lab-linux/releases/download/v1.20.9/Hydrogen-Lab-Examples-Temperature-1.20.9.zip)

Extract the whole application ZIP and open **Hydrogen Lab**. Choose **Run as program** if prompted. The ZIP includes examples, Python source and the English and Dutch guide in `00-START.md`. No FUSE installation is required. GitHub’s automatic source archives contain only the repository files.

### Updating from 1.20.0 or 1.20.8

In the installed application, choose **Engines → Check for updates** or **Rekenprogramma’s → Controleer op updates**. Choose the ZIP download and select a private destination. Once verification finishes, extract the new folder and open **Hydrogen Lab** from there. Keep your results outside the app directory. If you use 1.19, download the ZIP above directly.

The 1.20.0 updater checks the SHA-256 digest published by GitHub. From 1.20.8 onward, the app also requires an immutable release from this repository and verifies the publisher signature before accepting a new package. The `.hlsig` file is the detached signature for the ZIP. In 1.20.9, a background check runs after the window opens. It requests release metadata and signatures. You choose whether to download the update and when to open it. To turn off the automatic check, clear **Check for updates on GitHub at startup** under **Engines**. The manual check remains available.

ZIP SHA-256  
`66c8e83af154d74413d103501f4c008193d133e05f6dfbcb68d70c1aee72954d`

On first use, choose **Download and open**. The app verifies and installs a private Python environment with [open-DARTS 2.1.0](https://pypi.org/project/open-darts/2.1.0/) and [IPhreeqc](https://www.usgs.gov/software/phreeqc-version-3) under your home directory. Allow 453 MB of downloads and 2.5 GB of free space. You can then run calculations offline.

## Try a calculation

1. Open **Example files → Hydrogen along a fault**. Change the supply, duration, maximum time step or grid. Use **Rock and grid** for layers and **Edit fault** for fault geometry.
2. Select **Review inputs → Trust and check grid**. Check the cell count and solver. Choose **Approve and run** and select an output folder outside the app.
3. Play the 3D sequence or inspect a cell. Choose **Edit inputs** to make a variation. Under **Results → Compare runs**, compare two runs at the same end time and save their differences as CSV.

For an iron balance, choose **Rock reactions → Iron partition · 3D test**. Compare fixed mineral activities with dynamic iron partitioning among olivine, serpentine, brucite and magnetite. Select a mineral in the 3D view and move the time slider to inspect the changes.

## Run a heat and flow calculation

In **Reservoir balance → Inputs → Heat transport**, choose **Open heat example**. If another heat example is already open, use **Open JSON** and select `examples/Reservoir/10-Thermal-feedback.json`. Save your changes before opening a new example.

1. Choose **Review model**. The requested 4 × 2 × 6 grid becomes 5 × 2 × 6 when fitted to the geological contacts.
2. Scroll down to **Run model**. The solver iterates the cell energy balance with open-DARTS 2.1.0, updating density, phase split, pressure, flow and reactions before accepting each step. **Compare A–D** separates the initial state and water boundaries, prescribed supply, local reactions and their combination.
3. Choose **Results → Explore in 3D**. Switch between cell temperature, change since the initial state, cumulative reaction heat and H₂. At day 0.08 the example has formed about 4.27 g H₂ and contains 18.20 g in total. The largest temperature change is about 0.0142 °C.
4. Use `energy.csv` for accepted steps, `series.csv` for the time history and `balance.json` for the mass and energy checks. Keep the PVD and accompanying files together for ParaView.

Heat includes conduction across faces, energy carried by flowing components, water vaporisation in the hot model and heat from local reaction extents. Heat capacities and conductivity are effective inputs. The top and base are insulated unless you set heat fluxes. A positive flux adds heat. Choosing a reaction heat factor of zero retains the reactions.

### Fixed temperatures and observations

- The earlier `09-Temperature-profile.json` keeps temperatures fixed. At 0.5 day its synthetic 288-cell grid forms about 44.802 g H₂. Enabling heat transport with the same starting profile gives about 44.807 g in the matching case in the examples ZIP. Numerical resolution and reaction assumptions can have larger effects.
- A temperature input can be a depth profile, a 3D grid or cell values for one fitted mesh. Check any change from grouping temperatures and cell counts after fitting. With heat enabled the field sets the **starting temperature**.
- **Check temperature** compares a separate observation CSV with cells along a well path using measured depth. With heat enabled this comparison is against the initial state. It leaves the model unchanged.
- Choose **Run in background** to monitor or pause a job in **Calculations**. Keep the computer awake. The default setting requires AC power.

## Explore uncertainty

**Reservoir balance → Uncertainty** supports paired scenarios. Open `11-Thermal-paths.json`, review the fault permeability ranges and choose **Review model → Run study**. The same four sets of inputs are used for throughflow, closed boundaries and an optional outlet. The example runs twelve small cases to demonstrate the controls. Increase the sample before interpreting percentiles. Use a fixed seed, inspect failed draws, compare sample halves and refine the grid and time step separately. Specify correlations in the latent Gaussian variables when needed. The output also reports correlations after transformation.

The reservoir view uses **increasing percentiles**. P10 is the lower tenth and P50 the median. You can change the number of bins from 2 to 200 without rerunning the solver. A tangent and reference distribution help inspect the shape. Use field evidence to justify any probability distribution you select.

<details>
<summary>Separate Monte Carlo screen and percentile conventions</summary>

The separate **Monte Carlo** screen supports 3–10,000 spatial draws and up to 1,000 draws for the other study types in this view. Vary up to four independent inputs using uniform, log-uniform or triangular sampling. Keep the seed, input order, model and ranges fixed when comparing numerical settings. You can resume an interrupted spatial study and change the histogram to 1–200 bins after completion without repeating the calculations.

Review the fitted grid before starting. The saved frame count includes the initial state. The limits are 24,000 cells, 25 saved states and 300,000 cell states in total. Each draw uses the selected solver. For eligible symmetric porosity studies, open-DARTS can use a previous solution as an initial guess while retaining separate initial conditions and mass balances.

On this separate screen the default exceedance convention shows P90 at the low end, P50 at the median and P10 at the high end. You can switch to ordinary percentiles. Review the distribution and individual draws before interpreting the tails. Incomplete studies retain their status and available inputs. Only completed studies report percentiles.

</details>

## Interpreting a scenario

- The coupled models use one interval at a time, **25–180 °C** or **220–245 °C** in every cell. Hot spatial cases require **50–300 bar absolute** and **0.1–1 mol NaCl/kg water initially**. Temperatures outside the model range stop the calculation.
- The [IAPWS reference](https://iapws.org/public/documents/yW0H3/HenGuide.pdf) describes the dilute limit in pure water. Hot brine partitioning depends on an assumed salt correction. Pressure, composition and redox assumptions affect the result. A gas-phase inventory is different from cumulative export.
- **Reaction** can iterate mineral activities within each step. The brucite thermodynamic reference, Fe partitioning and the amount of accessible rock can strongly change predicted H₂ formation. Treat alternative thermodynamic references as separate scenarios.
- Outputs describe the stated assumptions. They do not establish reserves, recoverable production or conditions at a particular well. Site estimates require independent geological, fluid and connectivity evidence.

Other examples cover calcite equilibrium, reactions involving olivine and brucite, tracer breakthrough, hydrogen properties and production from five wells. The Cerro Pabellón scenarios use **prescribed H₂ supply** and interpreted geology. They test transport and retention. They cannot establish field occurrence, natural generation rates or reserves.

<details>
<summary>System requirements and optional ParaView</summary>

Use a recent Linux x86-64 desktop with glibc, X11 or XWayland, system Python 3.9 or later with safe tar extraction, Tk or Zenity, CA certificates, OpenSSL 3 for update verification and internet access on first use.

The native 3D viewer works independently. The optional [ParaView 6.1.1](https://www.paraview.org/download/) renderer requires a separate download of about 827 MiB, 4.5 GB free, system graphics libraries and libpciaccess.

</details>

<details>
<summary>Reference values for the 288-cell example</summary>

Feed supplies 2.4 kg of H₂ over 120 days. The table shows the final H₂ mass in the target zone.

| Maximum step | open-DARTS 2.0.0 | open-DARTS 2.1.0 |
| --- | ---: | ---: |
| 2 days | 0.79694610 kg | 0.79693361 kg |
| 1 day | 0.79604803 kg | 0.79604803 kg |

Values are rounded to eight decimal places. Changing the step limit affected this result more than changing the solver version. Agreement between versions alone cannot establish time-step convergence.

The table refers to the earlier 288-cell benchmark. Version 1.20.8 was tested under emulated Debian x86-64 with Xvfb, including the iron example, 3D fields, three 360-day Block24 simulations and a separate 100-draw short study. Those tests used preverified runtime downloads. For 1.20.9 build 12019 the Linux desktop and open-DARTS runs were tested under Debian 13 x86-64 in QEMU using verified runtime archives. A separate Apple silicon build ran matching cases. These checks cover model behaviour on the tested setups. A clean installation on every Linux distribution is outside their scope.

</details>

The package includes data credits and upstream software notices. No project-wide open-source licence has been selected.
