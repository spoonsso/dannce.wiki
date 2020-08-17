DANNCE requires that a core set of parameters be specified explicitly in the DANNCE base config (see `./configs/dannce_mouse_config.yaml` for an example).

* ### Parameters
  * [io_config](#io_config)
  * [new_n_channels_out](#new_n_channels_out)
  * [batch_size](#batch_size)
  * [epochs](#epochs)
  * [train_mode](#train_mode)
  * [net_type](#net_type)
  * [num_validation_per_exp](#num_validation_per_exp)
  * [vol_size](#vol_size)
  * [max_num_samples](#max_num_samples)
  * [dannce_finetune_weights](#dannce_finetine_weights)

## **io_config** 
*string*. This is the path, relative to where you are calling `dannce-train` or `dannce-predict`, to the project-specific `io.yaml` file that defines paths to required files, such as output directories and labeled data. 

>:bulb: In most cases you will be launching `dannce-train` or `dannce-predict` from within a project directory that contains an `io.yaml` file, so simply leaving this as `io_config: io.yaml` will point DANNCE to the correct file every time.


## **new_n_channels_out** 
*int*. This is the number of landmarks you are tracking in your dataset. For instance, if your skeleton contains 22 points, then set `new_n_channels_out: 22`.

## **batch_size** 
*int*. This is the number of timepoints that will be included in a batch of samples during training and prediction. This value is constrained by the amount of GPU memory you can access. 
>:bulb:For prediction, increasing `batch_size` may increase prediction speed. For training, `batch_size` can be modified as a hyperparameter. The effect of batch size on training is an open area of research in deep learning, although there is agreement that the optimal batch size is problem- and data-specific. We typically use `batch_size: 4`.

## **epochs** 
*int*. This is the number of times your full dataset will be looped over during training. 
>:bulb:You should need fewer epochs as you increase the number of images in your training dataset. With ~100 timepoints in the training set, 500-1000 epochs is probably sufficient. Inspect your training and validation loss in your tensorboard logs. If using a validation set, you should continue to train if the validation loss has not yet plateaued. 

## **train_mode** 
*string*. Possible values: `finetune`, `new`, or `continued`. This sets the training mode.

:small_blue_diamond:  `finetune` is used to train with your labels starting from pretrained weights

:small_blue_diamond:  `new` initializes a new network from scratch and likely requires thousands of labeled frames

:small_blue_diamond:  `continued` is used if you want to train a model for more epochs after an initial training session. It saves the weights and optimizer state of the network so it picks up right where it left off.

>:bulb:Typically you will just use `finetune`. Only use `new` if you have more than 10k labeled frames. Use `continued` to restart training if it is cut short, off if you would like to continue training for additional epochs.

## **net_type** 
*string*. Possible values: `AVG` or `MAX`. This parameter toggles between two different versions of DANNCE. 
>:bulb:The `AVG` version can achieve better accuracy, but is sometimes harder to train. `net_type: AVG` must be paired with weights from a pretrained `AVG` model when finetuning, and `net_type: MAX` must be paired with weights from a pretrained `MAX` model when finetuning. DANNCE will use weights in the folder specified in `dannce_finetune_weights`. We recommend starting with `AVG`.


## **num_validation_per_exp** 
*int*. Number of samples (i.e. timepoints;per animal) used for assessing validation metrics during training.

>:bulb:The more validation samples you use, the more accurately you can assess the accuracy of your models during training, thus allowing you better determine at which epoch you should stop training, or which of several alternative models will track better. However, the more validation samples you use, the fewer samples you can use for the actual training. We recommend using `num_validation_per_exp: 0` unless you are using over 100 samples per animal. 


## **vol_size** 
*int*. The length (in mm) of one size of the 3D cube whose center is the animal's 3D position. 

>:bulb: This should be big enough to fit the entire animal, with a little wiggle room to accommodate noise in the 3D COM.


## **max_num_samples**
*int*. During prediction, this sets the total number of timepoints evaluated.

## **dannce_finetune_weights** 
*string*. If finetuning, this must be the path to the directory containing the pretrained weights file.

