Ready to train your own MesoNet model to identify brain regions? Start here!

**Note:** Before starting this tutorial, make sure you've installed MesoNet and its dependencies using the instructions found in [Installation](#installation).

As with the testing interface, MesoNet can be used in one of two ways:

* through a **graphical user interface (GUI)**, which doesn't require you to type any code. This method is useful if you have a set of brain images and you want to paint in the cortex region using a graphical interface, and aren't interested in customizing various parameters such as the machine learning model parameters.

* through a **command line interface (CLI)**, which requires you to type a minimal amount of code using IPython. This method is useful if you're using a Jupyter notebook, Colab environment, or another environment that doesn't easily support GUIs, or if you want to customize various parameters in the code. This option is also useful if you already have a set of binary masks paired with the brain images (e.g. created in another image editing app).

Let's go through how you can use each method to train a model to automatically segment a cortical image by region.

## Basic procedure
### U-Net
The U-Net model will delimit the boundary of the cortex visible in the brain image. As such, in order to train this model, you will need to pair each input brain image with a drawing where the cortex is white and everything outside the cortex is black. Our GUI provides you with an interface to create and save these drawings alongside the original input brain images.

### DeepLabCut
The DeepLabCut model will locate nine cortical landmarks based on your labelling these landmarks in a set of brain images. Our GUI helps you prepare the DeepLabCut project, guides you into DeepLabCut's labelling GUI, and trains the DeepLabCut model based on these labels.

## Preparation
For best results, please make sure that all of your brain images are 8-bit, and in .png format.

**GUI method**: Place all of your brain images in a single directory.

**Command line interface method**: For each image that you wish to use in your training set, create a binary mask where the whole cortical region is filled in white and the rest of the picture is filled in black. Put the brain images in a folder called `image`, and put the masks in a folder called `label`. Put both of these folders together in a single folder, which you'll use as your input folder.

***

## Graphical User Interface (GUI) method

### Quick usage reference:

1. 
```
activate DLC-GPU
```
2.
```
ipython
```
3.
```
import mesonet
mesonet.gui_start('train')
```
4. Input folder: select input images
5. Save folder: select folder to which you'll save the input images paired with the U-Net masks
6. Log folder: select folder to which you'll record output data
7. DLC folder: select folder to which you'll output the DeepLabCut model
8. Paint a mask of the cortical boundaries, then click "Save current mask to file"
9. Choose model name (type an existing model name to update existing model with new data)
10. Click "Train U-Net model" to train model
11. Create a DeepLabCut configuration file with "Generate DLC config file"
12. Click "Label brain images with landmarks" to label DeepLabCut landmarks
13. Set up parameters to train DeepLabCut model, then click "Train DLC model"

### Complete guide:

1. If you haven't already done so, open your favourite command line application (e.g. Terminal on Mac or Linux, or Command Prompt on Windows) and activate the DeepLabCut environment for your computer by typing `activate` followed by the name of the DeepLabCut environment that you installed (based on [the instructions given here](https://github.com/AlexEMG/DeepLabCut/blob/master/conda-environments/README.md)). For example, you might type:
```
activate DLC-GPU
```

2. Start IPython by typing `ipython` at the command line.

3. To start the gui for training a new model to your dataset, type:
```
import mesonet
mesonet.gui_start('train')
```

You should see a screen like this:

