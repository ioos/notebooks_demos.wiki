For IOOS python users we recommend the
[miniconda](http://conda.pydata.org/miniconda.html).
Miniconda is a lightweight version of the [Anaconda Scientific Python Distribution](https://store.continuum.io/cshop/anaconda/) and,
since we will override most of the default packages installed, we recommend the lighter download.
Bare in mind that the same result can be achieved with the `Anaconda` distribution.
User can also install the `Anaconda` from miniconda with the command `conda install anaconda` if needed.

## Install

Download and install the appropriated miniconda installer at http://conda.pydata.org/miniconda.html.

If using Linux you can just copy and paste the following lines:

```shell
url=https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
curl $url -o miniconda.sh
bash miniconda.sh -b
export PATH=$HOME/miniconda3/bin:$PATH
conda update --yes --all
```

OS X users can change the URL above to https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh and use the commands.

There are options for Python 2.7 and Python 3.x.
It does not really matter which one you choose as you can install another Python version in separated environments, so go straight for the latest Python 3.5. Windows users also need to choose between 32-bit (old Windows XP) or 64-bit (modern Windows) versions.

Caveat: We strongly recommend Windows users to make the `miniconda` Python distribution their default Python,
but that might not be desired if you already have another distribution, like ESRI Python.

On OS X and Linux we do not recommend to add

export PATH=$HOME/miniconda3/bin:$PATH

in the `.bashrc` file or similar to avoid making `miniconda` the default python.
We recommend to always export it to the `PATH` when needed or to write a script to help do so.

## Create the IOOS environment

Download the [environment.yml](https://raw.githubusercontent.com/ioos/conda-recipes/master/environment.yml) file.
This files is a list of software that will be installed in a `conda` virtual environment named `IOOS`.
You can edit the file to add/remove software and/or renamed the environment name.

### All platforms
Download the [environment.yml](https://raw.githubusercontent.com/ioos/conda-recipes/master/environment.yml) by right clicking with the mouse and choosing
`save as...`

### Linux and OS X command line
```bash
url=https://raw.githubusercontent.com/ioos/conda-recipes/master/environment.yml
curl $url -o environment.yml
```

Once you download the `environment.yml` you can install the software stack in the environment.
Open a terminal Window, where you saved the file above,
and type the following commands:
```bash
conda env create environment.yml
source activate IOOS  # OS X and Linux
activate IOOS  # Windows
```

### Exiting the IOOS environment
If you want to leave the IOOS environment and return to the root Anaconda environment,
you can type
```bash
source deactivate  # OSX and Linux
deactivate  # Windows
```

If the miniconda Python Distribution is not in your path you must remember to always add it to the path in order to activate the IOOS environment.
The two commands can be chained into one on OS X and Linux:
```bash
export PATH=$HOME/miniconda3/bin:$PATH && source activate IOOS
```

On Windows, if you chose to install the distribution as your default Python,
all you need to do is to activate the environment `activate IOOS`.
If you chose to **not** add the Anaconda distribution as your default Python you will need to start it using the Anaconda terminal icon.

# Why we use and recommend Anaconda

Anaconda users can just `conda install`,
which installs not only binary packages for their platform,
but the binary libraries they depend on.
So it's easier than `pip install` and, thanks to binary relocation,
more powerful than python wheels.
System-level installation of libraries and admin privileges are not required.
Check out [Travis Oliphant's blog piece](http://technicaldiscovery.blogspot.com/2013/12/why-i-promote-conda.html) for more info.

# How to get help

Please get help on the [IOOS-tech Google Group](https://groups.google.com/forum/?hl=en#!forum/ioos_tech)

