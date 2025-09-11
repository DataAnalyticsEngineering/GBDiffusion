# Supplemental data for diffusion in polycrystalline materials
## Preliminaries
This repository provides an interactive and easy-to-use interface for the supplemental data of the article "A collapsed interface approach to resolve grain boundaries in finite element simulations of polycrystalline diffusion" ([link to article](https://doi.org/10.1016/j.commatsci.2025.114172)).

## Data
All data is provided on the Data Repository of the University of Stuttgart (DaRUS) under [this link](https://darus.uni-stuttgart.de/). This includes one `h5`-file for the mesh and one for the full-field data. Details regarding the data structure are provided there.

## Automated data inspection and visualization
We highly recommend accessing the data via the provided **Data Viewer** which allows you to easily find and visualize data within the provided data set. 

Make sure that `marimo` and `uv` are installed on your system, e.g. via
```shell
pip install marimo uv
```

Then simply start the Data Viewer from within this repository via the command line:
```shell
marimo run --sandbox data_viewer.py
```
This will automatically take care of all required additional dependencies in an isolated virtual environment and open the viewer in an app-like format in a browser window. All instructions on how to use the notebook are given within the notebook.

The full-field solutions can be visualized either directly from within the notebook or by opening the `xdmf`-file (generated within the notebook) in ParaView. This `xdmf`-file links the requested data with the mesh information.

## Acknowledgments
This work was funded by the Deutsche Forschungsgemeinschaft (DFG, German Research Foundation) - EXC 2075 - 390740016 under Germany’s Excellence Strategy. The authors acknowledge the support by the Stuttgart Center for Simulation Science (SimTech).