# 1. Citations

Small Fish is based on published works that require citation :

***Cellpose2 cit:*** Pachitariu, M., Stringer, C. Cellpose 2.0: how to train your own model. Nat Methods 19, 1634–1641 (2022)

***BigFish cit:*** Imbert A, Ouyang W, Safieddine A, Coleno E, Zimmer C, Bertrand E, Walter T, Mueller F. FISH-quant v2: a scalable and modular tool for smFISH image analysis. RNA. 2022 Jun;28(6):786-795. doi: 10.1261/rna.079073.121. Epub 2022 Mar 28. PMID: 35347070; PMCID: PMC9074904.

# 2. Material&Methods example

## Example



## Additional informations on bias during analysis :

* During cell segmentation both cytoplasm and nucleus are segmented, though when a cytoplasm was found without nucleus or with more than one nuclei the cell was discarded.

* Any cell whose mask lies on the border of the field of view was considered incomplete and thus was discarded.

* Any spot detected outside of cell segmentations was discarded for cell quantification.

# 3. Putting code at the disposal of journal during publication

Journals should ask you to put with your publication the code you used to quantify your datasets in an immutable way so you can not alter post publication the quantification pipeline and other people can still reproduce your results. However Small Fish gui is an open source project that might keep evolving on github, so, to adress this issue, starting from **1.9.3** version (March 2025) permanent releases will be published on [zenodo](https://zenodo.org/) as it is broadly accepted by scientific journals for code publications and supports versioning.

To properly share your quantification, add a reference to Small Fish **DOI** link : https://doi.org/10.5281/zenodo.15124658, the parameters you used for quantifications (always available in the [result](Measurements-&-Quantification.md/#field-of-view-level)) file and tag along the version of the software you are using : available in __init__.py file.