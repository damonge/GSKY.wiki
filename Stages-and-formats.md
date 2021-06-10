# Pipeline stages and file formats

The pipeline is made up of the following stages:
## 1 ReduceCat
* **File**: `reduce_cat.py`  
* **Intent**: process HSC raw data and produce reduced catalog with cuts imposed on star-galaxy separation, magnitude, blending and clean photometry. The catalog will also contain the following additional **columns**:  
   * `shear_cat`: boolean, describing whether or not this galaxy passes the shear cuts.  
   * `tomo_bin`: integer, describing which redshift bin this galaxy corresponds to (starting from 0). -1 means this galaxy does not fall within any redshift bin.  
   * `ishape_hsm_regauss_e1/e2_calib`: calibrated ellipticities for this galaxy.  
  The header of the clean catalog will also contain the following **keywords**:  
   * `MHAT_<1-4>`: multiplicative bias for each of the redshift bins.  
   * `RESPONSE_<1-4>`: lensing response for each of the redshift bins.  
  The stage will also generate **maps** of quantities mapped by the catalog objects: dust map, masks, depth map, star map, PSF ellipticity residual maps.  
* **Inputs**:  
   * `raw_data` (fits file containing the raw HSC data)  
* **Outputs**:
   * `clean_catalog`: clean catalog described above.  
   * `dust_map`: dust in each band (5 maps in total).  
   * `star_map`: number of objects classified as stars in each pixel.  
   * `bo_mask`: high-res bright-object mask.  
   * `masked_fraction`: effective area fraction in each pixel.  
   * `depth_map`: 10-sigma depth in each band.
   * `ePSF_map`: PSF ellipticity map.  
   * `ePSFres_map`: PSF residual ellipticity map.
   * `TPSF_map`: PSF size map.  
   * `TPSFres_map`: PSF residual size map.
* **Notes**: a possible config parameter for this stage is a FITS file containing a map we'll want to cross-correlate with. If present, then the pixelization (i.e. WCS header) of all maps will be defined at this stage so that this cross-correlation can be carried out later on.

## 2 SystMapper
TBD

## 3 PDFMatch
TBD

## 4 COSMOSWeight
TBD

## 5 GalMapper
* **File**: `gal_mapper.py`
* **Intent**: this stage uses the clean catalog, masked fraction map and photo-z information to create galaxy number counts maps and their associated N(z) (i.e. the data necessary to compute power spectra involving galaxy clustering and store them into SACC).
* **Inputs**:
   * `clean_catalog` (produced by `ReduceCat`)
   * `masked_fraction` (produced by `ReduceCat`)
   * `cosmos_weights` (produced by `COSMOSWeight`)
   * `pdf_matched` (produced by `PDFMatch`)
* **Outputs**
   * `ngal_maps`: a FITS file containing `2 * nbins` HDUs, where `nbins` is the number of tomographic bins used. The even HDUs (0, 2, etc.) contain the galaxy count maps for each bin. The odd HDUs (1, 3, etc.) contain the N(z)s of the preceding map. N(z)s are stored as a table, and are estimated from the reweighted COSMOS data and from PDF stacking.

## 6 ShearMapper
* **File**: `shear_mapper.py`
* **Intent**: this stage uses the clean catalog, masked fraction map and photo-z information to create galaxy shape maps and their associated N(z) (i.e. the data necessary to compute power spectra involving galaxy clustering and store them into SACC).
* **Inputs**:
   * `clean_catalog` (produced by `ReduceCat`)
   * `masked_fraction` (produced by `ReduceCat`)
   * `cosmos_weights` (produced by `COSMOSWeight`)
   * `pdf_matched` (produced by `PDFMatch`)
