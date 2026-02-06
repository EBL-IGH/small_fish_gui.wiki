[detection]: https://github.com/SmallFishGUI/small_fish_gui/wiki/Detection
[measures]: https://github.com/SmallFishGUI/small_fish_gui/wiki/Measurements-&-Quantification
[interface]: https://github.com/SmallFishGUI/small_fish_gui/wiki/User-interface
[segmentation]: https://github.com/SmallFishGUI/small_fish_gui/wiki/Segmentation
[installation]: https://github.com/SmallFishGUI/small_fish_gui/wiki/Installation

# Contents
1. [First analysis example](#1-first-analysis-example)  
2. [Analysis with cell segmentation](#2-analysis-with-cell-segmentation)  
3. [Analysis with foci/transcription sites (cluster detection)](#3-analysis-with-focitranscription-sites-cluster-detection)  
4. [Using several mono-channel images for segmentation](#4-using-several-mono-channel-images-for-segmentation)  
5. [Analysis without cytoplasm marker](#5-analysis-without-cytoplasm-marker)  

# 1. First analysis example

Let's get started with a simple single molecule detection ! To launch small fish type in a terminal in your small fish environnement `python -m small_fish_gui`. This will launch small fish main menu, let's start with a simple detection by clicking on ***Add detection***.  

![Main_menu](./illustrations/Ex1_menu.png)

First step in any analysis will be to open your microscopy image in small fish, in the menu below click the ***Browse*** button and select your image file.  
Then we have to help the software understands the axis it finds in the image, if your have several Z-stacks tick the ***3D stack*** box and if you have several channels tick the ***Multichannel stack*** box. For this first analysis we will leave out the additional pipeline arguments. For this example I'm using a 3D, multichannel image.

![Load_menu](./illustrations/Ex1_load_menu.png)

Small fish will then try to map the dimension axis in the right order, this usually works fine but in the case the shape presented on the top of the window (see below) click ***change mapping*** and fill in the boxes accordingly. Keep in mind that small fish is python based and the first axis is **0** not **1**. When satistfied with axis mapping, proceed with ***Ok*** button.  

![Mapping_menu](./illustrations/Ex1_mapping_menu.png)

This will take you the detection parameter menu with a few prefilled parameters.  
First you can take notice that parameters in green are optional. For spot detection 3 parameters are critical : **voxel size**, **spot size**, **threshold**. First the voxel size parameter is the size of a voxel (pixel) in **nanometers**, then spot size is the expected size of a single molecule in nanometers. For difraction limited spot I would recommend to set it between the voxel size and 1.5 x voxel size values. Finally, the threshold value can be optional in which case the software will try to infer a threshold, contrary to voxel size and spot size values which are parameters directly infered from the image caracteristic the threshold value is user dependent and correctly setting it will determine the quality of the measurements.  
For this example let's leave out the threshold setting and go with the automatic setting instead tick the ***Interactive threshold selector***.

![detection_parameter](./illustrations/Ex1_detection_parameters.png)

The interactive threshold option will open a [*Napari*][interface] interface before quantification in which you can try different threshold and spot sizes to fine tune your detection parameters.  
In this interface you can also access the *filtered image* on which the threshold is applied. The filter applied on the image depends on both the voxel size and the spot size we previously set, for more insigth on the detection algorithm, check the [detection section][detection].

![threshold_selection](./illustrations/Ex1_napari_threshold_selection.png)

When satisfied with your threshold simply close napari. Small fish will then prompt you to valide the curret set of parameters or to restart if you whish to try other parameters.  

After validating the parameters the quantification is performed and you will be taken back to main menu. To save you results simply click ***save results*** button and fill the prompt accordingly. Now let's have a look at the results :

![results](./illustrations/Ex1_results.png)

In this file, because we analyzed only 1 image, we find one line of measurement with information like number of single molecules, single to noise ration, **and all parameters that were used in this quantification**. To view the full scope of the measurements available in Small Fish have a look at the [Measurements section][measures]. Generally we are interested in **cell to cell measurements** which we can achieve by adding a step of *segmentation* to our analysis this will be the goal of our second example.

# 2. Analysis with cell segmentation

Let's proceed with an example of cell segmentation. There are two ways of achieving cell segmentation in Small Fish : with or without cytoplasm which means the software always expect to segment nuclei. Although if you don't have a nuclei marker, don't worry you can proceed anyway with your cytoplasm marker (or auto-fluorescence from cytoplasm) just consider that cytoplasm and nuclei are equivalent when setting parameters.  
To beging we click on ***Segment cells*** in the main menu.  

![main_menu](./illustrations/Main_menu.png)

As for the [first example](#1-first-analysis-example), this will take you to the open image menu, when your image is correctly loaded and mapped you will proceed to the segmentation parameters prompt.  

![segmentation_menu](./illustrations/Ex2_segmentation_menu.png)

Segmentation now uses cellpose 4.0 and its new model cpsam which is very performant at the cost of heavy computational time which is why I warmly recommend setting up a GPU as indicated in the [installation section][installation]. When the GPU is correctly set up you should read "GPU is currently ON" at the top of the window.  
Cpsam model can be used for both nuclei and cytoplasm and usually yields good results even without going through a model retraining on you dataset. Note that contrary to the warning issued by cellpose in terminal at launch, the diameter parameter is NOT depreciated and highly impacts segmentation results.  

For a first run you may try with all defaut parameters. Just make sure the channel for nuclei and cytoplasm are correctly set up and remember they start from 0 (ie. first channel is refered as 0).  
Finally, we tick ***Interactive segmentation*** before launching the segmentation, this will show a Napari interface in which we can see and correct cellpose segmentation (see below).  

![segmentation_napari](./illustrations/segmentation_napari_viewer.png)

For more information on how to use segmentation tools in Napari see section [User interface][interface].  
For more insight of how segmentation is handled see [Segmentation section][segmentation].  

When satisfied with your segmentation simply close napari, then you can either restart segmentation with different parameters or validate you segmentation. This will take you back to main menu and you should see in gree *segmentation in memory*.  

![main_menu_segm_ok](./illustrations/Main_menu_example.png)  

At this point you can click ***Add detection*** and proceed with spot detection as shown in [example above](#1-first-analysis-example). Afterwards you can save your results again with ***save results*** button and fill the prompt accordingly. This time an additional file named cell_results will be created and will contain all [measurements][measures] for individual cells.

# 3. Analysis with foci/transcription sites (cluster detection)


Still uncomfortable with how the interface works ? Check the [user interface section][interface].