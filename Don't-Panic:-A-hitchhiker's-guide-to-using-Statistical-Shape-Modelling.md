> “The Ultimate Answer to Life, The Universe and Everything is ....."

# Overview
GIAS is friend not food, wait wrong movie. The following is a guide to setting up GIAS and example on how to use it for statistical shape modelling. This could be useful if you find yourself making spaghetti instead of a SSM.

> [!NOTE]
> <br>
> **Bugs:**
> <br>
> gias-trainpcashapemodel - visualisation might still hangs but works without visualisation
> <br>
> gias-pcreg - visualisation might not work but works without visualisation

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

As always we recommend you setup an new Python environment. If you don't know how to do this, don't panic. Tutorial on how to do this can be found [here](https://github.com/tedcty/mmg-doco/wiki/Don't-Panic:-A-Hitchhiker's-Guide-to-Freeing-yourself-from-Matlab-with-Python).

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

If you need OpenSim, you will need to install Opensim next. 

```Bash
conda install -y -c opensim-org opensim
```

Now you are ready to install Gias3

## Installing GIAS3

> []
First install a specify pydicom verson otherwise Gias3 will not work properly

```Bash
python -m pip install pydicom==2.4.4
```

### Install the GIAS core

```Bash
python -m pip install gias3
```

### Install the GIAS options

> [!IMPORTANT] 
> Musculoskeletal package requires OpenSim Python API to be installed. If you are using this package please install OpenSim first before installing this package.

```Bash
python -m pip install gias3.musculoskeletal
```

Input/ Output package to help read in mesh and image files

```Bash
python -m pip install gias3.io
```

> [!IMPORTANT]
> Visualisation package requires Mayavi and Matplotlib. Please install Mayavi first before installing this package.

```Bash
python -m pip install gias3.visualisation
```

applications package provide tool i.e. command line tools for different parts of the shape modelling pipeline
> [!IMPORTANT]
> Installing this package will trigger installation of gias3.visualisation which mean will need Mayavi to be installed first.

```Bash
python -m pip install gias3.applications
```

This following package provide examples on how to use the GIAS packages
> [!IMPORTANT]
> Installing this package will trigger installation of gias3.visualisation which mean will need Mayavi to be installed first.

```Bash
python -m pip install gias3.examples
```

## Installing PTB
You will need to download the lastest version [here](https://github.com/tedcty/ptb/tree/main/python_lib/ptb_src/dist) and install the wheel (*.whl).

For example:

```Bash
python -m pip install ptb_beta-0.3.7-py3-none-any.whl
```

Or you can copy this code and save it as install.py and run it:

```Python
import os
import importlib.util
import sys

if __name__ == '__main__':
    os.system("conda install -y conda-forge::tsfresh")
    wget_spec = importlib.util.find_spec("wget")
    found = wget_spec is not None
    if not os.path.exists('./resources/wheels/ptb/'):
        os.makedirs('./resources/wheels/ptb/')
    file_path = './resources/wheels/ptb/latest.txt'
    if not found:
        os.system('python -m pip install wget')
    wget = importlib.import_module('wget')
    spam_spec = importlib.util.find_spec("wget")
    found = spam_spec is not None
    if found:
        print("\nwget Installed and Available continue installation")
    else:
        print("\nDone .... Please Rerun Script to continue!")
        sys.exit(0)
    url = 'https://raw.githubusercontent.com/tedcty/ptb/refs/heads/main/python_lib/ptb_src/dist/latest.txt'
    if os.path.exists(file_path):
        os.remove(file_path)
    wget.download(url, file_path)

    os.listdir('./resources/wheels/ptb/')
    if os.path.exists(file_path):
        with open(file_path) as f:
            version = f.read()
        print(version)

    latest_ptb = 'https://github.com/tedcty/ptb/raw/refs/heads/main/python_lib/ptb_src/dist/{0}'.format(version)
    os.system('python -m pip install {0}'.format(latest_ptb))
```

```Bash
python install.py
```

# Shape Modelling using GIAS in the command prompt/ terminal
There are four key commands:
1. gias-rbfreg: Non-rigid registration of a reference mesh to all training meshes using RBF
2. gias-rigidreg: Rigid-body registration to align all fitted meshes to the reference mesh using ICP
3. gias-trainpcashapemodel: Perform principal components analysis on the aligned meshes to calculate the mean mesh and principal components of shape variation (PCs).
4. gias-pcreg: Performs a fit of the shape model to the target (point cloud or mesh) using the PCs

## The first step: the unspoken one
The very very first step before you do anything else is to remesh your surface meshes. You will need to decide on the number of nodes (vertices) you want your mesh to have. Some people will tell you to choose a template made from the list of mesh you already have but you will need to go one step further in order to have your meshes fitting properly especially if you have a large size range.

We recomment you choose a mesh around the lower quartile in terms of volume. Then remesh the mesh with a target edge lenght. For example for large bone we generally used 2 mmm. Once you chosen and remesh your template mesh. You can then move on to gias3 suggested first step.

## Hol'up a minute: the other unspoke step
Gias3's first step tell you to fit your mesh but if you do that you will find yourself having artifacts and you don't know where it came from. We suggest you do a alignment first. One way is to manually do it but if you have hundred of meshes, that can be life sucking. Another approach is to calculate the principle axis of the mesh (assuming the mesh have clearly definable axis). Then align the axis of the different meshes together. Once you have done that you can use iterative closes point to fine tune the alignment to your template mesh.

After doing all of that, you can now continue with the first step of Gias3.

## Ok the now the first step or is it third: Mesh fitting
The first step of the workflow is to non-rigidly register or fit one of our segmentations to the other segmentations, thereby representing all our segmentations by correspondent meshes. 

For this we use the commant gias-rbfreg. It uses radial basis functions to perform registrations between clouds of non-correspondent points.

> [!NOTE] 
> Your segmentations MUST be in units of millimetres. The default registration parameters are tuned to work for bone-sized objects digitised in mm.

We run:

```Bash
gias-rbfreg -b rbfreg_list.txt -d fitted_meshes --outext .ply
```

Let’s look at each argument of the command above:

    -b rbfreg_list.txt: invokes batch mode for gias-rbfreg and gives it the list of meshes to morph. gias-rbfreg will use the FIRST mesh in the list as the reference to morph to all other meshes in the list. Note that gias-rbfreg can be used in non-batch mode to register one mesh to another.
    -d fitted_meshes: defines the directory fitted meshes will be written into. “_rbfreg” will be appended to the end of the input file names.
    --outext .ply: defines the output file format. In this case, we define fitted meshes to be in the PLY format.

You can add -v to the command to view each registered mesh (if Mayavi is installed). You will have to close the pop-up window for the application to continue to the next mesh. Run gias-rbfreg --help to see the full list of commandline arguments.

As the application runs, you will see output .ply mesh files appear in the data/fitted_meshes folder.



 