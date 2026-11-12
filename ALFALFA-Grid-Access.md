The ALFALFA grids (data cubes) are accessible via both the [NRAO archive](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/wiki/ALFALFA-Grid-Access#alfalfa-grid-access-via-nrao-archive) and [SciServer](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/wiki/ALFALFA-Grid-Access#alfalfa-grid-access-via-sciserver). Both access options are described in the sections below.

There are two versions of ALFALFA grids available:
* The [NRAO archive](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/wiki/ALFALFA-Grid-Access#alfalfa-grid-access-via-nrao-archive) hosts the ALFALFA grids in their original form. The headers in these FITS files use some out of date keywords and have offset world coordinate systems (WCS). Use the [load_grid](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/blob/main/scripts/load_grid.py) function when reading grids in Python. This will automatically apply corrections to the header on the fly.
* [SciServer](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/wiki/ALFALFA-Grid-Access#alfalfa-grid-access-via-sciserver) hosts the ALFALFA _v2.fits grid files (spectral, continuum and the associated weights files) which have had information including co-ordinates updates in the fits headers using the method described in the [FITS_header_cleaner.ipynb](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/blob/main/notebooks/FITS_header_cleaner.ipynb)

# ALFALFA Grid access via NRAO Archive
The ALFALFA data are now available on the [NRAO archive](https://data.nrao.edu/portal/#/).
Basic instructions are available  [here](https://github.com/jonesmg/ALFALFA_Legacy/blob/main/docs/grid_access.md). Here we document these instructions with images demonstrating the steps, in addition to how to view the grids via [CARTA](https://carta.readthedocs.io/en/latest/). A summary of the grids and ancillary files is [here](Grid-and-ancillary-files). The authoritative source for ALFALFA data is [Haynes et al. 2018](https://ui.adsabs.harvard.edu/abs/2018ApJ...861...49H/abstract). 

There is example code to work out which grid your source(s) might be in the [notebooks](../tree/main/notebooks) folder of this repository.

**IMPORTANT**: The NRAO archive hosts the ALFALFA grids in their original form. The headers in these FITS files use some out of date keywords and have offset world coordinate systems (WCS). Use the [load_grid](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/blob/main/scripts/load_grid.py) function when reading grids in Python. This will automatically apply corrections to the header on the fly. These corrections are explained further in the [FITS_header_cleaner.ipynb](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/blob/main/notebooks/FITS_header_cleaner.ipynb) notebook in the [notebooks](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/blob/main/notebooks) folder. Note that the WCS correction is imperfect and we generally advise the use of the catalog source coordinates or optical counterpart coordinates whenever feasible.

## Find and download grids

1. Navigate to the [NRAO data archive](https://data.nrao.edu/).
![NRAO archive landing page](https://github.com/jonesmg/ALFALFA_Legacy/blob/docs/docs/images/nrao_archive_landing_page.jpg)
<br />

2. Click on the button that says, "View Images" under the blue bar. **You must not skip this step.**
![Select "View Images" in NRAO archive](https://github.com/jonesmg/ALFALFA_Legacy/blob/docs/docs/images/nrao_view_images.jpg)
<br />

3. In the search bar type "ALFALFA_" and press Enter (other search terms, such as "A2010" and "ALFALFA", will also work, but the observation list returned isn't unique to ALFALFA). Alternatively, if you already know which grid you want, you can type its root name e.g. "0004+13", or "1052+23".
![Search A2010 in NRAO archive](https://github.com/jonesmg/ALFALFA_Legacy/blob/docs/docs/images/nrao_a2010_search.jpg)
<br />

4. On the search result row corresponding to the grid that you want, click the little clipboard icon on the far left. It will change to a green check mark, indicating that it has been added to your download stack, ready to be downloaded.
![Select for download](https://github.com/jonesmg/ALFALFA_Legacy/blob/docs/docs/images/nrao_select_download.jpg)
<br />

5. Click the blue "Download" button in the bar just above the search results.
![NRAO download button](https://github.com/jonesmg/ALFALFA_Legacy/blob/docs/docs/images/nrao_download.jpg)
<br />

6. If you want all the cubes, weight maps, and continuum files for a particular grid ID, check the box that says, "Include ancillary files" when it pops up. It is usally a good idea to select to receive the data as a single tar file.
![Select ancillary files](https://github.com/jonesmg/ALFALFA_Legacy/blob/docs/docs/images/nrao_ancillary.jpg)
<br />

7. You will receive an email from `do-not-reply@nrao.edu` letting you know your request has been submitted. After a while, you will receive another email when the data is ready to be downloaded. The email will contain both a link to a webpage where you can download the data, or a `wget` command that you can copy into a terminal.
<br />

## Remote viewing in CARTA
The NRAO archive also offers the option to load an image data product into a CARTA server remotely. In order to do this, follow steps 1-4 above, and then undertake the following steps:

a. Click the blue "View in CARTA" button
![Select "View in CARTA" NRAO archive](https://github.com/jonesmg/ALFALFA_Legacy/blob/docs/docs/images/nrao_view_carta.jpg)

b. Note that the popup now specifies "Visualize images with CARTA"
![Pop-up for CARTA in NRAO archive](https://github.com/jonesmg/ALFALFA_Legacy/blob/docs/docs/images/nrao_launch_carta.jpg)

c. Submit the request and you will receive an email from `do-not-reply@nrao.edu` letting you know your request has been submitted. When the CARTA server is ready, you will receive an email with a link that you can use to launch the CARTA server. Note that this can take a few hours, and the CARTA server is only active for an hour. Thus, this has limited utility but can be very useful if you are somewhere with limited internet capacity and want to view grids remotely, rather than downloading them.

# ALFALFA Grid access via SciServer

The ALFALFA grids (and spectra and catalogs) are available to access and work with in the [Sciserver](https://www.sciserver.org/) online platform which provides an online environment for server-side analysis of big data sets. 

Users will need a free [Sciserver](https://www.sciserver.org/) account, then can access the ALFALFA dataset by creating a Compute Container on SciServer with the ALFALFA data volume attached. A Compute container is an online area in which Jupyter Notebooks (or other code) can be run to interact locally with the data, and also provides file system access to download data cubes, spectra and catalogs. 

There is example code to work with in the [notebooks](../tree/main/notebooks) folder of this repository.
To clone the branch of this Notebook which has been specially set up for use on SciServer use 

`git clone -b sciserver https://github.com/ALFALFAsurvey/ALFALFA_Legacy.git`

The version of the ALFALFA grids on Sciserver is updated from that available on the NRAO archive. Sciserver hosts the ALFALFA ``_v2.fits`` grid files (spectral, continuum and the associated weights files) which have had information including co-ordinates updates in the fits headers using the method described in the [FITS_header_cleaner.ipynb](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/blob/main/notebooks/FITS_header_cleaner.ipynb) in the [notebooks](../tree/main/notebooks) folder of this repository. The [load_grid.py](https://github.com/ALFALFAsurvey/ALFALFA_Legacy/blob/main/scripts/load_grid.py) function applies the correction to grids downloaded from the NRAO Archive, but the function will check if the correction is applied, and will not be repeated when loading v2 grids hosted on Sciserver. 