* **Outputs**
   * `gamma_maps`: a FITS file containing `6 * nbins + 1` HDUs, where `nbins` is the number of tomographic bins used. The first `nbins` groups of 6 HDUs contain, in order: the estimated value of `gamma1` and `gamma2` in the corresponding bin, the mask to be used (proportional to the sum of weights in each pixel), a binary mask (describing whether a measurement of gamma exists in that pixel at all), a counts map (how many galaxies went into each pixel), and a table HDU containing the N(z)s of this bin (estimated from the reweighted COSMOS data and from PDF stacking). The final HDU contains a table listing the values of the multiplicative bias `mhats`, rms ellipticity `e2rms`, weighted mean squared ellipticity `w2e2` and responsivity `resp` for each tomographic bin.
   * `w2e2_maps`: a FITS file containing `2 * nbins` HDUs, where `nbins` is the number of tomographic bins used. The first `nbins` groups contain the estimated value of `w2e2_1`, and the second `nbins` groups contain `w2e2_2`.

## 7 ACTMapper
* **Inputs**:
   * `masked_fraction` (produced by `ReduceCat`)
   * `act_inputs`: this is actually supplied as a config option. It should be a list of items. Each item corresponds to a quantity we want to correlate, and should be a list of three strings: 1- the name of the quantity being mapped (`y` for tSZ, `kappa` for CMB lensing), 2- A path to a FITS file containing the map. 3- A path to a FITS file containing its corresponding mask.
* **Outputs**
   * `act_maps`: a FITS file containing `2 * nmaps` HDUs, where `nmaps` is the number of items in `act_inputs`. Each HDU will contain a map cut out to the footprint of `masked_fraction`. Each pair of HDUs will contain first the corresponding map and then its mask. The name of the quantity being mapped can be accessed as the header key `DESCR` in the first map of the pair.

## 8 MapDiagnoser
TBD

## 9 PowerSpecter
* **File**: `power_specter.py`  
* **Intent**: compute all auto- and cross power spectra of the provided maps as well as corresponding noise power spectra and NaMaster window functions 
* **Inputs**:
   * `masked_fraction` (produced by `ReduceCat`)
   * `ngal_maps` (produced by `GalMapper`)
   * `shear_maps` (produced by `ShearMapper`)
   * `act_maps` (produced by `ACTMapper`)
   * `y_beam` (path to beam of ACT y-map)
   * `dust_map` (produced by `ReduceCat`)
   * `star_map` (produced by `ReduceCat`)
   * `depth_map` (produced by `ReduceCat`)
   * `ccdtemp_maps` (produced by `SystMapper`)
   * `airmass_maps` (produced by `SystMapper`)
   * `exptime_maps` (produced by `SystMapper`)
   * `skylevel_maps` (produced by `SystMapper`)
   * `sigma_sky_maps` (produced by `SystMapper`)
   * `seeing_maps` (produced by `SystMapper`)
   * `ellipt_maps` (produced by `SystMapper`)
   * `nvisit_maps` (produced by `SystMapper`)
   * `cosmos_weights` (produced by `COSMOSWeight`)
   * `syst_masking_file` (path to file specifying cuts on systematics parameters)
* **Outputs**
   * `dummy` (path to root directory)
   * `noi_bias` (sacc file containing noise power spectra for all sacc tracers, effective ell bins and NaMaster window functions)
   * `noi_bias_cpld_mskcorr` (sacc file containing coupled noise power spectra for all sacc tracers needed for covariance matrix estimation, effective ell bins and NaMaster window functions)
   * `dpj_bias` (sacc file containing deprojection biases for all sacc tracers, effective ell bins and NaMaster window functions)
   * `power_spectra_wodpj` (sacc file containing non-deprojected power spectra for all sacc tracers, effective ell bins and NaMaster window functions)
   * `power_spectra_wdpj` (sacc file containing deprojected power spectra for all sacc tracers, effective ell bins and NaMaster window functions)

