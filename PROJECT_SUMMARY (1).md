# ZTF Gaia periodic variables: project summary

Status: work in progress. Updated 18 December 2026.

Team: Ian Amukowa Mboya (lead). Catherine Wanjiru Githinji (MSc Data Science) took part in the proposal and has stepped back because of her schedule. Dr Willice Obonyo, Technical University of Kenya, was the PI on the incubator proposal.

## Aim

Find periodic variable stars in ZTF and compare them with Gaia. Gaia gives reliable variability classes for a bright part of the sky. We want to see how many periodic ZTF variables have no Gaia variability information, and whether features from ZTF light curves can extend Gaia's classification to ZTF sources that Gaia did not classify.

## What kind of project this is

After talking with the LINCC Frameworks team on 2 December 2026, we treat this as a research project in astrophysics and data science, not a software engineering project. The tools we need already exist (LSDB, nested pandas, the light curve feature package, fast Lomb Scargle codes). The choices that matter are scientific: which variable classes we target, which periodicity algorithm fits them, which features, and how to validate.

## Data

1. ZTF light curves. The first test used ZTF DR14, which is being retired from data.lsdb.io. We are moving to a current release (DR22 on data.lsdb.io, DR24 on IRSA).
2. Gaia DR3 from the STScI HATS copy, including phot_variable_flag and has_epoch_photometry. Gaia DR4 was released on 2 December 2026, and we will add it when it is available in HATS or as a download. The DR4 variability catalogue is small enough to download.
3. For nearby sources with large proper motion, we will propagate Gaia positions to the ZTF epoch before crossmatching, following the LSDB epoch propagation example. That example keeps only Gaia stars with a radial velocity, and we will ask the LINCC team whether that condition can be dropped. Our 1 arcsecond match had a median separation of 0.09 arcsec, so we expect most distant variables to be unaffected.

## Tools

1. LSDB for catalogue access, cone searches and crossmatching.
2. nested pandas for light curves stored as nested columns.
3. The light curve package (Rust) for fast feature extraction, including its Lomb Scargle periodogram and phase folded features.
4. nifty ls, a fast Lomb Scargle code that plugs into astropy (method fastnifty) and has a multiple harmonic version (nterms), to replace a Python loop over astropy. Its heterobatch function runs many light curves with different observation times in parallel. We have not yet measured its speed on our data.
5. Compute: Google Colab for small tests. We plan to move heavy runs to NASA Fornax, which has free accounts with 1,000 credits a year. A Large server (16 CPUs, 64 GB) costs about 0.77 credits an hour. The LINCC team says Fornax runs in the same Amazon region as the ZTF and Gaia data. We have not confirmed that.

## Method

1. Crossmatch ZTF with Gaia at 1 arcsecond.
2. Build nested light curves and keep good detections (quality flag 0).
3. Search for periods in each band, and also jointly across bands.
4. Remove sampling aliases. A period close to one day is an alias of the Earth's rotation, as the LINCC team confirmed on seeing our first result. We drop periods within 0.08 of a whole number of cycles per day, and drop periods longer than 30 days.
5. Choose the periodicity algorithm by target. Lomb Scargle suits smooth, single period variables. A box search suits detached eclipsing binaries. For eclipsing and contact binaries the periodogram peak is often half the true period, so we also fold at twice the period. A fast Lomb Scargle with several harmonics (nterms 2 to 4) is another way to handle non sinusoidal shapes.
6. Build a feature table (period, signal to noise, phase folded smoothness, amplitude, colour) and train a classifier on Gaia DR3 labels, then apply it to unlabelled ZTF sources.

## Results so far (ZTF DR14 test, one small region around RA 280.0, Dec minus 5.0)

1. Crossmatch of ZTF and Gaia DR3 in a 0.5 degree cone: 213,565 matches, median separation 0.09 arcsec. We reproduced the same count from supported catalogues on 1 December.
2. Nested light curves for 7,422 ZTF objects in a 5 arcminute cone.
3. 5,603 objects had at least 100 r band detections. 5,497 were searched, and 151 passed the alias and noise cuts.
4. Four clean periodic candidates, with periods from 0.2 to 0.8 days. Folding at twice the period suggests at least three are eclipsing or contact binaries. These are candidates judged by eye, not confirmed classes.
5. Gaia DR3 flags 1,956 of the 213,565 matched sources (0.9 percent) as variable. Two of our four candidates are flagged VARIABLE and have Gaia epoch photometry. The other two have no Gaia variability information. That does not mean they are new, because Gaia is incomplete for faint and low amplitude variables.

Notebooks are in the notebooks folder.

## Guidance from the LINCC Frameworks team (2 December 2026)

1. The team will answer specific questions and look at code snippets, but there is no immediate engineering work they will take on.
2. They do not follow the repository to monitor progress. We bring targeted questions instead.
3. They recommended the light curve package, fast Lomb Scargle codes, the LSDB time series tutorial, the epoch propagation tutorial, and NASA Fornax for compute.
4. They recommended a current ZTF release instead of DR14.
5. Scientific choices remain ours.

## Known limitations

1. The first test used one band (r) and one small region.
2. The ZTF DR14 source catalogue no longer opens, so the pipeline must be ported to a current release.
3. A single peak periodogram is weak for non sinusoidal shapes such as eclipses.
4. SIMBAD and VizieR were unreachable in early December because CDS was offline after a security incident, so we have not yet checked our candidates against SIMBAD or the AAVSO variable star index.
5. Some objects appeared twice in the joined data, so we drop duplicates by object ID.
6. The project is now run by one person, so we keep the classifier stage simple and put the effort into the period search and validation.

## Next steps

1. Request a free NASA Fornax account and move heavy runs there. Keep Colab for small tests.
2. Port the pipeline to a current ZTF release and re run the four candidates as a check.
3. Test nifty ls on our light curves against astropy for periods and run time, then try nterms 2 on the binary candidates.
4. Try a joint g and r periodogram and see whether it reduces aliases.
5. Get the Gaia DR4 variability catalogue and compare with DR3.
6. Check candidates against SIMBAD and the AAVSO variable star index once CDS is back.
7. Build the feature table and train and evaluate a simple classifier against Gaia labels.
8. Scale from the test region to a larger area.
9. Send the LINCC team short updates and specific questions.
