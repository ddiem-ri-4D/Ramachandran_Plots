# Ramachandran Plots

Ramachandran plots of the dihedral angles in a PDB structure, drawn over an
empirical background built from the Top8000 peptide set.

## Origin

This repository is a derivative of
[Joseph-Ellaway/ramachandran_plotter](https://github.com/Joseph-Ellaway/ramachandran_plotter),
by Joseph I. J. Ellaway, released under the MIT licence. The plotting code, the
Top8000 background data and the example structure all come from that project,
and its licence and author notices are kept here unchanged.

I use it for the dihedral-angle features in
[epiTCR-KDA](https://github.com/ddiem-ri-4D/epiTCR-KDA). If you are looking for
the maintained version of the tool itself, go upstream.

What differs here, beyond documentation:

- `DataFrame.append` replaced with `pd.concat`, so the code runs on pandas 2.0
  and later, where `append` no longer exists. Without this the tool fails and
  reports `ERROR: Invalid PDB file`, because a bare `except` catches the real
  error and prints a misleading message.
- The matplotlib style name is resolved at runtime, since `seaborn-poster` was
  renamed `seaborn-v0_8-poster` in matplotlib 3.6.
- `os.system("rm ...")` replaced with `os.remove`.
- Output names are built from the input file's basename, so an absolute `--pdb`
  path is no longer pasted inside `--out_dir`.

## Requirements

Python 3.8

Modules:
- NumPy
- Pandas
- Matplotlib
- SciPy
- OpenCV
- Biopython

Install with pip:

```bash
pip install numpy pandas matplotlib scipy biopython opencv-python
```

## Run Instructions

Minimal example:

```bash
python RamachandranPlotter.py --pdb /path_to_file/<file-name.pdb>
```

Optional arguments:

```
--help              : Prints a summary of the arguments.
--verbose           : Increases output verbosity.
--models <int>      : Desired model number (default: all models). Corresponds to the order in the PDB file.
--chains <int>      : Desired chain number (default: all chains). Corresponds to the order in the PDB file.
--out_dir <path>    : Output directory. Must already exist.
--plot_type <int>   : Type of angles plotted on the Ramachandran diagram. See the options below.
--save_csv          : Saves the calculated dihedral angles to a separate CSV file.
```

`--plot_type <int>` accepts any of the following integers:

```
0 : All
1 : General (all residues except Gly, Pro, Ile, Val and pre-Pro)
2 : Glycine
3 : Proline (cis and trans)
4 : Pre-proline (residues preceding a proline)
5 : Ile or Val
```

The backgrounds of the Ramachandran plots are generated using dihedral angle data from the Top8000 peptide database. These peptide structures have been solved at very high resolution, so their dihedral angles are assumed to be at their true values.

Several parameters can easily be adjusted to change the appearance of the output graph.

### All-angle plot

```bash
python RamachandranPlotter.py --pdb 6GVE.pdb --plot_type 0
```

<img src="./example_plot/AllRamachandranPlot.png" style="zoom:35%;" />

## Adjustable Variables (recommended)

| Parameter | Variable name | Description |
| :--- | :--- | :--- |
| Figure size | **`figure_size`** | Output figure size in inches, as a tuple. |
| Figure resolution | **`out_resolution`** | Resolution of the final figure (high values slow down the process). |
| Inner contour line level | **`contour_level_inner`** | Level at which to draw the inner contour lines. Should be a value between 0 and 100, representing the percentile within which dihedral angles from the Top8000 database fall. For example, a value of 96 corresponds to the area where at least 96% of dihedral angles fall. |
| Outer contour line level | **`contour_level_outer`** | Level at which to draw the outer contour lines. Should be a value between 0 and 100, representing the percentile within which dihedral angles from the Top8000 database fall. For example, a value of 15 corresponds to the area where at least 15% of dihedral angles fall. |
| Favoured region colour | **`background_colour`** | Colour of the favoured dihedral angle region that data points are plotted against*. |
| Inner contour line colour | **`contour_line_color_inner`** | Colour of the inner contour lines. |
| Outer contour line colour | **`contour_line_color_outer`** | Colour of the outer contour lines. |
| Data point colour | **`data_point_colour`** | Colour of the data points for all dihedral angle pairs. |
| Data point edge colour | **`data_point_edge_colour`** | Colour of the data point borders. |

\* Recommended sequential colour maps:
`'Greys'`, `'Purples'`, `'Blues'`, `'Greens'`, `'Oranges'`, `'Reds'`,
`'YlOrBr'`, `'YlOrRd'`, `'OrRd'`, `'PuRd'`, `'RdPu'`, `'BuPu'`,
`'GnBu'`, `'PuBu'`, `'YlGnBu'`, `'PuBuGn'`, `'BuGn'`, `'YlGn'`

A complete description of the available colour maps, and how to make your own, is available in the [Matplotlib documentation](https://matplotlib.org/stable/tutorials/colors/colormaps.html).

## Notes

Only one command is required to generate a Ramachandran plot. Previously, the CSV of dihedral angles had to be generated with a separate script. Since v2.0.2, it can be generated by passing the `--save_csv` argument.

The dependency of previous versions of Ramachandran-Plotter on Phenix has been replaced with Biopython.

You can choose the file type of the final plot when running `RamachandranPlotter.py`. Options: `PNG` (default, 96 dpi; see the table above to change it), `PDF`, `SVG`, `EPS` or `PS`.
