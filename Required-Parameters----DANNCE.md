DANNCE requires that a core set of parameters be specified explicitly in the DANNCE base config (see `./configs/dannce_mouse_config.yaml` for an example).

**io_config**. *string*. This is the path, relative to where you are calling `dannce-train` or `dannce-predict`, to the project-specific `io.yaml` file that defines paths to required files, such as output directories and labeled data. In most cases you will be launching `dannce-train` or `dannce-predict` from within a project directory that contains an `io.yaml` file, so simply leaving this as `io.yaml` will point DANNCE to the correct file every time.

**new_n_channels_out**. *int*. This is the number of landmarks you are tracking in your dataset. For instance, if your skeleton contains 22 points, then set `new_n_channels_out: 22`.

**batch_size**. *int*. This is the number of timepoints that will be included in a batch of samples during training and prediction. This value is constrained by the amount of GPU memory you can access. For prediction, increasing `batch_size` may increase prediction speed. For training, `batch_size` can be modified as a hyperparameter. The effect of batch size on training is an open area of research in deep learning, although there is agreement that the optimal batch size is problem- and data-specific, thus batch size is often included in hyperparameter optmizations. 

**old_n_channels_out**. *int*. This is the number of landmarks that were tracked by the network whose weights you are fine-tuning from. 