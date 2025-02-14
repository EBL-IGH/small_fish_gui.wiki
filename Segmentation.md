*Segmentation is performed using the cellpose convolutional neural network published in Nature (**citation)**.* 

To improve performance user can retrain cellpose to fit its data. To segment cytoplasm auto-fluorescence from fish signal is sufficient most of the time.

# 1. How Small Fish uses Cellpose for segmentation

## 2D segmentation

***Segmentation in Small Fish is handled in 2D.*** 

Two masks, **nuclei** and **cytoplasm** are predicted using user selected cellpose model and expected size of object in pixel (a rough value will perform well). For 3D stacked images predictions are performed on Z-mean projection, for 2D images they are performed directly on the image.

Since [detection](https://github.com/2Echoes/small_fish_gui/wiki/Detection/) is performed in **3D**, segmentation will create a bias on measurements regarding classification of nuclear spots as well as distances to nucleus/cytoplasm borders. Depending on the measure sofatware implementation can either extend 2D masks uniformly along Z axis (classification of nuclear spots) or project spots in 2 dimensions (distance features). For details on how measurements are computed refer to [Measurements section](https://github.com/2Echoes/small_fish_gui/wiki/Measurement-&-Quantification).

### Details of interaction with cellpose

For nuclei segmentation only one image is passed to cellpose for prediction meaning that the cellpose native 'optional channel' that can be used to help prediction is left empty. When user computes as well the cytoplasm mask Small Fish will ***always*** pass the image used for nuclei segmentation as the 'optional channel' image for the cytoplasm prediction. Consequently ***when using a user trained model*** for cytoplasm prediction you will need to train the model ***with this optional channel being the nuclei image***.

Additionaly, it is worth mentioning that Small Fish will always attemp to segment nuclei whereas cytoplasm is optional thanks to the option 'segment only nuclei'. However if the user doesn't want to segment nuclei and wants to **use a cellpose model** that was trained to predict cytoplasm masks **without the nucleus channel** it is possible by passing the cytoplasm to the software as if it was the nuclei signal.

To pass both nuclei and cytoplasm images to the software you can use multi-channel images or open two images during segmentation process.

### 'Segment only nuclei' option

For users who would like to quantify activity in the nuclei without bothering achieving cytoplasm segmentation the *'segment only nuclei'* option can be used. In this case nuclei segmentation will be performed as mentionned above and resulting mask will be used both for the nuclei boundaries and the cell boundaries. By doing so all spots 

## 3D segmentation

Currently there is no implementation of 3D cell segmentation, however, cellpose has made recent improvements for 3D segmentation and we hope to include at least 3D segmentation for **nuclei** allowing to discriminate spots above or below nuclei from spots inside nuclei.

## Cytoplasm/Nuclei matching



## Cells filtering

# 2. Retrain a Cellpose model to use in Small Fish

# 3. How human editing in Napari works