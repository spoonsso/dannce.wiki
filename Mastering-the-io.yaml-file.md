The `io.yaml` file is placed in the root directory of each session and controls session-specific parameters and paths to required files and to output directories. 

>:bulb: While we recommend that each session directory contain its own `io.yaml` file, it's also possible to use just a sinle `io.yaml` by carefully designing and using relative paths.

Minimal `io.yaml`
--- 
![Image](https://raw.githubusercontent.com/spoonsso/dannce/master/common/ioyaml.png?token=AAW2P4ZVI2MYHCWA37R4NZK7IQZMG)

At a minimum, the `io.yaml` must contain the following:

**`com_train_dir`**. The path to the directory in which COM network weights will be saved by `com-train`. If this directory does not exist, it will be created.

**`com_predict_dir`**. The path to the directory where detailed COM predictions will be stored, after running `com-predict`. If this directory does not exist, it will be created. In addition to this prediction directory, COM predictions will also be added to your `label3d_dannce.mat` file.

**`dannce_train_dir`**. The path to the directory in which DANNCE network weights will be saved by `dannce-train`. If this directory does not exist, it will be created.

**`dannce_predict_dir`**. The path to the directory where detailed DANNCE predictions will be stored, after running `dannce-predict`. If this directory does not exist, it will be created. 

If you use relative paths for the above directories, which we recommend, the paths must be relative to the location from which you call DANNCE or COM programs (`com-train`,`com-predict`,`dannce-train`,`dannce-predict`). This location should in most cases be the root directory of a session.

**`exp`** defines the start of a block of parameters that tell dannce-train and com-train where to find the labels required for training. The block must, at a minimum, include:

- **`label3d_file`**. The path to the file containing your training labels for a single session. To train across multiple sessions, just include a `label3d_file` argument for every label file that will be included.


Expanded `io.yaml`
---
**`com_predict_weights`**. The default behavior of `com-predict` is to look in `./COM/train_results/` for the weights file used for prediction, because that is the default path used during training. Alternatively, the path to the weights file can be manually specified using the `com_predict_weights` parameter.

 **`dannce_predict_weights`**. The default behavior of `dannce-predict` is to look in `./DANNCE/train_results/` for the weights file used for prediction, because that is the default path used during training. Alternatively, the path to the weights file can be manually specified using the `dannce_predict_weights` parameter.\

**`exp`**. There are three other optional parameters than can be included in the `exp` block.

- **`camnames`**. Use this variable to specify a different set of camera names than exist inside your label3d file. This can useful if you, e.g., want to duplicate a specific set of cameras.
- **`viddir`**. If the videos associated with a `label3d_file` do not exist in the `videos` directory, manually specify the path to the videos folder here.
- **`com_file`**. If you are working with a com3d.pickle or com3d.mat file, use this parameter to specify the path to this file. com3d.pickle files provide more granular control of your COM predictions. 

**`com_exp`**. If you would like to specify a different set of labels for training the COM net, they can be placed in the `com_exp` block, which formatted identically to `exp`. This is useful for when you have extra labeled "COM only" data to help train the COM network. These data are much easier to acquire than a full set of labels.