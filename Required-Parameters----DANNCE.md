DANNCE requires that a core set of parameters be specified explicitly in the DANNCE base config (see `./configs/dannce_mouse_config.yaml` for an example).

**io_config**. *string*. This is the path, relative to where you are calling `dannce-train` or `dannce-predict`, to the project-specific `io.yaml` file that defines paths to required files, such as output directories and labeled data. In most cases you will be launching `dannce-train` or `dannce-predict` from within a project directory that contains an `io.yaml` file, so simply leaving this as `io.yaml` will point DANNCE to the correct file every time.

**new_n_channels_out**. *int*. This is the number of landmarks you are tracking in your dataset. For instance, if your skeleton contains 22 points, then set `new_n_channels_out: 22`.

**old_n_channels_out**. *int*. This is the number of landmarks that were tracked by the network whose weights you are fine-tuning from. 