# ZTF Gaia periodic variables

Scalable discovery of new periodic variable star candidates in ZTF using LSDB and nested pandas.

Status: work in progress. Started November 2026. Last updated 29 November 2026.

## Question

How many periodic variable candidates in ZTF are missing from the Gaia DR3 variability catalogs, and which time series features best separate the main variable classes when sampling is uneven?

## Team

1. Ian Amukowa Mboya, project lead
2. Catherine Wanjiru Githinji, MSc Data Science
3. Dr Willice Obonyo, Technical University of Kenya, grant PI

## Data and tools

1. ZTF DR14 object and source catalogs, read from public HATS catalogs hosted at data.lsdb.io
2. Gaia DR3, read from the same host
3. LSDB 0.11.2 for catalog crossmatching and cone searches
4. nested pandas for light curves stored as nested columns
5. astropy Lomb Scargle for period searches
6. Notebooks run in Google Colab

## Method and results so far

All work is in notebooks/01_crossmatch.ipynb.

### 1. Crossmatch

We opened the ZTF object catalog and the Gaia DR3 catalog lazily with LSDB, took a cone of 0.5 degree radius centred on RA 280.0, Dec minus 5.0, and crossmatched with a 1 arcsecond radius.

1. 213,565 matched sources
2. Median separation 0.09 arcsec
3. 75 percent of matches closer than 0.19 arcsec

### 2. Nested light curves

In a smaller cone of 5 arcminute radius, we joined the ZTF source catalog to the object catalog with join_nested, giving one row per object with its light curve in a nested column.

1. 7,422 objects with light curves
2. Detections per band run from a few to more than 1,000
3. LSDB warned that the source catalog had no margin cache, so objects near tile edges may be incomplete

### 3. Period search

For objects with at least 100 good r band detections (catflags equal to 0), we ran a Lomb Scargle search between 0.02 and 50 days, with these cuts:

1. Drop periods within 0.08 of a whole number of cycles per day (sampling aliases)
2. Drop periods longer than 30 days
3. Require scatter above twice the median photometric error

A first pass without these cuts returned periods close to 1 day and 1.035 days for unrelated stars. These are sampling aliases from nightly observing and the lunar cycle, not real signals. The cuts remove them.

N objects searched: [fill in from the Cell 13 output]. Passing the cuts: [fill in].

### 4. Candidates

Four clean periodic candidates, with the period found by the periodogram:

1. Object ending 152941: 0.5925 d, power 0.76, Gaia G 14.5
2. Object ending 088045: 0.1957 d, power 0.73, Gaia G 18.7
3. Object ending 756452: 0.8027 d, power 0.47, Gaia G 16.3
4. Object ending 932560: 0.2384 d, power 0.46, Gaia G 18.3

Folding each at twice the period shows two unequal or alternating minima for at least three of them, which suggests eclipsing or contact binaries, where the periodogram peak is half the true period. These are candidates judged by eye, not confirmed classes. Dust is heavy in this field (Gaia BP minus RP between 1.5 and 3.2 for most), so colours are not used to assign types.

Figures are in the notebook. To add images, place them in a figures folder and link them here.

## Known limitations

1. The Gaia DR3 variability classification could not be queried. The Gaia archive was offline for DR4 preparation when we tried. We cannot yet say which candidates are new.
2. r band only, and one small test region
3. Single peak periodograms are weak for non sinusoidal shapes such as eclipses
4. Some objects appear twice in the joined data, so we drop duplicates by object ID

## Next steps

1. Retrieve Gaia DR3 variability labels when the archive returns, and compare
2. Multi band and multi harmonic period checks, including half and double period tests
3. A scalable feature in nested pandas that tests candidate periods and flags aliases and harmonics
4. Scale from the test region to a much larger sky area with LSDB
5. Train and evaluate a classifier against Gaia labels
6. All implementations will come

## Run it

1. Open notebooks/01_crossmatch.ipynb in Google Colab
2. Run the first cell, which installs the packages, then run the cells in order
3. If the runtime resets, rerun from the top, because variables are lost

## Acknowledgements

Feedback from the LINCC Frameworks team and the LSDB team, whose tools this builds on.
