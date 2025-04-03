*Graphical interface is build on [Napari](https://github.com/Napari/napari) package and [FreeSimpleGUI](https://github.com/spyoungtech/FreeSimpleGui)

# 1. Main menu

Small fish provides a basic but easy to use graphical interface, when launching the software the main menu will be prompted.

![Main menu](./illustrations/Main_menu.png)

The results frame will give you a quick sumary of the quantifications you performed and let you know if a segmentation mask is already loaded in memory.

![Main menu example](./illustrations/Main_menu_example.png)

Here is quick overview of the button functionalities :

- Segment cells : Launch a new [segmentation](#4-segmentation)
- Add detection : Launch a new [detection](#5-detection)
- Compute colocalisation : Perform [co-localization](./Co‐localization.md) quantification with 2 selected acquisition (Ctrl+click in result frame to select)
- Batch detection : Open [batch mode](#6-batch-mode) interface
- Save results : Select a folder and save results in csv or xlsx
- Save segmentation : save segmentation loaded in memory as npy or npz file
- Load segmentation : loads previously saved segmentation, see [below](#load-masks-into-small-fish) to load segmentation masks from outside Small Fish
- Rename acquisition : Allow user to label an acquisition, useful to label data with cell treatment, cell line ...
- Delete acquisition : Delete selected acquisition in results (click or ctrl + click)
- Reset segmentation : Discard segmentation masks loaded in memory
- Reset all : Discard segmentation and all acquisitions

# 2. Load and image and map

During segmentation or detection you will be asked to load an image to analyse.

# 3. Napari

## Tips for Napari

## Known problem using Napari

# 4. Segmentation

## Napari interface

### Saving segmentation visuals

It is possible to save a png visual of segmentation by puting a folder and a name in *Segmentation plots* in segmentation settings.

![Save segmentation](./illustrations/Save_segmentation_visual.png)

After validation of cell segmentation, Small Fish will save png visuals aimed at inspecting or sharing segmentation performance. Two files will be available for both nuclear and cytoplasm signal : segmentation boundaries (left), or label map (right). On boundaries visuals nuclei boundaries are shown in blue and cytoplasm boundaries in red.

Segmentation boundaries             |  Label map
:-------------------------:|:-------------------------:
![Nuclear boundaries](./illustrations/nuclei%20boundaries.png)|![Nuclear label map](./illustrations/nuclei_label_map.png)
![Cytoplasm boundaries](./illustrations/cytoplasm_boundaries.png)|![Cytoplasm label map](./illustrations/cytoplasm_label_map.png)



### Load masks into Small Fish

This option allows the user to load previously segmented cells either with small fish or any other software given that they are saved in .npy (numpy format). Loading cytoplasm mask is optional but loading nucleus mask is optional. Remember that in case you have no nucleus marker but you want to perform cytoplasm segmentation you can load you cytoplasm mask as nucleus or as both nucleus and cytoplasm.

In case you want to load masks saved as .npz files make sure they is only one mask saved in the file as this format allows for multiple masks to be saved together.

# 5. Detection

## Adding removing spots

## Handling cluster in Napari

# 6. Batch mode