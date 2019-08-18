Below is a list of some issues that may arise while using MesoNet, and how to address them. If you experience other issues that are not addressed here, feel free to open an issue on the repository.

## Graphical User Interface (GUI)
1. Some of the buttons are greyed out! Why?
* The buttons for running the analysis are greyed out until you define an input folder containing the brain images, and a save folder to which you'll save your outputs.

2. When I selected my input folder, the screen remained blank!
* If this happens, make sure that you navigated to a folder which has your brain images directly inside it (i.e. not inside another folder in the folder you selected). Also, make sure that your brain images are numbered in the format 0.png, 1.png, 2.png, ... as MesoNet may not be able to correctly identify them otherwise.

3. When I clicked a button to run my analysis, the GUI seemed to freeze!
* This is a side effect of the way in which Python handles user interfaces; the interface should unlock as soon as your analysis is done.

4. When I could use the GUI again, it didn't show my segmented brain images!
* This is typically because MesoNet cannot find the output folder containing your segmented brain images. In this case, you can view the images manually by going to the save folder you defined and checking the `output_overlay` folder.

## Command Line Interface
1. When I run `mesonet.predict_dlc(config_file)`, it says that it can't find my config file!
* This may happen if you are running MesoNet from the top level of the MesoNet directory, and not `mesonet/mesonet` (causing MesoNet to be unable to find the config file for the DeepLabCut model located in the `dlc` folder). Try `cd mesonet` and then run `mesonet.predict_dlc(config_file)` again.

2.  When I run `mesonet.predict_dlc(config_file)`, it says that it can't find a mask!
* This may happen if you did not run `mesonet.predict_regions(config_file)` first - as a result, the masks defining the boundary of each brain image may not have been generated. Try running that command first before running `mesonet.predict_dlc(config_file)`.
