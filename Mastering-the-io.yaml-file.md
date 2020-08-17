The `io.yaml` file is placed in the root directory of each session and controls session-specific parameters and paths to required files and to output directories. 

>:bulb: While we recommend that each session directory contain its own `io.yaml` file, it's also possible to recycle the `io.yaml` by carefully designing and using relative paths.

Minimal `io.yaml`
--- 
At a minimum, the `io.yaml` must contain the following:

`**com_train_dir**`. The path to the directory in which COM network weights will be saved by `com-train`. If this directory does not exist, it will be created.

`**com_predict_dir**`. The path to the directory where detailed COM predictions will be stored, after running `com-predict`. If this directory does not exist, it will be created. In addition to this prediction directory, COM predictions will also be added to your `label3d_dannce.mat` file.

`**dannce_train_dir**`. The path to the directory in which DANNCE network weights will be saved by `dannce-train`. If this directory does not exist, it will be created.

`**dannce_predict_dir**`. The path to the directory where detailed DANNCE predictions will be stored, after running `dannce-predict`. If this directory does not exist, it will be created. 

If you use relative paths for the above directories, which we recommend, the paths must be relative to the location from which you call DANNCE or COM functions. This location should in most cases be the root directory of a session.

`**exp**` defines the start of a block of parameters that tell dannce-train and com-train where to find the labels required for training. The block must, at a minimum, include:

- `**label3d_file**`. The path to the file containing your training labels for a single session. To train across multiple sessions, just include a `label3d_file` argument for every label file that will be included.