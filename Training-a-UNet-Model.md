Ready to train your own MesoNet model to identify brain regions? Start here!

**Note**: Before starting this tutorial, make sure you've installed MesoNet and its dependencies using the instructions found [here](https://github.com/bf777/MesoNet/blob/master/README.md).

As with the testing interface, MesoNet can be used in one of two ways:
* through a **graphical user interface (GUI)**, which doesn't require you to type any code. This method is useful if you have a set of brain images and you want to paint in the cortex region using a graphical interface, and aren't interested in customizing various parameters such as the machine learning model parameters.
* through a **command line interface (CLI)**, which requires you to type a minimal amount of code using IPython. This method is useful if you're using a Jupyter notebook, Colab environment, or another environment that doesn't easily support GUIs, or if you want to customize various parameters in the code. This option is also useful if you already have a set of binary masks paired with the brain images (e.g. created in another image editing app).

Let's go through how you can use each method to train a model to automatically segment a cortical image by region.

## Basic procedure
### U-Net
The U-Net model will locate the edges of the cortex visible in the brain image. As such, in order to train this model, you will need to pair each input brain image with a drawing where the cortex is white and everything outside the cortex is black. Our GUI provides you with an interface to create and save these drawings alongside the original input brain images.
### DeepLabCut
The DeepLabCut model will locate four common anatomical landmarks (left and right cortical sutures, bregma, and lambda) based on your labelling these landmarks in a set of brain images. Our GUI helps you prepare the DeepLabCut project, guides you into DeepLabCut's labelling GUI, and trains the DeepLabCut model based on these labels.

## Preparation
For best results, make sure that all of your brain images are 512x512 and in .png format; you can resize multiple images at once using [ImageJ](https://imagej.nih.gov/ij/download.html) and its [Scale](https://imagejdocu.tudor.lu/gui/image/scale) function. Rename them so that they are sequentially named starting from 0 (e.g. 0.png, 1.png, 2.png, ...). (If you haven't resized your images, MesoNet will resize them to 512x512 for you). Lastly, place all of your brain images in a single directory with no other images in it.

The GUI method is outlined right below; you can also [skip to the command line method](#command-line-interface-method) if you prefer to work in a coding environment.

***

## Graphical User Interface (GUI) method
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

9. Give your model a name by typing it in the box next to "Model name"; make sure the model name ends with `.hdf5`. Click on "Train U-net model" to train the U-net model. Note that at the end of training, you may need to exit the GUI. In that case, simply re-enter IPython and type:
```
import mesonet
mesonet.gui_start('train')
```
before filling in the input, save, log, and DLC folders. You do not need to re-create the masks, as they've already been saved.

10. Congratulations, you've created your U-net model! Now it is time to label the anatomical landmarks on the brain for processing in DeepLabCut (DLC). Type a label for the model in the box next to "Task", and type the labeler's name next to "Name". Then, click "Generate DLC config file" to generate a new folder where the DLC computations will take place (this folder will be located at the path specified in the "DLC Folder" box). The folder will be labelled in the format `Task-Labeler-YYYY-MM-DD` (e.g. `MesoNet-Labeler-2020-04-29`).

11. Click "Label brain images with landmarks" to be taken to DeepLabCut's interface for labelling the anatomical landmarks. Note that you may have to type "yes" in the command line after you click this button. You can find instructions on how to use this interface from the DeepLabCut developers [here](https://github.com/AlexEMG/DeepLabCut/blob/master/docs/functionDetails.md#d-label-frames).

12. Once you've finished labelling the images, check the parameters under "Display iters", "Save iters", and "Max iters". These numbers define how often DeepLabCut will print out the results of the model, at what frequency it should save the model (e.g. every 1000 iterations), and (in newer versions of DLC) the maximum number of iterations for which the model should run. Once you've adjusted these settings as desired, click on "Train DLC model" to train the DeepLabCut model! Note that at the end, you may once again have to quit the GUI when you want to exit the model (by pressing Control-C).