With small fish you can perform co-localization post quantification. To do so select two acquisitions in main menu (*Ctrl + click*) and click on **Compute colocalization**.  

# 1. Co-localization and co-localization distance
Numerous measurement of co-localization between two fluorescent channel use spatial correlation of intensities. In Small fish we take advantage of the dection on single molecules to count **co-localization events** as a mean of quantification allowing to quantify co-localization rates between mRNAs. A co-localization event is counted when two single molecules are found in the same pixel (*i.e : same coordinates*) however to allow for more flexibility in quantification a *co-localization range* can be defined. In this case a event is counted every time that a molecule is found at an euclidian distance inferior to *co-localization range*.

**Note** : Even with a segmentation performed in 2D, if detection was performed in 3D the euclidian distance used will be 3D.

Note that when counting co-localization events between a population of single molecule A with a population B you might not have the same count than when couting co-localization events of population B with population A (see illustration).  

![twoways_coloc_illut](./illustrations/colocalisation_illustration.png)

**Finally**, performing co-localization with small fish will add a new table when saving results which will depend of wether segmentation was performed or not.

# 2. When segmentation was not performed

When segmentation was not performed Small fish is not able to discriminate events between cell and a global count is returned. Furthermore, co-localization rate is computed as the number of co-localizing single molecules divided with the total number of single molecule which can yield very different results from computing co-localization rates per cell and looking at the mean of the resulting distribution. This is useful to have a glimpse at co-localization behaviour without bothering to do cell segmentation however for statiscally relevant arguments one should perform segmentation.

# 3. When segmentation was performed

When segmentation was performed, co-localization events and rates will be computed cell wise allowing to use cells as statistical units.

**Note** : If co-localization was computed both with and without segmentation in one instance of Small fish, saving results will yield 2 tables.