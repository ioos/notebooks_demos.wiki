For IOOS python users we recommend the free
[Miniconda](http://conda.pydata.org/miniconda.html) Python distribution, a lightweight version of the [Anaconda Scientific Python Distribution](https://store.continuum.io/cshop/anaconda/).  While the full Anaconda distribution will also work, it's faster to install Miniconda, and you install only the packages you need.  If for some reason you decide later that you want the full Anaconda distribution, you can install it by typing `conda install anaconda`.

## Install

Download and install the appropriate Miniconda installer from http://conda.pydata.org/miniconda.html. With Anaconda you can create environments that use any Python version (e.g. Python 2.7 or Python 3.x). You should install the latest Python 3.5, and if find out later you need a Python 2.7 environment, you can create one.  Windows users also need to choose between 32-bit (old Windows XP) or 64-bit (modern Windows) versions.

#### Linux 
Copy-and-paste this:

```shell
url=https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
curl $url -o miniconda.sh
bash miniconda.sh -b
export PATH=$HOME/miniconda3/bin:$PATH
conda update --yes --all
```
We also recommend to add the following line to your `~/.bashrc` file to make Anaconda the Python environment found first: 
```
export PATH=$HOME/miniconda3/bin:$PATH
```

#### OS X
Copy-and-paste this:
```shell
url=https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh
curl $url -o miniconda.sh
bash miniconda.sh -b
export PATH=$HOME/miniconda3/bin:$PATH   
conda update --yes --all
```
We also recommend to add the following line to your `~/.bashrc` file to make Anaconda the Python environment found first: 
```
export PATH=$HOME/miniconda3/bin:$PATH
```


#### Windows
Run the installer.  Choose "For just myself" instead of "For all users".  If you are not using ArcGIS you should leave the boxes in the install script checked.  If you are using ESRI ArcGis (which installs a default Python) you should _uncheck_ the boxes in the install script so that Anaconda is _not_ made your default Python or added to your path.  You then need to activate conda by opening a command prompt terminal and typing:
```
%USERPROFILE%\AppData\Local\Continuum\Miniconda3\Scripts\activate
conda install console-shortcut
```
which will give you a "Anaconda Prompt" you can use in the future to type conda commands. (Look in "Start Menu=>All Programs=>Anaconda3)



## Create the IOOS Anaconda environment
Download the [environment.yml](https://raw.githubusercontent.com/ioos/conda-recipes/master/environment.yml) file.
This file is just a list of Python packages that will be installed in a new `conda` virtual environment named `IOOS`.
You can edit the file to add/remove software and/or rename the environment name.

Download the [environment.yml](https://raw.githubusercontent.com/ioos/conda-recipes/master/environment.yml) by right clicking with the mouse and choosing
`save as...`

or on Linux and OS X, use these commands to download: 
```bash
url=https://raw.githubusercontent.com/ioos/conda-recipes/master/environment.yml
curl $url -o environment.yml
```

From the directory where you saved the file above, type the following commands in the terminal or Windows command prompt:
```bash
conda env create environment.yml
```
(lots of packages get downloaded here, so this will take a while, perhaps 15 minutes...) 

Once it's done building, you can activate the environment by typing:
```bash
source activate IOOS  # OS X and Linux
```
```bash
activate IOOS  # Windows
```

### Exiting the IOOS environment
If you want to leave the IOOS environment and return to the root Anaconda environment,
you can type
```bash
source deactivate  # OSX and Linux
```
```bash  
deactivate  # Windows
```

### If Miniconda is not your default python environment...
If you choose not to add Miniconda Python Distribution to your `~.bashrc` or Windows path, you must remember to activate the IOOS environment every time, by typing in a command prompt
```
%USERPROFILE%\AppData\Local\Continuum\Miniconda3\Scripts\activate IOOS
```

The two commands can be chained together on OS X and Linux:
```bash
export PATH=$HOME/miniconda3/bin:$PATH && source activate IOOS
```

On all systems, to start the Juptyter notebook, just type:
```
jupyter notebook
```

# Why we use and recommend Anaconda

Anaconda users can just `conda install`,
which installs not only binary packages for their platform,
but the binary libraries they depend on.
So it's easier than `pip install` and, thanks to binary relocation,
more powerful than python wheels.
System-level installation of libraries and admin privileges are not required.
Check out [Travis Oliphant's blog piece](http://technicaldiscovery.blogspot.com/2013/12/why-i-promote-conda.html) for more info.

# How to get help

* Raise an issue [here](https://github.com/ioos/notebooks_demos/issues)
* Please get help on the [IOOS-tech Google Group](https://groups.google.com/forum/?hl=en#!forum/ioos_tech)

