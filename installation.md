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

* Activate **conda**

```
CONDA_ROOT=`conda info --root`
source ${CONDA_ROOT}/bin/activate root
```