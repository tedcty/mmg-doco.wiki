> **“Ford! there's an infinite number of monkeys outside who want to talk to us about this script for Hamlet they've worked out.”**

# Overview

# Installing the OpenSim Python API

The easiest way to install the API is to install it via conda. If you are using Windows, you can just install the Anaconda or Miniconda then run the command below. If you are using linux, it is a little bit more involved. You can find the details here: [user-guide for linux users](https://docs.conda.io/projects/conda/en/stable/user-guide/install/linux.html).

> [!Caution]
> Conda and pip do not talk to each other so be very careful when installing packages using a mix of these tools.
> <br>
> We recommend to install all the packages through one first and only use the other if the package is not available.
> <br>
> <br>
> i.e. install all packages using conda, since opensim is only available in conda. 
>
> <br>

It is always a good practise to create a new environment just in case. Currently, opensim support up to Python 3.12.

```Bash
conda create -n osim_env python=3.12
```

Activate your new environment.

```Bash
conda activate osim_env 
```

Then install the API.

```Bash
conda install -c opensim-org opensim
```

# Basics

# Using MMG's PTB package

#

