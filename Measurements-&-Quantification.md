*A lot of measurement implemented in Small Fish comes from the bigfish package (published work) for additional informations refer to the [github page](https://github.com/fish-quant/big-fish) of the bigfish package.*

# 1. Quantification

*In this section is explained how quantification is performed and in particular the different behaviours of the software when given cell segmentation or not.*

## Levels of quantification

In Small Fish quantification is organised on different levels : 

* [Field of view](#field-of-view-level) (fov level)
* [Cellular level](#cell-level) (cell level)
* [Single molecule level](#single-molecule-level) (spot level)
* [Co-localization level](#co-localization-level)

Each of this level can results in one (or two for co-localization) data file containing a different scale of information. As an example the field of view data file will contain one line of measurements for every field of view that were processed whereas the cell data file will contain one line of measurements for every cell that were computed. It is then possible to link cells to their belonging field of view using [unique identifiers](#unique-identifiers), in this case named **'acquisition_id'**.

Let's say we have computed **20 cells** in our field of. In the fov datafile they will be 1 line reading **acquisition_id = 1** but in the cell data file we will find **20 lines** all reading **acquisition_id = 1** but with a unique **cell_id**.

## Field of view level

The field of view level is **mandatory** it contains a variety of [measurements](#1-measurements-explanation) that were taken on the fov as a whole such as *total spot number*, *mean intensity* as well as all the parameters given to the software for quantification. At this level one line of measurement represents one image stack the quantification is saved in ***filename_quantification*** with unique identifier ***acquisition_id***.

It is important to understand that all measurements present in this level are never impacted by the segmentation given to the software and thus can be performed without segmentation at all. That is to say that the *total spot number* will give you the number of spot detected in the field of view independently of the fact they are found within segmentation masks or not.

Field of view level can generally be used for quantification of rna abundency, single molecule signal intensity, signal to noise ratio or to check what parameters were used.

## Cell level

The cell level is **optional** and requires **cell segmentation** to be performed it contains measurements on cells as individuals such as *cell size*, *single molecule number inside nucleus*, *single molecule number inside foci*... At this level one line of measurement represents one cell and the quantification is saved in ***filename_cell_quantification*** with unique identifier ***cell_id***.

Cell level quantification is the biggest part of Small Fish and and offer a large variety of measurements allowing user to quantify :

* nuclear single molecule abundancy
* cytoplasm single molecule abundancy
* spatial distribution of cytoplasmic spot respect to nuclei, membrane, protrusion...
* cell and nuclei size
* signal to noise ratio
* statics on signal in nuclei/cell
* single molecule polarization (PI)
* single molecule dispertion (DI)
* single molecule peripheral distribution (PDI)
* foci quantification

For cells the quantification **is restrained** to segmentation masks meaning that all spots, all clusters found outside of masks will be ignored and not refleted in cell measurements.

## Single molecule level

The spot level is **optional** and does not require cell segmentation it is computed when the user enables the **spot extraction** option during detection and gives a valid path for saving. It considered single molecules as individuals and measure for each of them their *intensity* as well to which cluster it belongs, to which cell it belongs and if it is a nuclear spot. Contrary to other data files the spot data file is saved during quantification as it allows the software to not keep in memory information on intensities of each spots of each field of view computed. 

This data file can become much more heavy since it contains **one line per spot detected**, it is saved as ***filename_spot_extraction*** with unique identifier ***spot_id***.

## Co-localization level

Co-localization with Small Fish allows the user to quantifiy spatial proximity between two population of spots detected in seperate acquisitions. As an example if I want to quantify my multichannel image stack containing two different fluroescent reporters in two distinct channels I can start by segmenting cells followed with two round of detection (1 per channel) resulting in two acquisitions. Co-localization measurement will then enable me to quantify, cell by cell, the number, or fraction of single molecule from channel 1 co-localizing with channel 2.

Any time co-localization is tested the measurement of co-localization is taken both ways since testing the co-localization of a population of single molecule A with another population B is different than testing the population B with A (see illustration bellow).

**INSERT ILLUSTRATION OF TWO WAYS OF COLOCALIZATION**

Co-localization is not actually a proper level to compute co-localization user needs to first perform at least 2 detection **with or without segmentation*. Then by selecting 2 acquisitions in [main menu](/User-interface.md) and launching co-localization a new measurement is performed. In the case when both selected acquisitions have cell level quantification a [cell to cell co-localization] measurement(#cell-to-cell-colocalization) is performed otherwise a [global co-localization](#global-colocalization) is performed.

### Global co-localization

Global co-localization is achieved when at least one tested acquisition **was not** computed on cell level this will restrain the quantification to yield only one co-colocalization measurement per couple of acquisition tested. While this can still give you hints or ideas about the behaviour of your system a cell to cell quantification will be statiscally relevant as it will give a better signification to your mean and standard deviation values.

When saving results an additional data file will be created namely ***filename_colocalisation*** containing measurements, acquisitions names and ids as well as the *colocalisation distance* used (see [Co-localization section](/Co‐localization.md)).

### Cell to cell co-localization

Cell to cell co-localization comes with a heavier data density which makes it a bit less comfortable to handle. First let's explain how cells are matched in the case of computing cell to cell co-localization with acquisition1 and acquisition2. Cells from acquisition1 and acquisition2 cannot be matched using their *cell_id* since it is unique therefore the *label* information is used which corresponds to the value of the segmentation mask in the cell. What is important to understand is that the software will **not be able to check** if you are performing the co-localization test between two acquisitions **segmented identically**. Needless to say if you perform co-localization measurement with field of views in different spaces or if segmentation was not performed identically the measurement will be falsed.

When cell to cell co-localization is computed an additional data file is created containing one line of measurements for each cell. **These cells cannot be linked to cell data file using *cell_id* since this identifier is unique for each acquisitions, instead user can use the informations from *acquisition couple* and *label* to link to cell level quantification. This data frame contains also the the *colocalisation distance* used (see [Co-localization section](/Co‐localization.md)).


## Unique identifiers

In this section you can find a graphical representation of the Small Fish database summing up identifiers across all levels.

# 2. Measurements

## 1. Measurements explanation

## 2. How to get the measurement you are looking for.