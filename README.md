# Hydrogen Lab for Linux

A desktop workbench for exploring natural hydrogen scenarios. Review geological inputs, build a 3D grid with curved faults, run an approved open-DARTS worker, and inspect gas and dissolved H₂ in the app or export to ParaView.

## Download

Use the named **Hydrogen-Lab-Linux-1.19.0-public.zip** on the [1.19.0 AREA1a pre-release](https://github.com/Sander1999/hydrogen-lab-linux/releases/tag/v1.19.0-area1a). The automatic GitHub source archives do not include the application; the named release asset includes both the app and its Python source.

Linux x86-64, CPython 3.13 and Tk 8.6. Extract the ZIP and open `00-START.md`. The app does not install dependencies or start a solver automatically. For a check without a graphical session:

```bash
export REKENLAB_PYTHON=/absolute/path/to/your/python3.13
bash linux-controle.sh --controle
```

A new simulation requires a separate compatible open-DARTS environment. See the exact profiles and launch instructions inside the release.

## What the benchmark means

The Cerro Pabellón model compares H₂ transport for connected and weakly connected faults and a permeable cover window. It uses interpreted geometry and a prescribed hydrogen input. It does not estimate local H₂ generation, reserves or recovery. A generic case with no Chile data is included.

This is a research preview. The Linux benchmark solver, package checks and regression suite were tested separately from graphical rendering. A visible Linux desktop window has not been verified. See the included data and upstream software notices; no project-wide open-source licence has been selected.
