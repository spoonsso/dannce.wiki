DANNCE has other, optional parameters that can be put in the DANNCE base config (see `configs/dannce_mouse_config.yaml`) OR the project-specific `io.yaml` (see, e.g., `demo/markerless_mouse_1/io.yaml`). Put these optional parameters in the base config if you will use them across many projects, or in the `io.yaml` file if they are specific to a project.

**verbose**. *int*. Either `1` or `0`. When set to `1`, tensorflow will print out training and prediction progress. When set to `0`, it won't. *(Default: `0`)*

**gpuID**. *string*. When using multiple GPUs, use this parameter to set which GPU will be used. If this is not set, by default tensorflow will allocate all GPUs. *(Default: `"0"`)*

