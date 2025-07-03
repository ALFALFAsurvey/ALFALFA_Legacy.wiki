[CARTA](https://carta.readthedocs.io/en/latest/) is an extremely versatile tool for visualizing cubes. Here we provide some basics on how to explore ALFALFA grids using CARTA.

If you have [obtained the data from the NRAO archive](Grid-access-via-NRAO-archive), you need to [first update the headers](../tree/main/notebooks/fits_header_cleaner.ipynb) to unlock all the utility of CARTA.

# Load a grid into CARTA
Launch CARTA and select a (updated) grid to load in. In the bottom left panel, change the histogram scaling to be for the entire cube instead of per channel. Say "OK" when the warning pops up - it will only take a few seconds to recalculate.
![Change histogram scaling in CARTA](https://github.com/jonesmg/ALFALFA_Legacy/blob/docs/docs/images/carta_cube_scaling.jpg)