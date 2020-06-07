Welcome to the GSKY wiki!

## To-do list:
https://docs.google.com/document/d/16MSeje95BPa95BfpL0VUGo0aqyqslCQV46wXz-5XME4/edit

## Useful URLs
- [ACT wiki for y maps](https://phy-wiki.princeton.edu/polwiki/pmwiki.php?n=ACTpolLensingAnalysisTelecon.V1CompSepMaps)

## Pipeline data
All the outputs and inputs will be placed in `/global/cscratch1/sd/damonge/GSKY`. To make sure everyone has access to them, remember to run the following when (re)generating new files:
```
find /global/cscratch1/sd/damonge/GSKY/ -type d -exec chmod -f 777 {} \;
find /global/cscratch1/sd/damonge/GSKY/ -type f -exec chmod -f 666 {} \;
```

## Directories on NERSC:
- Root: `/global/cscratch1/sd/damonge/GSKY/`
- HSC: `/global/cscratch1/sd/damonge/GSKY/HSC_data`
- HSC raw data: `/global/cscratch1/sd/damonge/GSKY/HSC_data/HSC_WIDE_<field_name>.fits`
- HSC photo-z pdfs: `/global/cscratch1/sd/damonge/GSKY/HSC_data/pzs/<field_name>/<photoz_code_name>/*.fits`
- ACT: `/global/cscratch1/sd/damonge/GSKY/ACT_data`
- ACT kappa maps: `/global/cscratch1/sd/damonge/GSKY/ACT_data/kappa_<field>.fits` (note that there are other versions of this - SZ deprojected etc. Let's use these to begin with).
- ACT y maps: `/global/cscratch1/sd/damonge/GSKY/ACT_data/y_<field>.fits`
- ACT masks: `/global/cscratch1/sd/damonge/GSKY/ACT_data/mask_<quantity>_<field>.fits`
- Link to other kappa data (sims and stuff): `/global/cscratch1/sd/damonge/GSKY/ACT_data/kappa_root/`
- Link to other y data (sims and stuff): `/global/cscratch1/sd/damonge/GSKY/ACT_data/tilec_root/`

## Modelling papers
- Ostriker et al., 2005: https://ui.adsabs.harvard.edu/abs/2005ApJ...634..964O/abstract
- Shirasaki et al., 2019: https://ui.adsabs.harvard.edu/abs/2020MNRAS.491..235S/abstract
- Osato et al., 2018: https://ui.adsabs.harvard.edu/abs/2018MNRAS.475..532O/abstract
- Schneider et al., 2019: https://ui.adsabs.harvard.edu/abs/2019arXiv191011357S/abstract
- Shaw et al., 2010: https://ui.adsabs.harvard.edu/abs/2010ApJ...725.1452S/abstract
- Flender et al., 2017: https://ui.adsabs.harvard.edu/abs/2017ApJ...837..124F/abstract
- Battaglia et al., https://arxiv.org/abs/1705.05881

## Random facts to remember
- XMM has overlap with deep56
- GAMA15H and WIDE12H have overlap with BOSS