# 1. Single molecule detection

*Spot detection is performed using the BigFish package (published work : *cite*).*

To detect single molecule a **LoG threshold** based algorithm is performed. Users can use **3 parameters** to impact spot detection : **threshold**, **threshold penalty**, and **spot_size**.

## Algorithm

Fluorescent single molecules appears on FISH images as bright, most often tiny, spots, the idea of this algorithm is to detection variation of intensity spread of the **spot_size** parameter distance. 

1. A gaussian blur is first applied, filtering out intensity variation due to noise.
2. Secondly, we use a Laplaccian (intensity second derivative) to detect intensity maxima and minima.
3. Thirdly a maximum filter finds local maxima according to the **spot_size**.
4. Automatic or user selected threshold is applied to select local maxima considered as single molecules.

For each single molecule pixel coordinates are passed down to the software as the single molecules positions.

*Note that it is only on the image resulting from the 3 filters that the threshold is applied meaning that the threshold value should NOT be based on original intensity values.*

This algorithm can have really good performance given that you are willing to use a user set threshold though regions with a high density of spot such as transcription site or foci may yield only one or two detected spot due to the maximal filter. To adress this issue a dense region deconvolution algorithm can be used, see section *3.* .

## Automatic threshold

An automatic threshold can be used to avoid user bias but the quality of this automatic threshold is *strongly* impacted by the quality of the signal to noise ration of your image. The automatic threshold will be used whenever the user leaves a blank in the threshold parameter.

To compute the automatic threshold the software will plot the number of single molecules detected versus the threshold used (see below). 

**TODO : ADD ELBOW CURVE IMAGES FOR NOISY AND CLEAN IMAGES**

Logically the curve is always decreasing and should hit a critical threshold where all background points are already filtered leading to an inflexion point. The automatic threshold is set by detecting the curve's inflexion point. This point can be more or less well defined depending on the quality of your signal and the presence of different spot population (**i.e.** : single molecules and clusters). In the case where the user wants to use automatic threshold but is not satisfied with the result the **threshold penalty** parameter can be used and will act as a multiplicator of the automatic threshold.

**TODO : Check if select inflexion points of lowest threshold or based on derivative value**

## Parameters

* **spot size** : Expected size of single molecule in **nanometers** (zyx). This parameter is used to compute Gaussian blur and maximal filter kernel sizes. For diffraction limited spots, the same value as the voxel size can be used. Note that it is possible to use a value lower than the voxel size but will make the algorithm much more sensible to noise, in case the the spot size is too low, the software will return an error.

* **threshold** : Threshold value used **AFTER** application of detection filters (see above). If not threshold is set (blank space) an automatic threshold will be set (see above).

* **threshold penalty** : Multiplicative factor applied only in case of using the automatic threshold. If blank set to 1.

* **LoG kernel size** : **TODO**

* **minimum distance** : **TODO**

# 2. Dense region deconvolution

If your image has dense bright regions the spot dection algorithm might yield an underestimated number of spots because of the size of the maximul filter (see [section 1](#1.-single-molecule-detection)). In such a case you can use this algorithm to compute a more accurate estimation of single molecule numbers in dense regions.

## Algorithm

## Parameters


# 3. Density-based clustering algorithm for cluster detection

# 4. Subpixel fitting

# 5. How Napari handles spot/cluster modification
--> link user interface page