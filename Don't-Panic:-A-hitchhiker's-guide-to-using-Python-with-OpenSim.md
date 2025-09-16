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
> i.e. install all packages you can using conda first, since opensim is only available in conda. 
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

## Adding a custom geometry search path:

```Python
import opensim as osim

osim.ModelVisualizer.addDirToGeometrySearchPaths(custom_geometry_path)

```

## Loading in a model:

```Python
import opensim as osim

filepath = "gait2392.osim"
model = osim.Model(filepath)
```

## Initialise State

OpenSim works in states so you will need to initialise the state of the system.

```Python
model.initSystem()
model.initializeState()
state = model.getWorkingState()
```

# Running IK from trc file

```Python
from opensim import InverseKinematicsTool

if __name__ == "__main__":
    wkdir = "./data/"                        # your working dir where your trc files are
    template = "walking_IK_setup.xml"        # you can obtain this from the opensim gui by opening the IK tool and 
                                             # saving the IK configuration
    trc_name = "walking.trc"                 # the trc file you want to process

    model = "gait2392.osim"                  # the model you want to process

    ik = InverseKinematicsTool(template)     # loading the tool
    ik.set_marker_file("{0}{1}".format(wkdir, trc_name))
    if model is None:
        ik.setModel(model)
    b = ik.get_output_motion_file()
    bf = "{1}.mot".format(b[:b.rindex("/")], trc_name)
    ik.set_output_motion_file(bf)            # set mot filname for saving the results

    x = trc.data[:, 1]
    ik.setStartTime(x[0])                    # set start time
    ik.setEndTime(x[-1])                     # set end time

    try:
        ik.run()
    except RuntimeError:
        pass
    pass

```

# Using MMG's PTB package

## Running IK using C3D file.

There are two ways: one long way (add some lines of code to the script above), and the short way (let ptb handle everything).


### The long way
```Python
from opensim import InverseKinematicsTool
from ptb.util.data import TRC

if __name__ == "__main__":

    wkdir = "./data/"                        # your working dir where your trc files are
    template = "walking_IK_setup.xml"        # you can obtain this from the opensim gui by opening the IK tool and 
                                             # saving the IK configuration
    
    ##### New lines of code #####

    trial_c3d = "Walking.c3d"                # the c3d file you want to process


    # Generate TRC file
    trc = TRC.create_from_c3d("{0}{1}".format(wkdir , trial_c3d))
    trc.z_up_to_y_up()
    trc_name = trc_path[trc_path.rindex("/") + 1:]
    if not os.path.exists(wkdir):
            os.makedirs(wkdir)
    trc.write("{0}{1}.trc".format(wkdir, trc_name))

    #############################

    model = "gait2392.osim"                  # the model file (path) you want to process

    ik = InverseKinematicsTool(template)     # loading the tool
    ik.set_marker_file("{0}{1}.trc".format(wkdir, trc_name))
    if model is None:
        ik.setModel(model)
    b = ik.get_output_motion_file()
    bf = "{1}.sto".format(b[:b.rindex("/")], trc_name)
    ik.set_output_motion_file(bf)            # set mot filname for saving the results

    x = trc.data[:, 1]
    ik.setStartTime(x[0])                    # set start time
    ik.setEndTime(x[-1])                     # set end time

    try:
        ik.run()
    except RuntimeError:
        pass
    pass

```

### The short way

```Python
from ptb.util.gait.analysis import IK

if __name__ == "__main__":
    wkdir = "./data/"                                          # your working dir where your trc files are
    template = "{0}{1}".format(wkdir, "walking_IK_setup.xml")  # you can obtain this from the opensim gui by 
                                                               # opening the IK tool and saving the IK 
                                                               # configuration


    trial_c3d = "{0}{1}".format(wkdir, "Walking.c3d")    # the c3d file you want to process

    model = "{0}{1}".format(wkdir, "gait2392.osim")      # the model file (path) you want to process
    IK.run_from_c3d(wkdir, trial_c3d, template, model)

```

## Setting joint angles from MOT files

```Python
from ptb.util.gait.helpers import OsimHelper
from ptb.util.osim.osim_store import OSIMStorage

if __name__ == "__main__":
    mot_path = "walk08_IK.mot"
    m = OSIMStorage.read(mot_path)
    model_file_path = "scaled_gait2392.osim"
    osm_model = OsimHelper(model_file_path)
    frame_rate = int(1/m.store.dt)
    for i in range(0, m.store.data.shape[0]):
        joint = pd.Series(data=m.store.data[i, :], index=m.store.column_labels)
        osm_model.set_joints(joint)
```

## Converting joint angle data in MOT file to marker data then exporting as TRC 

```Python
from ptb.util.gait.helpers import OsimHelper
from ptb.util.osim.osim_store import OSIMStorage


if __name__ == "__main__":
    osm_model = OsimHelper("scaled_gait2392.osim")
    osm_model.export_marker_data_from_motion(r"walk08_IK.mot")
```

## Turning on and off markers for IK
In the OpenSim IK tool, you can turn off markers you don't have or are missing. 

```Python
from opensim import InverseKinematicsTool

if __name__ == "__main__":
    ik_template = "IK_Setup.xml"
    marker_name = "Sternum"    # Marker to Turn off or on
    enable = False    # False for off
    ik_tool = InverseKinematicsTool(ik_template)
    ikset = ik_tool.get_IKTaskSet()
    k = {i.getName(): i for i in ikset}
    k[marker_name].setApply(enable)

```

