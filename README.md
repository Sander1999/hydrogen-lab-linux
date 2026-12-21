# Hydrogen Lab for Linux

Explore how water and rock can generate hydrogen and how dissolved H₂ and free gas move through a reservoir. The desktop app works in English and Dutch. Select **ⓘ** beside a parameter or result to see its meaning, assumptions and sources without leaving the screen.

## Download 1.20.8

[**Download Hydrogen Lab 1.20.8 for Linux x86-64 (ZIP, 101.5 MB)**](https://github.com/Sander1999/hydrogen-lab-linux/releases/download/v1.20.8/Hydrogen-Lab-Linux-1.20.8.zip)

[Release notes and checksums](https://github.com/Sander1999/hydrogen-lab-linux/releases/tag/v1.20.8) · [Publisher signature](https://github.com/Sander1999/hydrogen-lab-linux/releases/download/v1.20.8/Hydrogen-Lab-Linux-1.20.8.zip.hlsig)

Extract the whole ZIP and open **Hydrogen Lab**. Choose **Run as program** if prompted. The ZIP includes examples, Python source and the English and Dutch guide in `00-START.md`. No FUSE installation is required. GitHub’s automatic source archives contain only the repository files.

### Upgrading from 1.20.0

In either the AppImage or ZIP edition, choose **Engines → Check for updates** or **Rekenprogramma’s → Controleer op updates**. Select **ZIP** and choose a destination. Once verification finishes, extract the new folder and open **Hydrogen Lab** from there. Keep your results outside the app directory. If you use 1.19, download the ZIP above directly.

The 1.20.0 updater checks the SHA-256 digest published by GitHub. From 1.20.8 onward, the app also requires an immutable release from this repository and verifies the publisher signature before accepting a new package. The `.hlsig` file is the detached signature for the ZIP. Updates are downloaded only when requested. You choose when to open them.

ZIP SHA-256  
`ea5ae594a3fe7bb36841215d74b7f364ca4009c116cdfd1fc4c364d2e0a33c01`

On first use, choose **Download and open**. The app verifies and installs a private Python environment with [open-DARTS 2.1.0](https://pypi.org/project/open-darts/2.1.0/) and [IPhreeqc](https://www.usgs.gov/software/phreeqc-version-3) under your home directory. Allow 453 MB of downloads and 2.5 GB of free space. You can then run calculations offline.

## Try a calculation

1. Open **Example files → Hydrogen along a fault**. Change the supply, duration, maximum time step or grid. Use **Rock and grid** for layers and **Edit fault** for fault geometry.
2. Select **Review inputs → Trust and check grid**. Check the cell count and solver. Choose **Approve and run** and select an output folder outside the app.
3. Play the 3D sequence or inspect a cell. Choose **Edit inputs** to make a variation. Under **Results → Compare runs**, compare two runs at the same end time and save their differences as CSV.

For an iron balance, choose **Rock reactions → Iron partition · 3D test**. Compare fixed mineral activities with dynamic iron partitioning among olivine, serpentine, brucite and magnetite. Select a mineral in the 3D view and move the time slider to inspect the changes.

## Explore uncertainty

**Monte Carlo** supports 3–10,000 spatial draws and up to 1,000 draws for the other study types in this view. Vary up to four independent inputs using uniform, log-uniform or triangular sampling. Keep the seed, input order, model and ranges fixed when comparing numerical settings. You can resume an interrupted spatial study and change the histogram to 1–200 bins after completion without repeating the calculations.

Review the fitted grid before starting. The limits are 24,000 cells, 25 saved states and 300,000 cell states in total. Each draw uses the selected solver. For eligible symmetric porosity studies, open-DARTS can use a previous solution as an initial guess while retaining separate initial conditions and mass balances.

The default exceedance convention shows P90 at the low end, P50 at the median and P10 at the high end. You can switch to ordinary percentiles. Review the distribution and individual draws before interpreting the tails. Incomplete studies retain their status and available inputs. Only completed studies report percentiles.

## Models and assumptions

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

The table refers to the earlier 288-cell benchmark. Version 1.20.8 was tested under emulated Debian x86-64 with Xvfb, including the iron example, 3D fields, three 360-day Block24 simulations and a separate 100-draw short study. Those tests used preverified runtime downloads. The desktop window retains the HT3 DEV label.

</details>

The package includes data credits and upstream software notices. No project-wide open-source licence has been selected.
