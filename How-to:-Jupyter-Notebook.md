** PAGE UNDER CONSTRUCTION **

Basic  
- [What is Jupyter notebook?](#what_is_jupyter)
- [Install and launch Jupyter notebook](#install_jupyter)
- [Writing code and running cells](#running_cells)
- [Tips and tricks](#tips_tricks)

Advanced 
- [Making your workflow reproducible: Automatic data download, data tidying, and dependences](#reproducibility) 
- [Mixing python and R](#mixing_python_r)  
- [Extensions](#extensions)  
- [Slides for presentations](#presentations)

<a name="what_is_jupyter"></a>
## What is Jupyter notebook?  
[Jupyter notebook](https://jupyter.org/) is a web application used to create documents containing narrative, live code, and visualizations. It is one of the most used tools to create reproducible workflows.

<a name="install_jupyter"></a>
## Install and launch Jupyter notebook   
The easiest way to install Jupyter notebook is through [Anaconda](https://www.anaconda.com/), a distribution of Python and R:  
- [Download Anaconda](https://www.anaconda.com/distribution/) for Python 3.7 (unless you have different requirements for your project)  
- Install following the specifics for your operating system 
- Launch Anaconda:  

<a name="running_cells"></a>
## Writing code and running cells

<a name="tips_tricks"></a>
## Tips and tricks

<a name="reproducibility"></a>
## Making your workflow reproducible: Automatic data download, data tidying, and dependences
When you release your Jupyter notebook, you want it to be fully reproducible: Another researcher has to be able to run the cells without downloading nor modifying data, and s/he has to be able to reproduce the computational environment you used.

#### Automatic data download  
Once you are ready to release your project, [upload your data to Zenodo](https://github.com/QMSKI/TransparentQMSKI/wiki/How-To:-Upload-to-Zenodo). 
In your notebook, add and adapt these lines:  

```
import wget

zenodo_URL      = "https://zenodo.org/record/2583184/files/" # 2583184 with the last part of the Zenodo DOI
file_name       = "inHouse_segmented.zip" 
local_directory = "./"

wget.download(zenodo_URL + file_name, local_directory) 

``` 

Your data will be automatically download in your notebook directory.


#### Data tidying

#### Dependences
To make code reproducible, it is important to specify dependences. Versions of packages can change over time and functions can work differently after major updates.  

Dependences are commonly declared at the end of a notebook. The magic extension [`watermark`](https://github.com/rasbt/watermark) prints out versions of python, ipython, and packages, and hardware information: 

<img src="https://github.com/QMSKI/TransparentQMSKI/blob/master/figures/jupyter_dependences.png" alt="jupyter_dependences" width="350"/> 

Note that packages are listed separated by comma and without space in between


<a name="mixing_python_r"></a>
## Mixing python and R

<a name="extensions"></a>
## Extensions

<a name="presentations"></a>
## Slides for presentations