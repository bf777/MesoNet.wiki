Ready to start using MesoNet? This is the place to begin!

**Note:** Before starting this tutorial, make sure you've installed MesoNet and its dependencies using the instructions found [here](https://github.com/bf777/MesoNet/blob/master/README.md).

MesoNet can be used in one of two ways:
* through a **graphical user interface (GUI)**, which doesn't require you to type any code. This method is useful if you have a set of brain images and you want to predict and export the brain regions from each image, and aren't interested in customizing various parameters such as the machine learning model parameters or the brain atlases used to make predictions.
* through a **command line interface (CLI)**, which requires you to type a minimal amount of code using IPython. This method is useful if you're using a Jupyter notebook, Colab environment, or another environment that doesn't easily support GUIs, or if you want to customize various parameters in the code.

Let's go through how you can use each method to predict and export brain regions:

## Preparation
For best results, make sure that all of your brain images are 512x512 and in .png format; you can resize multiple images at once using [ImageJ](https://imagej.nih.gov/ij/download.html) and its [Scale](https://imagejdocu.tudor.lu/gui/image/scale) function. Rename them so that they are sequentially named starting from 0 (e.g. 0.png, 1.png, 2.png, ...). Lastly, place all of your brain images in a single directory with no other images in it.

The GUI method is outlined right below; you can also [skip to the command line method](#command-line-interface-method) if you prefer to work in a coding environment.

***

## Graphical User Interface (GUI) method
1. If you haven't already done so, open your favourite command line application (e.g. Terminal on Mac or Linux, or Command Prompt on Windows) and activate the DeepLabCut environment for your computer by typing `activate` followed by the name of the DeepLabCut environment that you installed (based on [the instructions given here](https://github.com/AlexEMG/DeepLabCut/blob/master/conda-environments/README.md)).
2. Make sure you're in the top level of the `mesonet` folder in your command line, then type `cd mesonet`to enter the main MesoNet folder.
3. Type `gui.py` at the command line to start the GUI. You should see a screen like this:

![The screen that appears when you start MesoNet](https://github.com/bf777/MesoNet/blob/master/img/step1_new.PNG)

4. Next to "Input folder" at the top of the screen, click "Browse..." and select a folder containing your brain images, which should be in the format outlined above in the Preparation section. Don't be alarmed if nothing appears in the directory - if you have images matching these criteria in the directory, they will appear in the GUI!
5. Next to "Save folder" at the top of the screen, click "Browse..." and select (or create) an empty folder to which you want to save your analyses. After you've selected the folder, you should see a screen that looks like this:

![The screen that appears after selecting a save folder](https://github.com/bf777/MesoNet/blob/master/img/step2_new.PNG)

You can now use the arrow buttons at the bottom of the screen, or the left and right arrow keys on your keyboard, to browse through all of the images that MesoNet will analyze.

6. Now you can configure the settings on the right side of the screen:
* Leave the white box under "If using a U-net..." alone unless you have trained a machine learning model to segment your specific brain images (in that case, click on your model to use it for the analysis of the brain images).
* Leave "set segmentation threshold" alone unless the software's brain region predictions are poor, in which case you can change this parameter to adjust the size of each predicted brain region in the final output.
* Select "Save predicted regions as .mat files" if you want to export each brain region as a region of interest (ROI) as a MATLAB or Octave (.mat) file. Select this if you have a workflow that involves detecting activity in specific brain regions through MATLAB or Octave (e.g. overlaying an ROI on functional brain imaging to identify activity in a specific brain region).
* Select "Align using sensory map" *only* if you have images of functional activity in the brain, and a set of coordinates for peaks of functional activity overlaid on a brain atlas that corresponds to these images. This will allow you to use your functional activity data to potentially improve the quality of the brain region predictions. If you have such images, create a folder called "sensory" in the same directory as your input brain images, and put your sensory maps in this folder using the rules outlined in the [Preparation section]((#preparation) above.
* Select "Get boundaries of brain using U-net" to use our pre-trained U-net model to predict the outline of the brain in your brain image; this generates a grayscale mask with the brain in white and surrounding regions in black or gray. The GUI will look something like this:

![The screen that appears after running "Generate mask of brain using U-net"](https://github.com/bf777/MesoNet/blob/master/img/unet_mask_new.PNG)

* "Predict landmark locations" only predicts the locations of the bregma, lambda, and left and right sutures on your brain images (these are normally used as part of the analysis process in the above methods), and outputs them to a data file and plots them on your brain images.
* The main feature you'll probably want to use is "Predict brain regions using landmarks". Select this option to automatically predict brain regions in all of your brain images. If you ran "Get boundaries of brain using U-net" (i.e. you generated masks of the brain already), simply re-select your input brain images as in Step 4, then click this button to use the masks you've already created to analyze your brain images. If you didn't run that step, selecting "Predict brain regions using landmarks" will automatically generate these masks for you. After running this step (which may take a couple of minutes depending on your processor speed), the GUI will look something like this:

![The screen that appears after running "Predict brain regions using landmarks"](https://github.com/bf777/MesoNet/blob/master/img/output_new.PNG)

* The numerical labels on this brain image correspond to the order in which MesoNet identified the brain regions in your image. In general, brain regions in each image which have the same number are considered by MesoNet to be the same brain region. If you selected the "Save predicted regions as .mat files" checkbox, the numbers on those files also correspond to the brain regions you see here. 
* Leave "Predict brain regions directly using pretrained U-net model" alone unless you have a machine learning model (selected in the white box above) that you've trained to segment your specific brain images. If you do have such a model, click this button to predict the shape and location of each brain region in your brain image based on your model.

* You can browse through the segmented brain images using the left and right arrow buttons at the bottom of the screen, or the left and right arrow keys on your keyboard.

* You can also use MesoNet as a quick interface for evaluating animal behaviour using DeepLabCut. First, place the .yaml config file for your DeepLabCut pose estimation model in `dlc -> behavior` in the `mesonet` subfolder. Next, select a set of images that you'd like to analyse for a behavior in the Behavior Input folder at the top of the screen; select a folder to which you'd like to save these images using the Behavior Save folder; then click the "Predict animal movements" button on the right. Please note that this feature is experimental.

7. Congrats, you're done! You can now go to the save folder that you selected and find all of the data files and products of this analysis, including the images output by each step, the landmark predictions, and your .mat files (if you chose to generate them). In the save folder, you'll also find a file called 'mesonet_test_config.yaml'; this is a file containing all of the settings you defined for this analysis in the GUI, and you can use this config file in the command line method described below to extend your analysis in the command line.


***

## Command Line Interface method

If you want to have more control over the parameters of MesoNet's analysis, or simply feel more comfortable working with a bit of IPython, then we also offer a straightforward command line interface.

1. If you haven't already done so, open your favourite command line application (e.g. Terminal on Mac or Linux, or Command Prompt on Windows) and activate the DeepLabCut environment for your computer by typing `activate` followed by the name of the DeepLabCut environment that you installed (based on [the instructions given here](https://github.com/AlexEMG/DeepLabCut/blob/master/conda-environments/README.md)).
2. Make sure you're in the top level of the `mesonet` folder in your command line, then type `cd mesonet`to enter the main MesoNet folder.
3. Type `ipython` to enter the IPython interpreter, then import the MesoNet package by typing `import mesonet`.
4. First, we need to define the folder containing your input brain images:
```
input_file = 'path/to/input/folder'
```
where path/to/input/folder is the folder containing your input images (make sure they're in the format discussed above in [Preparation](#preparation)). If you're on Windows, make sure to add an r before the first single quote (e.g. `r'C:\...'`).
5. Now, define the folder to which you'll save the output brain images:
```
output_file = 'path/to/input/folder'
```
6. MesoNet's command line interface works using configuration files that define - and allow you to customize - settings for each analysis. To generate a config file for your analysis, run:
```
config_file = mesonet.config_project(input_file, output_file, 'test')
```
The 'test' command indicates that this config file will be used to apply an existing model to predict brain regions. We'll be adding the ability to train a new brain region segmentation model through this method soon! This step will generate a config file in the `output_file` directory (i.e. save directory) that you defined. You can open this file (`mesonet_test_config.yaml`) with any text editor; the details of its parameters can be found [here](https://github.com/bf777/MesoNet/wiki/Config-File-Guide).

If you didn't type 'config_file =' before the command above, define the path to this config file by running:
```
config_file = 'path/to/config/file'
```
where 'path/to/config/file' is the full path to the config file in your save directory.

7. The analysis itself runs in two steps. Firstly, to generate the masks of the brain's outline to be used in the second stage of the analysis, run:
```
mesonet.predict_regions(config_file)
```
After running this step, you may wish to look at your save folder. It will now have a couple of new folders, one of which is called `output_mask`. This folder contains the masks of the brain's outline.

8. Lastly, run:
```
mesonet.predict_dlc(config_file)
```
to generate the segmented brain regions! These will be saved in the `output_overlay` folder in your save folder.

### In brief:
* Save brain images as outlined in [Preparation](#preparation)
```
conda activate [your DeepLabCut environment, e.g. dlc-windowsGPU]
```
```
cd mesonet/mesonet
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
config_file = mesonet.config_project(input_file, output_file, 'test')
```
```
mesonet.predict_regions(config_file)
```
```
mesonet.predict_dlc(config_file)
```

* If you want to rerun or continue an existing analysis (e.g. continue an analysis you started in the GUI):
```
import mesonet
```
```
config_file = 'path/to/config/file'
```
```
mesonet.predict_regions(config_file)
```
```
mesonet.predict_dlc(config_file)
```




 