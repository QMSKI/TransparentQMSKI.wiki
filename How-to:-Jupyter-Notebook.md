** PAGE UNDER CONSTRUCTION **

Basic  
- [What is Jupyter notebook?](#what_is_jupyter)
- [Install and launch JupyterLab](#install_jupyter)  
- [How does JupyterLab look like?](#jupyterlab_look)  
- [Writing code and running cells](#running_cells)
- [Creating the narrative](#narrative)
- [Tips and tricks](#tips_tricks)

Advanced 
- [Making your workflow reproducible: Automatic data download, data tidying, and dependences](#reproducibility) 
- [Increasing interactivity with widgets](#widgets) 
- [Mixing python and R](#mixing_python_r)  
- [Extensions](#extensions)  
- [Slides for presentations](#presentations)
- [Upgrading to the latest version](#upgrade)

<a name="what_is_jupyter"></a>
## What is Jupyter notebook?  
[Jupyter notebook](https://jupyter.org/) is a web application used to create documents containing narrative, live code, and visualizations. It is one of the most used tools to create reproducible workflows.

<a name="install_jupyter"></a>
## Install and launch JupyterLab
The easiest way work with Jupyter notebooks is through [Anaconda](https://www.anaconda.com/), a distribution of python and R:  
- [Download](https://www.anaconda.com/distribution/) the latest version of Anaconda (unless you have different requirements for your project)  
- Install Anaconda following the specifics for your operating system 
- Launch Anaconda:   
  <img src="https://github.com/QMSKI/TransparentQMSKI/blob/master/figures/anaconda.png" alt="anaconda" width="450"/>  
  Anaconda includes various software and application. For the python environment, in the first row you can see (from right to left):  
  - Spyder: A python integrated development environment (IDE), very similar to Matlab  
  - IPython: First generation of computational notebooks  
  - Jupyter notebook: Second generation of computational notebooks  
  - JupyterLab: Third generation of computational notebooks
- Launch JupyterLab

<a name="jupyterlab_look"></a>
## How does JupyterLab look like?
When you launch JupyterLab, you see something similar to this in your browser:  
<img src="https://github.com/QMSKI/TransparentQMSKI/blob/master/figures/jupyter_lab1.png" alt="jupyter_lab1" width="450"/>  

Explore: 
- Top bar with file commands (green)  
- Lateral panel showing your directory. Navigate to your working directory in the blue square     

Open your notebook by clicking on "Python 3" under "Notebook" (red)

Right click on the notebook name to change its name (red). Explore the other possible actions:  
<img src="https://github.com/QMSKI/TransparentQMSKI/blob/master/figures/jupyter_lab2.png" alt="jupyter_lab2" width="450"/> 
 

<a name="running_cells"></a>
## Writing code and running cells

<a name="narrative"></a>
## Creating the narrative
[description]  
Examples of how to create great narratives are in [A gallery of interesting Jupyter notebooks](https://github.com/jupyter/jupyter/wiki/A-gallery-of-interesting-Jupyter-Notebooks)


<a name="tips_tricks"></a>
## Tips and tricks  
- Showing line number in cells: In the top bar, click `View` -> `Show Line Numbers`  
- Comment or uncomment lines: select lines + `control` + `/`  
- Indent lines: 
  - In: select lines + `tab` 
  - Out: select lines + `shift` + `tab`  
- Merge or split cells: 
  - Merge: Select the cells you want to merge, then then in the top bar click `Edit` -> `Merge selected cell`
  - Split: Click where you want to split your cell, then in the top bar click `Edit` -> `Split cell`

<a name="reproducibility"></a>
## Making your workflow reproducible: Automatic data download, data tidying, and dependences
When you release your Jupyter notebook, you want it to be fully reproducible: Another researcher has to be able to run the cells without downloading nor modifying data, and s/he has to be able to reproduce the computational environment you used. Some more inputs on how to make your notebook reproducible are here [[1]](#1)

#### Automatic data download  
Once you are ready to release your project, [upload your data to Zenodo](https://github.com/QMSKI/TransparentQMSKI/wiki/How-To:-Upload-to-Zenodo). 
In your notebook, add and adapt these lines:  

```
import wget

zenodo_URL      = "https://zenodo.org/record/2583184/files/" # 2583184 is the last part of the Zenodo DOI
file_name       = "inHouse_segmented.zip" 
local_directory = "./"

wget.download(zenodo_URL + file_name, local_directory) 

``` 

Another researcher will be able to automatically download your data in his/her working directory.


#### Data tidying  
Consider your notebook as a workflow that reads raw data as input and outputs derived data. In many cases, input raw data need some processing, e.g. column deletion, conversion of measurement units, etc. Data tidying has to be reproducible and thus should be performed in the notebook.
When your input data is in a tabular form (e.g. .xlsx, .csv), you can use the python library [pandas](https://pandas.pydata.org/pandas-docs/stable/index.html#) to import and tidy the data. For example:  
```
import pandas  as pd

# read the tabular file
dataframe = pd.read_csv(file_name.csv) 

# get only the column "subject_ID" 
data = dataframe.loc[:, ["subject_ID"]]

```  
If you tabular data is in a Google Sheet file, [here](https://twitter.com/choldgraf/status/1141436794359046144) is how to import it in the notebook

#### Dependences
To make code reproducible, it is important to specify dependences. Versions of packages can change over time and functions can work differently after major updates.  

Dependences are commonly declared at the end of a notebook. The magic extension [`watermark`](https://github.com/rasbt/watermark) prints out versions of python, ipython, and packages, and hardware information: 

<img src="https://github.com/QMSKI/TransparentQMSKI/blob/master/figures/jupyter_dependences.png" alt="jupyter_dependences" width="350"/> 

Note that packages are listed separated by comma and without space in between

<a name="widgets"></a>
## Increasing interactivity with widgets
Widgets are elements commonly found in graphical user interfaces (GUIs), such as radio buttons, dropdown menus, sliders, etc. A great introduction with code examples is [here](https://towardsdatascience.com/bring-your-jupyter-notebook-to-life-with-interactive-widgets-bc12e03f0916). 

To install widgets, go to terminal and type:
```
pip install ipywidgets
jupyter nbextension enable --py widgetsnbextension
jupyter labextension install @jupyter-widgets/jupyterlab-manager  
```
Restart JupyterLab if it the visualization does not occur


For medical imaging, an interesting widget is [itkwidget](https://github.com/InsightSoftwareConsortium/itk-jupyter-widgets). It allows 3D visualization with various colormaps. To install itkwidget, go to terminal and type:

```
pip install itkwidgets
jupyter labextension install @jupyter-widgets/jupyterlab-manager itk-jupyter-widgets
```  
Restart JupyterLab if it the visualization does not occur


<a name="mixing_python_r"></a>
## Mixing python and R

<a name="extensions"></a>
## Extensions

Interesting links:  
- [Collection](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/) of Jupyter extensions
- [Summary](https://blog.jupyter.org/99-ways-to-extend-the-jupyter-ecosystem-11e5dab7c54) of Jupyter extensions

<a name="presentations"></a>
## Slides for presentations


<a name="upgrade"></a>
## Upgrading to the latest version
In terminal, type: 
```
conda install -c conda-forge jupyterlab
```
If using ipywidgets:  
- In terminal type: 
  ```
  jupyter labextension install @jupyter-widgets/jupyterlab-manager
  ```
- Upgrade for version compatibility with the appropriate [command](https://github.com/jupyter-widgets/ipywidgets/tree/master/packages/jupyterlab-manager#version-compatibility)

### References  
<a name="1"></a>
Rules et al. [Ten Simple Rules for Reproducible Research in Jupyter Notebooks](https://arxiv.org/pdf/1810.08055). 2018
