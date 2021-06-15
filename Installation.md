## Installing GSKY on della:

Create and activate virtual environment:

`module load anaconda3`

`conda create --name name_of_venv`

`source activate name_of_venv`

Install dependencies:

(`conda install -c conda-forge setuptools_scm`)

`conda install -c anaconda astropy`

`conda install -c conda-forge namaster`

`conda install matplotlib`

`conda install -c conda-forge shapely`

`conda install -c conda-forge pyccl`

`conda install -c conda-forge emcee`

`conda install -c anaconda pandas`

`conda install -c conda-forge scikit-learn`

Get and install ceci:

`git clone https://github.com/LSSTDESC/ceci`

`cd ceci`

`python setup.py install (--user)`^a

a user install is probably not needed on della, but on cori it is for some reason.

Get and install sacc:

`git clone https://github.com/LSSTDESC/sacc`

`cd sacc`

`python setup.py install (--user)`

Get GSKY:

`git clone https://github.com/damonge/GSKY`


## Installing GSKY on cori:

**Note:** We will need to figure out `mpi4py` installation to get `emcee` working.

Create and activate virtual environment:

`module load python`

`conda create --name name_of_venv`

`source activate name_of_venv`

Install dependencies:

`conda install -c anaconda astropy`

`conda install pandas`

`conda install -c conda-forge namaster`

`conda install matplotlib`

`conda install -c conda-forge shapely`

`conda install -c conda-forge pyccl`

`conda install -c conda-forge scikit-learn`

Get and install ceci:

`git clone https://github.com/LSSTDESC/ceci`

`cd ceci`

`python setup.py install (--user)`^a

a user install is probably not needed on della, but on cori it is for some reason.

Get and install sacc:

`git clone https://github.com/LSSTDESC/sacc`

`cd sacc`

`python setup.py install (--user)`

Get GSKY:

`git clone https://github.com/damonge/GSKY`

Install ipython kernel to run notebook with it:

`conda install ipykernel`

`python -m ipykernel install --user --name name_of_venv`