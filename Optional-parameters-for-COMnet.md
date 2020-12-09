The COMnet has other, optional parameters that can be put in the COMnet base config (see `configs/com_mouse_config.yaml`) OR the project-specific `io.yaml` (see, e.g., `demo/markerless_mouse_1/io.yaml`). Put these optional parameters in the base config if you will use them across many projects, or in the `io.yaml` file if they are specific to a single project.

***

* ### Shared Parameters, Used for Both Training and Prediction
  * [verbose](#verbose)
  * [gpu_id](#gpu_id)
  * [interp](#interp)
  * [mono](#mono)

* Training parameters
  * [loss](#loss)
  * [sigma](#sigma)
  * [lr](#lr)
  * [lockfirst](#lockfirst)
  * [dsmode](#dsmode)
  * [downfac](#downfac)
  * [channel_combo](#channel_combo)
  * [augment_rotation](#augment_rotation)
  * [augment_rotation_val](#augment_rotation_val)
  * [augment_hue](#augment_hue)
  * [augment_hue_val](#augment_hue_val)
  * [augment_brightness](#augment_brightness)
  * [augment_bright_val](#augment_bright_val)
  * [augment_shear](#augment_shear)
  * [augment_shear_val](#augment_shear_val)
  * [augment_zoom](#augment_zoom)
  * [augment_zoom_val](#augment_zoom_val)
  * [augment_shift](#augment_shift)
  * [augment_shift_val](#augment_shift_val)

* Prediction parameters
  * [start_sample](#start_sample)
  * [max_num_samples](#max_num_samples)
  * [predict_mode](#predict_mode)


## **verbose**. 
*int*. Either `1` or `0`. When set to `1`, tensorflow will print out training and prediction progress. When set to `0`, it won't. *(Default: `0`)*

## **gpu_id**. 
*string*. When using multiple GPUs, use this parameter to set which GPU will be used. If this is not set, by default tensorflow will allocate all GPUs. *(Default: `"0"`)*

## **interp**. 
*string*. Either `nearest` or `linear`. Sets the interpolation method when building 3D volumes from 2D images. *(Default: `nearest`)*

>:bulb: Nearest neighbor interpolation is faster, but bilinear interpolation can in principle be more accurate. In the DANNCE paper, we used `nearest` for our analyses. Note that it is best to use the same interpolation method for both training and prediction.


Training Parameters
---
## **loss**. 
*string*. This is the loss function used for training. *(Default: `mask_nan_keep_loss`)*