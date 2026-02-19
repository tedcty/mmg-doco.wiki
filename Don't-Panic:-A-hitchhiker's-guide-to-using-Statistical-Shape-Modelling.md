> “The Ultimate Answer to Life, The Universe and Everything is ....."

# Overview
GIAS is friend, not food, oh wait, sorry, wrong story. The following is a guide to setting up GIAS and an example of how to use it for statistical shape modelling. This could be useful if you find yourself making spaghetti instead of an SSM. (I think I should stop writing these when I'm hungry)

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

As always, we recommend you set up a new Python environment. If you don't know how to do this, don't panic. A tutorial on how to do this can be found [here](https://github.com/tedcty/mmg-doco/wiki/Don't-Panic:-A-Hitchhiker's-Guide-to-Freeing-yourself-from-Matlab-with-Python).

> [!TIP]
> **TL;DR**
> <br>
> Download Miniconda or Anaconda from here: [anaconda.com](https://www.anaconda.com/download) and install it to your computer.
> <br>
> <br>
> Open up Anaconda Prompt
> ![Prompt](https://github.com/tedcty/mmg-doco/blob/main/Resources/Images/Screenshot%202025-09-05%20151831.png)
> <br>
> Type in the following commands to create a new environment:
> ```Bash
> conda create -n gias_env python=3.12
> ```
>
> 
> Activate your environment: gias_env
> ```Bash
> conda activate gias_env
> ```

The following section will take you through the steps to GIAS and ptb for shape modelling. If you don't want to do that, you can download and run [install_all_requirements.py](https://github.com/tedcty/mmg-doco/blob/main/Scripts/install/install_all_requirements.py) in your Python environment.
<br>
```Bash
python install_all_requirements.py
```

## Dependencies

If you need tsfresh you need to install it first:

```Bash
conda install -y conda-forge::tsfresh
```

Then very important you need to install the requirements for Mayavi

```Bash
conda install -y PySide6 vtk
```

Before continuing, you need to install Mayavi

```Bash
conda install -y mayavi
```

If you need OpenSim, you will need to install Opensim next. 

```Bash
conda install -y -c opensim-org opensim
```

Now you are ready to install Gias3

## Installing GIAS3

First, install a specific Pydicom version otherwise Gias3 will not work properly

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

> [!Warning]
> Visualisation package requires Mayavi and Matplotlib. Please install Mayavi first before installing this package.
> Also, this package does not fully work; the 3D visualiser is broken for Qt6 and older version of Qt5 have compatibily issues.
> Regardless, this package will need to be installed for gias.applications and gias.examples.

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

Example data can be found here: [Gias3 femur data](https://github.com/tedcty/mmg-doco/tree/main/Resources/Gias3/data)

There are four key commands:
1. **gias-rbfreg**: Non-rigid registration of a reference mesh to all training meshes using RBF
2. **gias-rigidreg**: Rigid-body registration to align all fitted meshes to the reference mesh using ICP
3. **gias-trainpcashapemodel**: Perform principal components analysis on the aligned meshes to calculate the mean mesh and principal components of shape variation (PCs).
4. **gias-pcreg**: Performs a fit of the shape model to the target (point cloud or mesh) using the PCs

## The first step: the unspoken one
The very very first step before you do anything else is to remesh your surface meshes. You will need to decide on the number of nodes (vertices) you want your mesh to have. Some people will tell you to choose a template made from the list of mesh you already have but you will need to go one step further in order to have your meshes fitting properly especially if you have a large size range.

You can use [MeshLab](https://www.meshlab.net/) (App) or [pymeshlab](https://pymeshlab.readthedocs.io/en/latest/) (Python Scripting) for this step (pymeshlab should be installed when you install ptb).

We recomment you choose a mesh around the lower quartile in terms of volume. Then remesh the mesh with a target edge lenght. For example for large bone we generally used 2 mm. Once you chosen and remesh your template mesh. You can then move on to gias3 suggested first step.

## Hol'up a minute: the other unspoke step
Gias3's first step tell you to fit your mesh but if you do that you will find yourself having artifacts and you don't know where it came from. We suggest you do a alignment first. One way is to manually do it but if you have hundred of meshes, that can be life sucking. Another approach is to calculate the principle axis of the mesh (assuming the mesh have clearly definable axis). Then align the axis of the different meshes together. Once you have done that you can use iterative closes point to fine tune the alignment to your template mesh.

After doing all of that, you can now continue with the first step of Gias3.

## Ok the now the first step or is it third?: Mesh fitting
The first step of the workflow is to non-rigidly register or fit one of our segmentations to the other segmentations, thereby representing all our segmentations by correspondent meshes. 

For this we use the commant gias-rbfreg. It uses radial basis functions to perform registrations between clouds of non-correspondent points.

> [!NOTE] 
> Your segmentations MUST be in units of millimetres. The default registration parameters are tuned to work for bone-sized objects digitised in mm.

We run:

```Bash
gias-rbfreg -b rbfreg_list.txt -d fitted_meshes --outext .ply
```

Let’s look at each argument of the command above:

```Bash
    -b rbfreg_list.txt
```
this invokes batch mode for gias-rbfreg and gives it the list of meshes to morph. 
> [!Caution]
> gias-rbfreg will use the FIRST mesh in the list as the reference to morph to all other meshes in the list.  

> [!Note]
> gias-rbfreg can be used in non-batch mode to register one mesh to another.

```Bash
    -d fitted_meshes
```
defines the directory fitted meshes will be written into. “_rbfreg” will be appended to the end of the input file names.


```Bash
    --outext .ply 
```
defines the output file format. In this case, we define fitted meshes to be in the PLY format.

> [!Caution]
> Do not add -v to the command to view each registered mesh (even if Mayavi is installed). Because it may hang or throw an error due to incompatibilitywith qt6

Run gias-rbfreg --help to see the full list of commandline arguments.

As the application runs, you will see output .ply mesh files appear in the data/fitted_meshes folder.

## The alignment step: again

The second step of the workflow is to rigidly align the fitted meshes to remove rotational and translational variations. We run:

```Bash
gias-rigidreg corr_r -b rigidreg_list.txt -d aligned_meshes --outext .ply
```

The argument corr_r tells gias-rigidreg to use the correspondent rigid registration mode. If we want to normalise size as well, we can use corr_rs to apply scaling during alignment. As is step 1, the other arguments define the list of meshes to process, the output directory, and the output file format. “_rigidreg” will be appended to the end of input filenames.

You can add -v to the command to view each registered mesh (if Mayavi is installed). You will have to close the pop-up window for the application to continue to the next mesh. Run gias-rbfreg --help to see the full list of commandline arguments.

As the application runs, you will see output .ply mesh files appear in the data/aligned_meshes folder.

## The actual SSM generation step
The final step of the workflow is to perform PCA on the aligned meshes to generate our mean mesh and principal components. In additional, we will also generate meshes along each of the first 3 principal components. We run:

gias-trainpcashapemodel pca_list.txt -n 9 -r 0 1 2 -o shape_model/femur --plot_pcs 9 -v

In the command above

```Bash
    pca_list.txt
```
Defines the file containing the list of aligned meshes to process.

```Bash
    -n 9
```
Tells the application to calculates the first 9 principal components using an [incremental PCA method](http://scikit-learn.org/stable/auto_examples/decomposition/plot_incremental_pca.html). If we leave this argument out, the application will attempt to calculate all principal components, which may result in memory errors if the number of features is greater than ~10,000. In our example of 10 training meshes, there are only 9 principal components.

```Bash
    -r 0 1 2
```
Tells the application to reconstructs meshes at +2 and -2 standard deviations along the first 3 principal components (number starts at 0).

```Bash
    -o shape_model/femur
```
Defines the output file name. Reconstructed meshes will have this as the first part of their filenames.

```Bash
    --plot_pcs 9
```
Tells the application to display plots of the variance explained by each of the first 9 principal components and the spread of our shapes in shape space. Make sure the number given here is equal or less than the number of principal components to calculate.

> [!Caution]
> Do not use this option
> <br>
>    -v: turns on 3D visualisation of the meshes and principal components (mayavi must be working for this to work).

Run 
```Bash
gias-trainpcashapemodel --help
```

to see the full list of commandline arguments.

As the application runs, you will see the mean and reconstructed meshes appear in the shape_models folder. There is also the femur.pc.npz file which contains the principal component vectors and scores. This file can be loaded using numpy.load.

Two figures will also appear. The bar graph shows the proportion of variance explained by each principal component. The scatter-plot shows the spread of each meshes principal component score along the first two principal components.

## What can you do with your brand new shape model

One common use of a shape model is non-rigid registration or shape reconstruction from incomplete data. The RBF-based non-rigid registration we used in step 1 was not constrained by what the shape of an object should be, and so can result in unrealistic shapes, especially when fitting to noisy or incomplete data.

In this step we will perform registration to incomplete data by morphing the mean mesh according to the principal components we just calculated. The registration is an optimisation of the translation, rotation, and the PC scores used to deform the mean mesh so that we minimise the distance between the target surface and the deformed mesh mesh. We run:

```Bash
gias-pcreg shape_model/femur_mean.ply shape_model/femur.pc.npz 0 1 2 3 4 ts -a -m 0.1 -v -t segmentations_partial/2008_1526_l_partial.ply -o segmentations_partial/2008_1526_l_recon.ply
```

In the command above: 
```
- shape_model/femur_mean.ply
```

Defines the file path to the mean mesh. 
<br>
<br>
```
- shape_model/femur.pc.npz
```

Define the file path to the principal components
<br>
<br>
```
- 0 1 2 3 4
```
They are the principal components we will use to deform the mean mesh
<br>
<br>
```
- ts
```
Defines the way registration error is calculated as the distance between each target point and its closest source (mean mesh) point. 
<br>
<br>
```
-a
```
Turns on the option to automatically perform a rigid-body registration before shape model registration. If you have already aligned your target mesh to the mean mesh, then leave this option out of the command. 
<br>
<br>

```
-m 0.1
```
Defines the weighting on the Mahalanobis penalty term. The higher this weighting, the closer the registered mesh will be to the mean, at the cost of accuracy. 
<br>
<br>
```
-t segmentations_partial/2008_1526_l_partial.ply 
```
Defines the file path to the segmentation we would like to register to.
<br>
<br>
```
-o segmentations_partial/2008_1526_l_pcreg.ply
```
Define the file path to the output registered mesh.

> [!Caution]
> Do not use this option
> <br>
> -v: turns on visualisation and it will break.



As the application runs, you will see some results printed in the command prompt. “initial rms distance” and “final rms distance” are the root-mean-squared distances between the target surface and the mean surface before and after shape model registration.

In the 3-D visualiser, selecting “target”, “mean”, and “mean morphed” and clicking update will show the target partial surface, the mean mesh, and the registered mean mesh, respectively. You can see that the target surface is missing most of the femoral shaft. The registered mean mesh is fitted to the proximal, distal, and the mid-shaft. There are some obvious errors on the femoral head and the mid-shaft, mainly due to the very small training set of the shape model. For an analysis of the accuracy of shape model reconstruction of partial data, see [this paper](http://www.tandfonline.com/doi/abs/10.1080/10255842.2016.1263301).


# New Visualiser for GIAS3 SSM Models
![alt](https://github.com/tedcty/mmg-doco/blob/main/Resources/Images/Screenshot%202025-10-20%20093206(ssm_viewer_beta_0.1.0).png)
MMG is please to annouce, there is a new visualiser developed for GIAS3 to visualise the resulting SSM ... the [ssm_viewer_beta](https://github.com/tedcty/ssm_viewer/releases/) (We do need to think of a better name for this viewer)
 