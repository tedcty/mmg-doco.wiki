> “The Ultimate Answer to Life, The Universe and Everything is ....."

# Overview

# Requirements
For the tip and trick you will need the ultimate Answer to life, the universe and everything. If don't know the answer, maybe the ultimate question question? Well, ... No. OK then may the following will help:

1. Python 3.10 or higher (we recommend Python 3.12 if you need to use Opensim)
2. [Gias3](https://github.com/musculoskeletal/gias3)
3. [MMG Python Toolbox - ptb](https://github.com/tedcty/ptb/tree/main)
4. [tsfresh](https://tsfresh.readthedocs.io/en/latest/) in case you want to do some machine learning

# Setting up

> [!Caution]
> Conda and pip do not talk to each other so be very careful when installing packages using a mix of these tools.
> <br>
> We recommend to install all the packages through one first and only use the other if the package is not available.
> <br>
> <br>
> i.e. install all packages you can using conda first, since opensim is only available in conda. 
>
> <br>

As always we recommend you setup an new Python environment. If you don't know how to do this, don't panic. Tutorial on how to do this can be found [here](https://github.com/tedcty/mmg-doco/wiki/Don't-Panic:-A-Hitchhiker's-Guide-to-Freeing-yourself-from-Matlab-with-Python)

## Dependencies

If you need tsfresh you need to install it first:

```Bash
conda install -y conda-forge::tsfresh
```

Then very important you need to install the requirements for Mayavi

```Bash
conda install -y PySide6 vtk
```

Before continuing you need to install Mayavi

```Bash
conda install -y mayavi
```

If you need OpenSim install Opensim next

```Bash
conda install -y -c opensim-org opensim
```

Now you are ready to install Gias3

## Installing GIAS3

First install a specify pydicom verson otherwise Gias3 will not work properly

```Bash
python -m pip install pydicom==2.4.4
```

### Install the GIAS core

```Bash
python -m pip install gias3
```

### Install the GIAS options

```Bash
python -m pip install gias3.musculoskeletal
python -m pip install gias3.io
python -m pip install gias3.visualisation
python -m pip install gias3.applications
python -m pip install gias3.examples
```

# Using GIAS in the command prompt/ terminal