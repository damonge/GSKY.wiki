# Pipeline stages and formats

The pipeline is made up of the following stages:
## 1 ReduceCat
* **File**: `reduce_cat.py`  
* **Intent**: process HSC raw data and produce reduced catalog with cuts imposed on star-galaxy separation, magnitude, blending and clean photometry. The catalog will also contain the following additional **columns**:  
   * `shear_cat`: boolean, describing whether or not this galaxy passes the shear cuts.  
   * `tomo_bin`: integer, describing which redshift bin this galaxy corresponds to (starting from 0). -1 means this galaxy does not fall within any redshift bin.  
   * `ishape_hsm_regauss_e1/e2_calib`: calibrated ellipticities for this galaxy.  
  The header of the clean catalog will also contain the following **keywords**:  
   * `MHAT_<1-4>`: multiplicative bias for each of the redshift bins.  
   * `RESPONSE`: lensing response for the full catalog.  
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
* **Notes**: a possible config parameter for this stage is a FITS file containing a map we'll want to cross-correlate with. If present, then the pixelization (i.e. WCS header) of all maps will be defined at this stage so that this cross-correlation can be carried out later on.

## 2 SystMapper
TBD

## 3 PDFMatch
TBD

## 4 COSMOSWeight
TBD

## 5 GalMapper
TBD

## 6 ShearMapper
TBD

## 7 ACTMapper
TBD

## 8 MapDiagnoser
TBD

## 9 PowerSpecter
TBD