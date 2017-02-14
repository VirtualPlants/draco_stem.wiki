# Draco-Stem Installation Procedure

### Prerequisite

* Install **miniconda** to the directory of your choice, e.g. `~/.miniconda`

> - LINUX:

```
wget https://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh
bash Miniconda-latest-Linux-x86_64.sh
```
>  - MAC:

```
wget https://repo.continuum.io/miniconda/Miniconda-latest-MacOSX-x86_64.sh
bash Miniconda-latest-MacOSX-x86_64.sh
```

> - Windows:

```
TODO
```

> Conda tips:
* Get out of the current conda environment : `source deactivate``
* View the available environments : `conda env list`

## Developer procedure

* Install **git**

* Create a file called `tissuelab.yml` containing the list of dependencies

```
name: tissuelab
channels:
  - openalea
  - defaults
dependencies:
  - python=2.7
  - ipython-qtconsole=3.2.1
  - jinja2
  - numpy
  - scipy=0.16
  - matplotlib=1.5.1
  - pandas
  - pillow
  - vtk=5.10
  - nose
  - openalea.sconsx
  - pip:
      - pyqode.python
```  
 
* Define a new **conda** environment 
 
```
conda env create -f tissuelab.yml
``` 

* Activate the environment

```
source activate tissuelab
```

* Download the OpenAlea sources and TissueLab packages to the directory of your choice and install them

> You may have to do 
> `export PREFIX=$CONDA_ENV_PATH`

```
git clone https://github.com/openalea/openalea.git
cd openalea
python multisetup.py develop --prefix=$CONDA_ENV_PATH
cd ..
```
```
git clone https://github.com/openalea/openalea-components.git
cd openalea-components
python multisetup.py develop --prefix=$CONDA_ENV_PATH
cd ..
```
```
git clone https://github.com/VirtualPlants/cellcomplex.git
cd cellcomplex
python setup.py develop --prefix=$CONDA_ENV_PATH
cd ..
```
```
git clone https://github.com/VirtualPlants/tissue_analysis.git
cd tissue_analysis
python setup.py develop --prefix=$CONDA_ENV_PATH
cd ..
```
```
git clone https://github.com/VirtualPlants/draco_stem.git
cd draco_stem
python setup.py develop --prefix=$CONDA_ENV_PATH
cd ..
```
```
git clone https://github.com/VirtualPlants/tissuelab.git
cd tissuelab
python setup.py develop --prefix=$CONDA_ENV_PATH
cd ..
```

* Check your installation by going in the test directory of the Draco-Stem package and running nosetests:

```
cd draco_stem/test
nosetests -v
```