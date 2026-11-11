This page includes important information on the ALFALFA grids and the accompanying ancillary files; the authoritative source is [Haynes et al. 2018](https://ui.adsabs.harvard.edu/abs/2018ApJ...861...49H/abstract). For directions on accessing the grids via the NRAO archive, go [here](Grid-access-via-NRAO-archive).

There is example code to work out which grid your source(s) might be in the [notebooks](../tree/docs/notebooks) folder of this repository.


# Grids
The ALFALFA grids are split into four spectral ranges. These spectral ranges overlap slightly, to ensure that galaxies always fall fully within a single grid.
| Grid    | Velocity range (km/s) |
| -------- | ------- |
|           | heliocentric optical = cz |
| a       | -2000 to 3300    |
| b       | 2500 to 7950     |
| c      | 7200 to 12,800   |
| d      |  12,100 to 17,912    |


The channels are spaced 24.4 kHz apart, which corresponds to 5.1 km/s at 1420.4058 MHz. The data are Hanning smoothed, so the effective spectral resolution is 10 km/s. 

 Note that the data at velocities from -120 km/s to 120 km/s contain the emission from the Milky Way, which is not reliably traced by ALFALFA because of the baselining scheme adopted (see [Haynes et al. 2018](https://ui.adsabs.harvard.edu/abs/2018ApJ...861...49H/abstract) for details). **The data from -120 km/s to 120 km/s should not be used for science.** Consider using the [GALFA survey data](https://sites.google.com/site/galfahi/) in this velocity range instead.

## Spatial information
The ALFALFA grids have a spatial extent of 2.4&deg;x2.4&deg;. The grids are spaced regulary, with grid centers separated by 8 minutes in right acsension and 2&deg; in declination. The pixel size is 1', and the grid shape is 144x144 pixels. The grids overlap spatially so that (unresolved) sources always fall fully within a single grid spatially.

## Stokes information
The grids have two Stokes axes: these are the LL and RR polarizations. The two Stokes parameters can be averaged together to produce Stokes I. Note that which axis is LL and which RR is unclear but that as HI emission is unpolarized, averaging to Stokes I is the appropriate approach to take. The two separate polarizations are included because RFI can be strongly polarized, or a single polarization can be flagged. Thus examining the two polarizations can be used to help verify the validity of a detection.

## Useful tools for grids
Notebooks for working with the grids can be found in the [notebooks](../tree/docs/notebooks) folder of this repository. Briefly, these are:
- [example_DECaLS_overlay.ipynb](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/blob/main/notebooks/example_DECaLS_overlay.ipynb): How to create a total intensity HI map and overlay on a DECaLS optical image
- [GridFind.ipynb](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/blob/main/notebooks/GridFind.ipynb): How to plot grids, and find which grid a sky position is located in
- [PlotGridCatalogue.ipynb](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/blob/main/notebooks/PlotGridCatalogue.ipynb): Make plots of the ALFALFA 100 catalogue with ALFALFA grids overlaid
- [FITS_header_cleaner.ipynb](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/blob/main/notebooks/FITS_header_cleaner.ipynb): Explains the corrections needed to the FITS headers (see "Detailed grid header" below).


## Notes on special grids
There is one grid that exists outside of the standard ALFALFA grid. This is 1234+06, which was created to capture the long tail of NGC 4532 ([Koopmann+ 2008](https://ui.adsabs.harvard.edu/abs/2008ApJ...682L..85K/abstract)).

Additionally, there are a few grids that were not baselined or flatfielded. This is clearly represented in the name of these grids when downloaded from the NRAO archive, and these grids should be used with caution. These grids are:
- 0724+09
- 0732+01
- 1628+17
- 1636+09
- 1636+29
- 2148+19

## Notes on missing grids

Grids missing from SciServer
| Grid    | Missing Tunings  | Martha Notes | Checks | 
| ------  | ---------------- | ------ | ------ | 
| 0012+13 | a                |  Replaced with corrected version | Also missing in NRAO archive (KLM) | 
| 0020+11 | a                | Replaced with corrected version |
| 0100+03 | a                | Replaced with corrected version |
| 0108+03 | b                | Replaced with corrected version |
| 0108+19 | c                | Replaced with corrected version |
| 0140+35 | b                | Replaced with corrected version |
| 0756+31 | a                | Replaced with corrected version |
| 0924+23 | d                | not generated for unknown reason |
| 1052+13 | d                | horrible RFI (FAA on) so skycov poor; loads w errors |
| 1108+31 | a                | Replaced with corrected version |
| 1132+23 | d                | not generated for unknown reason | Also missing in NRAO archive (KLM) | 
| 1234+06 | b, c, d          | | Also missing in NRAO archive (KLM) | 
| 1508+27 | c, d             | |
| 1532+19 | a, b, c, d       | |
| 1532+21 | a, b, c, d       | | 
| 1532+23 | a, b, c, d       | |
| 1532+35 | a, b, c, d       | |
| 1636+01 | a, b, c, d       | |
| 1636+07 | a, b             | |
| 1636+29 | a, b, c, d       | |
| 1644+31 | a, b, c, d       | |
| 2140+29 | a, b, c, d       | |
| 2140+31 | a, b, c, d       | |
| 2148+05 | a, b, c, d       | |
| 2148+29 | a, b, c, d       | |
| 2148+31 | a, b, c, d       | |
| 2148+35 | d                | |
| 2156+05 | a, b, c, d       | |
| 2156+13 | d                | |
| 2228+13 | a                | |
| 2348+05 | b                | |

Grids where generation failed:
* 0236+11(all)  not generated; generation failed
* 0236+13(all)  not generated; generation failed
* 0236+13(all)  not generated; generation failed
* 0244+11(all)  not generated; generation failed
* 0244+13(all)  not generated; generation failed
* 0924+23d      not generated for unknown reason
* 1052+13d      horrible RFI (FAA on) so skycov poor; loads w errors
* 1132+23d      not generated for unknown reason

Survey edges without sufficient data to generate a grid
* 0300+17(all)  no skycov
* 0308+33(all)  no skycov
* 0308+35(all)  no skycov
* 0316+03(all)  no skycov
* 0724+07(all)  no skycov


## Detailed grid header
Grids contain four axes:
- two spatial axes of 144 pixels. 
- a frequency axis in heliocentric frequency units (the grid is defined in frequency -- the spacing is uniform in frequency)
- a polarization axis, with data in two polarizations. For most applications users should average the two polarizations together.

<pre>
SIMPLE  =                    T / conforms to FITS standard                      
BITPIX  =                  -32 / array data type                                
NAXIS   =                    4 / number of array dimensions                     
NAXIS1  =                  144                                                  
NAXIS2  =                  144                                                  
NAXIS3  =                 1024                                                  
NAXIS4  =                    2 
</pre>

The ALFALFA beam full-width at half maximum (FWHM) is approximately 3.5 arcminutes, and is described in detail in section 3 of [Giovanelli et al. 2005](https://ui.adsabs.harvard.edu/abs/2005AJ....130.2598G/abstract).
<pre>                                                 
BMAJ    =  0.06333333333333332 / Major axis ALFALFA beam degrees                
BMIN    =                0.055 / Minor axis ALFALFA beam degrees 
</pre>

All observations were conducted over 7 years by members of the ALFALFA survey team. Grids are named by their center position in HHMM+DD. Flux is in mJy/beam.
<pre>              
OBSERVER= 'ALFALFA Survey Team' / Observers                                     
OBJECT  = '1044+13 '           / ALFALFA data cube and grid center              
TELESCOP= 'Arecibo '           / Telescope                                      
INSTRUME= 'ALFA    '           / Receiver instrument                            
BUNIT   = 'mJY/BEAM'           / Units of flux  
</pre>

Header contains WCS information. However, note that the projection across the grids is not fully consistent. A correction to the WCS information can be applied on the fly with the [load_grid](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/blob/main/scripts/load_grid.py) function, and we recommend using this function to read grid into Python. Note, however, that this correction is imperfect and minor deviations may still occur, but are usually less than a pixel.
Also note that ALFALFA pixels were measured from the “center” of the pixel rather than the corners, which may result in 0.5 pixel offsets in some use cases.
<pre>                            
EPOCH   =               2000.0 / Epoch of RA DEC                                
VELREF  =                    2 / HELIO                                          
RESTFREQ=         1420405751.0 / Rest frequency                                 
CTYPE1  = 'RA---CAR'           / X-axis type                                    
CRVAL1  =    162.2315687471258 / Reference pixel value RA Degrees               
CDELT1  = -0.01674359374301118 / RA Degrees/pixel                               
CRPIX1  =                  0.0 / Reference pixel                                
CROTA1  =                  0.0                                                  
CTYPE2  = 'DEC--CAR'           / Y-axis type                                    
CRVAL2  =                 11.8 / Reference pixel value Dec Degrees              
CDELT2  =  0.01666666666666667 / Dec Degrees/pixel                              
CRPIX2  =                  0.0 / Reference pixel                                
CROTA2  =                  0.0                                                  
CTYPE3  = 'FREQ-HEL'           / Z-axis type                                    
CRVAL3  =     1404.97068847848 / Reference pixel value frequency (MHz)          
CDELT3  =  0.02441406317211658 / Channel width (MHz)                            
CRPIX3  =                  0.0 / Reference pixel                                
CROTA3  =                  0.0                                                  
CTYPE4  = 'STOKES  '           / Pol-axis type                                  
CRVAL4  =                  1.0                                                  
CDELT4  =                  1.0                                                  
CRPIX4  =                  1.0                                                  
CROTA4  =                  0.0                                                  
EQUINOX =               2000.0 / Equinox of coordinates                         
ORIGIN  = 'Cornell University' / File creation location                         
SURVEY  = 'ALFALFA '           / Survey Name       
</pre>


# Weights maps

Weights maps are not statistical weights, but should be thought of as quality flags, or rough estimates of the probability that the data is bad. The value roughly represents the fraction of data flagged, removed, or missing at each pixel/channel, with lower values representing pixels with large amounts of flagged or missing from many different causes. Please note that values are not normalized to 1, nor are they normalized across cubes, and any attempt to use them in this way should be approached with extreme caution.

# Continuum Files:
Continuum files measure the continuum emission at 21cm, and provide a way to measure and normalize, e.g., flux cubes across scales.

