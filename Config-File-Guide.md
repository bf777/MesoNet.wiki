If you're using the [command line](https://github.com/bf777/MesoNet/wiki/Quick-Start-Guide#command-line-interface-method) to run MesoNet, you will generate a configuration file containing various parameters that can be adjusted to customize your MesoNet analysis.

### Testing config file

When you are _testing_ a MesoNet model, you will get a config file called `mesonet_test_config.yaml`. Here's a guide to the parameters you can change in that file:

`atlas` (default: `False`): Set to `True` to just predict the four cortical landmarks on your brain images, and not segment your brain images by region. Upon running `mesonet.predict_dlc(config_file)`, MesoNet will output your brain images labelled with these landmarks as well as a file with the coordinates of these landmarks. Set to `False` to carry out the full brain image segmentation workflow.

`config` (default: `dlc/config.yaml`): The location (within the MesoNet repository) of a DeepLabCut config file that references the landmark alignment model that we provide with MesoNet. Don't change this unless you have your own DeepLabCut model for identifying cortical landmarks that you would like to use instead.

`git_repo_base` (automatically determined): The automatically determined location of your MesoNet git repository, which is necessary to access the U-net and DLC models that we provide. Do not change this path manually unless you're moving the git repository around after creating this config file (the repository will automatically be located each time you generate this config file).

`input_file` (no default): The full path to the folder containing your input brain images. This must be specified as an argument to `mesonet.config_project` when you create this config file, but you can change the path here at any time.

`mat_save` (default: `True`): Choose whether or not to export each predicted cortical region, each region's centrepoint, and the overall region of the brain to a .mat file (`True` = output .mat files, `False` = don't output .mat files).

`model` (default: `models/unet_bundary.hdf5`): The location (within the MesoNet repository) of a U-net model to be used for finding the boundaries of the brain region (as the default model does), or (if you have a specially trained model for this purpose) segmenting the entire brain into regions without the need for atlas alignment. Only choose another model if you have another model that you would like to use for segmenting the brain.

`num_images` (automatically determined from `input_file`): The number of brain images in the folder. Only change this if you add or remove images from the folder after generating this config file but before starting your analysis (in particular, it's not a good idea to change this number after running `mesonet.predict_regions(config_file)` as it can cause the code to break).

`output_file` (no default): The full path to the folder to which you'd like to save all of the outputs of your MesoNet analyses. This must be specified as an argument to `mesonet.config_project` when you create this config file, but you can change the path here at any time.

`sensory_match` (default: `False`): If `True`, MesoNet will attempt to align your brain images using peaks of sensory activation on sensory maps that you provide in a folder named `sensory` inside your input images folder. If you do not have such images, keep this value as `False`.

`sensory_path` (no default): The full path to the folder containing the functional images optionally used for further aligning each input brain image. Ensure that this folder contains one folder for each input brain image, with three sensory images from that particular brain in each subfolder.

`threshold` (default: `0.0001`): Adjusts the sensitivity of the algorithm used to define individual brain regions from the brain atlas. **NOTE:** Changing this number may significantly change the quality of the brain region predictions; only change it if your brain images are not being segmented properly! In general, increasing this number causes each brain region contour to be smaller (less like the brain atlas); decreasing this number causes each brain region contour to be larger (more like the brain atlas).

### Training config file

When you are _training_ a MesoNet model, you will get a config file called `mesonet_train_config.yaml`. Here's a guide to the parameters you can change in that file:

`git_repo_base` (automatically determined): The automatically determined location of your MesoNet git repository, which is necessary to access the U-net and DLC models that we provide and is the default save location for the U-net models that you train. Do not change this path manually unless you're moving the git repository around after creating this config file (the repository will automatically be located each time you generate this config file).

`epochs` (default: `60`): The number of epochs for which the model will be trained. You may wish to reduce this number if you're updating an existing model.

`input_file` (no default): The full path to the folder containing your input brain images and corresponding binary masks delineating the borders of the brain region for each image. The brain images themselves must be in a subfolder of `input_file` called `images`; the masks must be in a subfolder called `label`. This must be specified as an argument to `mesonet.config_project` when you create this config file, but you can change the path here at any time.

`log_folder` (no default): The folder to which logging data should be output (and where this config file will be saved).

`model_name` (default: `my_unet.hdf5`): The name for the model that you are going to train (must include `.hdf5` extension!)

`steps_per_epoch` (default: `300`): The number of steps per training epoch. Influences the pace at which the model is trained.