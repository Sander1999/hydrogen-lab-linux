# Hydrogen Lab for Linux

Explore how water and rock can generate hydrogen and how dissolved H₂ and free gas move through a reservoir. The desktop app works in English and Dutch. Select **ⓘ** beside a parameter or result to see its meaning, assumptions and sources without leaving the screen.

## Download 1.20.0

| Linux x86-64 | How to start |
| --- | --- |
| [**AppImage**](https://github.com/Sander1999/hydrogen-lab-linux/releases/download/v1.20.0/Hydrogen-Lab-1.20.0-x86_64.AppImage) | Allow the file to run as a program and open it. Requires FUSE. |
| [**ZIP with examples and Python source**](https://github.com/Sander1999/hydrogen-lab-linux/releases/download/v1.20.0/Hydrogen-Lab-Linux-1.20.0.zip) | Extract the whole folder and open **Hydrogen Lab**. Choose **Run as program** if prompted. Works without FUSE. |

Both downloads contain the same app. The ZIP includes the English and Dutch guide in `00-START.md`. The [release page](https://github.com/Sander1999/hydrogen-lab-linux/releases/tag/v1.20.0) lists the SHA-256 checksums for both unsigned research builds. GitHub’s automatic source archives contain only the repository files.

**Upgrading from 1.19?** Download 1.20.0 here once. Starting with 1.20.0, use **Engines → Check for updates** or **Rekenprogramma’s → Controleer op updates**. The app checks for newer stable releases, verifies the downloaded package against the published SHA-256 digest and leaves opening it to you. Keep your results outside the app folder.

On first use, choose **Download and open**. The app verifies and installs a private Python environment with [open-DARTS 2.1.0](https://pypi.org/project/open-darts/2.1.0/) and [IPhreeqc](https://www.usgs.gov/software/phreeqc-version-3) under your home directory. Allow 453 MB of downloads and 2.5 GB of free space. You can then run calculations offline.

## Try a calculation

1. Open **Example files → Hydrogen along a fault**. Change the supply, duration, maximum time step or grid. Use **Rock and grid** for layers and **Edit fault** for fault geometry.
2. Select **Review inputs → Trust and check grid**. Check the cell count and solver. Choose **Approve and run** and select an output folder outside the app.
3. Play the 3D sequence or inspect a cell. Choose **Edit inputs** to make a variation. Under **Results → Compare runs**, compare two runs at the same end time and save their differences as CSV.

## Explore uncertainty

**Monte Carlo** lets you choose 3–1,000 draws and vary up to four independent parameters. Select uniform, log-uniform or triangular sampling. Use the same seed, input order, base values and parameter ranges to compare the same draws across grid resolutions. Each case uses the selected calculation engine. The grid preview accounts for layer and fault contacts before a run. It allows up to 24,000 fitted cells and 300,000 cells × saved frames.

The default exceedance convention shows P90 at the low end, P50 at the median and P10 at the high end. You can switch to ordinary percentiles. Review the distribution and individual draws before interpreting the tails. Incomplete studies retain their status and available inputs. Only completed studies report percentiles.

## Models and assumptions

Other examples cover calcite equilibrium, reactions involving olivine and brucite, tracer breakthrough, hydrogen properties and production from five wells. The Cerro Pabellón scenarios use **prescribed H₂ supply** and interpreted geology. They test transport and retention. They cannot establish field occurrence, natural generation rates or reserves.

<details>
<summary>System requirements and optional ParaView</summary>

Use a recent Linux x86-64 desktop with glibc, X11 or XWayland, system Python 3.9 or later with safe tar extraction, Tk or Zenity, CA certificates and internet access on first use.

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

The reference runs above were recorded for the earlier 288-cell benchmark. Version 1.20.0 was checked on emulated Debian 13 x86-64 with X11. Tests covered launching the AppImage as a regular user, opening and saving a sampling plan, running the property and supply models, and verifying downloaded packages. The solver tests used prepared runtimes. A complete first-time online installation was not repeated for this release.

</details>

The packages include data credits and upstream software notices. No project-wide open-source licence has been selected.
