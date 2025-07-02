This page includes important information on the ALFALFA grids and the accompanying ancillary files; the authorative source is [Haynes et al. 2018](https://ui.adsabs.harvard.edu/abs/2018ApJ...861...49H/abstract). For directions on accessing the grids via the NRAO archive, go [here](https://github.com/jonesmg/ALFALFA_Legacy/wiki/Grid-access-via-NRAO-archive). The definitive 


## Grids
The ALFALFA grids are split into four spectral ranges. These spectral ranges overlap slightly, to ensure that galaxies always fall fully within a single grid.
| Grid    | Velocity range (km/s, heliocentric optical = cz) |
| -------- | ------- |
| a       | -2000 to 3300    |
| b       | 2500 to 7950     |
| c      | 7200 to 12,800   |
| d      |  12,100 to 17,912    |


Information about the cubes.
Grids are delivered as fits files with the following parameters. 
For example usage, including reading in files, creating WCS, and creating basic moment maps, see this example notebook.

### Detailed grid header


## Weights maps

The weights maps are normalized to 1, but are not normalize across cubes. They should be thought of as a rough estimate of the probability that the data is bad. 

## Continuum Files:
Continuum files measure the continuum emission at 21cm, and provide a way to normalize. 


a2010 arecibo page
a2010 on caborojo
egg