![The screen that appears when you start MesoNet's training interface](https://github.com/bf777/MesoNet/blob/master/img/train_APR29.PNG)

4. Next to "Input folder" at the top of the screen, click "Browse..." and select a folder containing your brain images, which should be in the format outlined above in the Preparation section. Don't be alarmed if nothing appears in the directory - if you have images matching these criteria in the directory, they will appear in the GUI!

5. Next to "Save folder" at the top of the screen, click "Browse..." and select (or create) an empty folder to which you want to save your brain images and masks for training the model.

6. Next to "Log folder" at the top of the screen, click "Browse..." and select (or create) an empty folder to which you want to record the output data from the U-net model.

7. Next to "DLC folder" at the top of the screen, click "Browse..." and select (or create) an empty folder to which you want to save the DeepLabCut project.

8. Turn your attention to the brain image. As discussed in [Preparation](#Preparation), you will need to paint in the cortical region on the brain image. You can adjust the brush size for the painting (in pixels) by changing the value next to "Brush Size" in the top right part of the window. Click and drag on the image where you want to paint the cortical region (white pixels). Once you're finished, click "Save current mask to file". This will save your painted region against a black background into a `label` subfolder of the directory you chose in "Save folder". A copy of the original image will also be saved into a corresponding `image` subfolder. Go through each image using the left and right arrow keys or the arrow buttons at the bottom of the screen, painting in the cortical region and clicking "Save current mask to file" each time. If you want to repaint an image, you can return to that image and paint it over again; saving it again will overwrite the original image.

9. Give your model a name by typing it in the box next to "Model name"; make sure the model name ends with `.hdf5`. NOTE: If the model name that you select already exists in your copy of the MesoNet git repository, it will train the existing model with the data that you have provided (i.e. online learning) instead of training a new model. You may wish to do this if, for example, you have a good model and you want to train it on additional data to make it more robust. Click on "Train U-Net model" to train the U-Net model. 

Note that your input images and masks will be automatically augmented (rotated and skewed) to increase the robustness of the model. Note that at the end of training, you may need to exit the GUI. In that case, simply re-enter IPython and type:
```
import mesonet
mesonet.gui_start('train')
```
before filling in the input, save, log, and DLC folders. You do not need to re-create the masks, as they've already been saved.

10. Congratulations, you've created your U-net model! Now it is time to label the anatomical landmarks on the brain for processing in DeepLabCut (DLC). Type a label for the model in the box next to "Task", and type the labeler's name next to "Name". Then, click "Generate DLC config file" to generate a new folder where the DLC computations will take place (this folder will be located at the path specified in the "DLC Folder" box). The folder will be labelled in the format `Task-Labeler-YYYY-MM-DD` (e.g. `MesoNet-Labeler-2020-04-29`).

11. Click "Label brain images with landmarks" to be taken to DeepLabCut's interface for labelling the anatomical landmarks. Note that you may have to type "yes" in the command line after you click this button. You can find instructions on how to use this interface from the DeepLabCut developers [here](https://github.com/AlexEMG/DeepLabCut/blob/master/docs/functionDetails.md#d-label-frames).

12. Once you've finished labelling the images, check the parameters under "Display iters", "Save iters", and "Max iters". These numbers define how often DeepLabCut will print out the results of the model, at what frequency it should save the model (e.g. every 1000 iterations), and (in newer versions of DLC) the maximum number of iterations for which the model should run. Once you've adjusted these settings as desired, click on "Train DLC model" to train the DeepLabCut model! Note that at the end, you may once again have to quit the GUI when you want to exit the model (by pressing Control-C).

## Command Line Interface method

If you want to have more control over the parameters of MesoNet's analysis, or simply feel more comfortable working with a bit of IPython, then we also offer a straightforward command line interface.

### Quick usage reference:
* Save brain images as outlined in [Preparation](#preparation)
```
activate [your DeepLabCut environment, e.g. DLC-GPU]
```
```
ipython
```
```
import mesonet
```
```
input_file = 'path/to/input/folder'
```
```
output_file = 'path/to/output/folder'
```
```
config_file = mesonet.config_project(input_file, output_file, 'train')
```
* OPTIONAL: inspect config file to change information for model training
```
mesonet.train_model(config_file)
```
* Use DeepLabCut to train a model with landmark locations on a dataset of brain images

### Complete guide:
1. If you haven't already done so, open your favourite command line application (e.g. Terminal on Mac or Linux, or Command Prompt on Windows) and activate the DeepLabCut environment for your computer by typing `activate` followed by the name of the DeepLabCut environment that you installed (based on [the instructions given here](https://github.com/AlexEMG/DeepLabCut/blob/master/conda-environments/README.md)). For example, you might type:
```
activate DLC-GPU
```
2. Type `ipython` to enter the IPython interpreter, then import the MesoNet package by typing `import mesonet`.
3. First, we need to define the folder containing your input brain images:
```
input_file = 'path/to/input/folder'
```
where path/to/input/folder is the folder containing your input images (make sure they're in the format discussed above in [Preparation](#preparation)). If you're on Windows, make sure to add an r before the first single quote (e.g. `r'C:\...'`).
4. Now, define the folder to which you'll save the output brain images:
```
output_file = 'path/to/input/folder'
```
5. MesoNet's command line interface works using configuration files that define - and allow you to customize - settings for each analysis. To generate a config file for your analysis, run:
```
config_file = mesonet.config_project(input_file, output_file, 'train')
```
The 'train' command indicates that this config file will be used to define the parameters for a new model. This step will generate a config file in the `output_file` directory (i.e. save directory) that you defined. You can open this file (`mesonet_train_config.yaml`) with any text editor; the details of its parameters can be found in the [Training config file](https://github.com/bf777/MesoNet/wiki/Config-File-Guide#training-config-file) section of the [Config File Guide](https://github.com/bf777/MesoNet/wiki/Config-File-Guide).

If you didn't type 'config_file =' before the command above, define the path to this config file by running:
```
config_file = 'path/to/config/file'
```
where `path/to/config/file` is the full path to the config file in your save directory.

6. To train a model based on your pairing of brain images and corresponding masks according to your selected options in the config file, run:
```
mesonet.train_model(config_file)
```
After running this step, you may wish to look at your save folder. It will now have output information about the model training process. The model itself, by default, is saved to the `models` folder of the MesoNet git repository, where it will be automatically detected and selectable as a model for use in your analyses.

7. Use DeepLabCut to train a model based on a dataset of brain images, which you can label with your desired number of landmarks for later use in MesoNet. You can find more details on how to train a DeepLabCut model [here](https://github.com/DeepLabCut/DeepLabCut/blob/master/docs/UseOverviewGuide.md).