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