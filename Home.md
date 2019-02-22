[![Build Status](https://travis-ci.org/NOAA-GFDL/MOM6.svg?branch=dev/master)](https://travis-ci.org/NOAA-GFDL/MOM6)
[![Read The Docs Status](https://readthedocs.org/projects/mom6/badge/?badge=latest)](http://mom6.readthedocs.io/)
[![codecov](https://codecov.io/gh/NOAA-GFDL/MOM6/branch/dev%2Fmaster/graph/badge.svg)](https://codecov.io/gh/NOAA-GFDL/MOM6)

# Welcome to the CESM/MOM6 wiki!

This is the MOM6 source code.

# Where to find instructions 

Check the [CESM/MOM6 Quick Start](https://github.com/ESCOMP/MOM_interface/wiki/Quick-Start) for instructions on how to run C- and G-compsets.

[Source code documentation](http://mom6.readthedocs.io/) is hosted on read the docs.

Useful presentations:

* [MOM6 Tutorial ](https://adcroft.github.io/2017/03/02/MOM6-tutorial.html)
* [MOM6 Overview](https://adcroft.github.io/2017/02/28/MOM6-overview.html)
* [Overview, discretization, and time-stepping](https://docs.google.com/presentation/d/193cl3x7roaF4nuww8d3d694RIYoowEp26j7lLJql4hs/edit?usp=sharing)

* [MOM6 ALE Algorithm](https://adcroft.github.io/2017/03/01/MOM6-ALE-algorithm.html)
* [Subgrid-scale horizontal physics](https://docs.google.com/presentation/d/1V5Lb1nIK0S1DMarZjrWvNeBx0GrBOJPeQ-nVCq_J0W8/edit?usp=sharing)
* [Boundary layers and parameterizing vertical turbulence](https://docs.google.com/presentation/d/18zIveDRGOitefc5tiJJBvlN4u4Y_vLkTX_mtMZDykZ0/edit?usp=sharing)




# What files are what

The top-level directory structure is organized as follow:

| File/directory    | Purpose |
| --------------    | ------- |
| ```LICENSE.md```  | A copy of the Gnu lesser general public license, version 3. |
| ```README.md```   | This file with basic pointers to more information. |
| ```src/```        | Contains the source code for MOM6 that is always compiled. |
| ```config_src/``` | Contains optional source code depending on mode and configuration such as dynamic-memory versus static, ocean-only versus coupled. This is where the **mct_driver** is located. |
| ```pkg/```        | Contains third party (non-MOM6 or FMS) code that is compiled into MOM6. |
| ```docs/```       | Workspace for generated documentation. |

# Understanding how CESM/MOM6 works

Below are some pseudocode examples intended to demonstrate how CESM/MOM6 works:

| Name           | Purpose |
| --------------    | ------- |
| [MCT Driver](https://github.com/NCAR/MOM6/wiki/MCT-Driver)   | This is how CESM/MOM6 is initialized, run and finalized.|