## 10 CwspCalc
* **File**: `cwsp_calculator.py`  
* **Intent**: compute the the NaMaster workspaces for the Gaussian covariance matrix of all auto- and cross power spectra of the provided maps in parallel  
* **Inputs**:
   * `masked_fraction` (produced by `ReduceCat`)
   * `ngal_maps` (produced by `GalMapper`)
   * `shear_maps` (produced by `ShearMapper`)
   * `act_maps` (produced by `ACTMapper`)
   * `y_beam` (path to beam of ACT y-map)
   * `dust_map` (produced by `ReduceCat`)
   * `star_map` (produced by `ReduceCat`)
   * `depth_map` (produced by `ReduceCat`)
   * `ccdtemp_maps` (produced by `SystMapper`)
   * `airmass_maps` (produced by `SystMapper`)
   * `exptime_maps` (produced by `SystMapper`)
   * `skylevel_maps` (produced by `SystMapper`)
   * `sigma_sky_maps` (produced by `SystMapper`)
   * `seeing_maps` (produced by `SystMapper`)
   * `ellipt_maps` (produced by `SystMapper`)
   * `nvisit_maps` (produced by `SystMapper`)
   * `cosmos_weights` (produced by `COSMOSWeight`)
   * `syst_masking_file` (path to file specifying cuts on systematics parameters)
* **Outputs**
   * `dummy` (path to root directory)
   * `cov_mcm_` NaMaster covariance workspace for specific tracer combination

## 11 GuessSpecter
* **File**: `guess_specter.py`  
* **Intent**: compute input theoretical power spectra used for covariance matrix estimation 
* **Inputs**:
   * `masked_fraction` (produced by `ReduceCat`)
   * `ngal_maps` (produced by `GalMapper`)
   * `shear_maps` (produced by `ShearMapper`)
   * `act_maps` (produced by `ACTMapper`)
   * `saccfile_signal` (produced by `PowerSpecter`)
   * `saccfile_noise` (produced by `PowerSpecter`, needed to get tracers for theory prediction)
* **Outputs**
   * `dummy` (path to root directory)
   * `guess_spectra_cpld\dcpld` (sacc file containing noisy coupled/decoupled guess power spectra)
   * `noise-free_guess_spectra_cpld\dcpld` (sacc file containing noise-free coupled/decoupled guess power spectra)

## 12 CovGauss
* **File**: `cov_gauss.py`  
* **Intent**: compute the Gaussian covariance matrix of all auto- and cross power spectra of the provided maps  
* **Inputs**:
   * `masked_fraction` (produced by `ReduceCat`)
   * `ngal_maps` (produced by `GalMapper`)
   * `shear_maps` (produced by `ShearMapper`)
   * `act_maps` (produced by `ACTMapper`)
   * `y_beam` (path to beam of ACT y-map)
   * `dust_map` (produced by `ReduceCat`)
   * `star_map` (produced by `ReduceCat`)
   * `depth_map` (produced by `ReduceCat`)
   * `ccdtemp_maps` (produced by `SystMapper`)
   * `airmass_maps` (produced by `SystMapper`)
   * `exptime_maps` (produced by `SystMapper`)
   * `skylevel_maps` (produced by `SystMapper`)
   * `sigma_sky_maps` (produced by `SystMapper`)
   * `seeing_maps` (produced by `SystMapper`)
   * `ellipt_maps` (produced by `SystMapper`)
   * `nvisit_maps` (produced by `SystMapper`)
   * `cosmos_weights` (produced by `COSMOSWeight`)
   * `syst_masking_file` (path to file specifying cuts on systematics parameters)
* **Outputs**
   * `dummy` (path to root directory)
   * If power spectrum files don't exist:
      * `cov_wodpj` (sacc file containing non-deprojected covariance matrix)
      * `cov_wdpj` (sacc file containing deprojected covariance matrix)
   * else:
      * adds `cov_wodpj` to `power_spectra_wodpj`
      * adds `cov_wdpj` to `power_spectra_wdpj`

## 12 EmceeRunner
* **File**: `emcee_runner.py`  
* **Intent**: fit for cosmological and astrophysics parameters in an MCMC
* **Inputs**:
   * `path2config` (path to configuration file)
* **Outputs**
   * MCM chains
