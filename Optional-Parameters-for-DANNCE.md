DANNCE has other, optional parameters that can be put in the DANNCE base config (see `configs/dannce_mouse_config.yaml`) OR the project-specific `io.yaml` (see, e.g., `demo/markerless_mouse_1/io.yaml`). Put these optional parameters in the base config if you will use them across many projects, or in the `io.yaml` file if they are specific to a project.

***

### Shared Parameters
**verbose**. *int*. Either `1` or `0`. When set to `1`, tensorflow will print out training and prediction progress. When set to `0`, it won't. *(Default: `0`)*

**gpuID**. *string*. When using multiple GPUs, use this parameter to set which GPU will be used. If this is not set, by default tensorflow will allocate all GPUs. *(Default: `"0"`)*

***

### Training Parameters
**loss**. *string*. This is the loss function used for training. *(Default: `mask_nan_keep_loss`)*

>:bulb:This can either be the name of a loss function inside `dannce/engine/losses.py`, or the name of a keras loss function. In most cases, you'll just use `mask_nan_keep_loss`, which is just a mean squared error loss that ignores missing labels in a sample. 

**sigma**. *int*. When using the MAX network, this value sets the size of the spherical Gaussians (in mm) used as training targets for each landmark. This should scale with the size of your species (and volume size), and should roughly match the deviation of your labeled landmark positions from the true anatomical position of the landmark.

### Prediction Parameters
**start_batch**. *int*. Batch ID you want to start predicting from in `dannce-predict`. Useful for parallelizing prediction over multiple GPUs.