DANNCE has other, optional parameters that can be put in the DANNCE base config (see `configs/dannce_mouse_config.yaml`) OR the project-specific `io.yaml` (see, e.g., `demo/markerless_mouse_1/io.yaml`). Put these optional parameters in the base config if you will use them across many projects, or in the `io.yaml` file if they are specific to a project.

***

Shared Parameters, Used for Both Training and Prediction
---

**verbose**. *int*. Either `1` or `0`. When set to `1`, tensorflow will print out training and prediction progress. When set to `0`, it won't. *(Default: `0`)*

**gpuID**. *string*. When using multiple GPUs, use this parameter to set which GPU will be used. If this is not set, by default tensorflow will allocate all GPUs. *(Default: `"0"`)*

**interp**. *string*. Either `nearest` or `linear`. Sets the interpolation method when building 3D volumes from 2D images. *(Default: `nearest`)*

>:bulb: Nearest neighbor interpolation is faster, but bilinear interpolation can in principle be more accurate. In the DANNCE paper, we used `nearest` for our analyses. Note that it is best to use the same interpolation method for both training and prediction.

**depth**. *boolean*. Either `True` or `False`. If `True`, the depth of each voxel in the 3D volume, relative to the image, is appended as a fourth channel. *(Default: `False`)*

>:bulb: In principle, depth information should help DANNCE's understanding of 3D space, but we have not tested this option extensively outside of a monocular view paradigm, where depth information becomes critical for resolving depth ambiguities. Note that is *not* depth from a depth camera, rather voxel depth information freely available when using projective geometry. One worry is that depth features may encourage overfitting to specific view configurations or positions in the arena.
 
***

Training Parameters
---
**loss**. *string*. This is the loss function used for training. *(Default: `mask_nan_keep_loss`)*

>:bulb:This can either be the name of a loss function inside `dannce/engine/losses.py`, or the name of a keras loss function. In most cases, you'll just use `mask_nan_keep_loss`, which is just a mean squared error loss that ignores missing labels in a sample. 

**sigma**. *int*. When using the MAX network, this value sets the size of the spherical Gaussians (in mm) used as training targets for each landmark. *(Default: `10`)*

>:bulb:This should scale with the size of your species (and volume size), and should roughly match the deviation of your labeled landmark positions from the true anatomical position of the landmark.

**lr**. *float*. The learning rate used by the Adam optimizer during training. *(Default: `1e-3`)*

>:bulb: The learning rate is often included in hyperparameter searches. If not performing a systematic search, you might still try a few different learning rates to see if this improves performance. We do not recommend learning rates larger than 1e-2.

**n_layers_locked**. *int*. The number of layers in the pretrained model (starting from the input layer) whose weights are locked and will not update during training. *(Default: `2`)*

>:bulb: After training on a large database, early layers in a CNN have learned to capture features universal to all images (such as edges) and thus do not need to be finetuned for another domain. The rule of thumb is that the more data you are using for finetuning, the more layers you should unlock. However, in our experiments we find that locking just the first convolutional layer works well, even when finetuning with just 50 samples. 

**rotate**. *boolean*. Either `True` of `False`. When `True`, image volumes are rotated randomly during training as a form of image augmentation. *(Default: `True`)*

>:bulb: We leave this set to `True` for all of our analyses, including training over Rat 7M.

***

Prediction Parameters
---
**start_batch**. *int*. Batch ID you want to start predicting from in `dannce-predict`. Useful for parallelizing prediction over multiple GPUs. *(Default: `0`)*

**predict_model**. *string*. The backend used for 3D volume generation during prediction. *(Default: `torch`)*

>- `torch` uses PyTorch (**fastest**).
>- `tf` uses TensorFlow (use if you do not have PyTorch installed for some reason).
>- `numpy` does not use the GPU for volume generation (**slowest**). This is a backup method for when there are OOM issues on a GPU. 
