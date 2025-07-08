Small Fish comes whith a batch mode allowing you to leave your computer process a batch of images on his own at the cost of interactivity with quantification(napari features). **Before** starting batch mode, place all your images with appropriate format, alone, in a folder. Also it is recommended to have quantified a few images to beforehand to fine tune your parameters.

# 1. Get started with batch mode
To begin utilizing batch mode click *Batch detection* in main menu.  
![Batch_mode_main_menu](./illustrations/Batch_mode_main.png)  

First click on the *Browse* button on top of the window and select your folder then click the *load* button situated next to the *Browse* button. A list of all files found in the folder will be displayed, when launching the analysis, Small Fish will process one by one all these image files. To ensure it will be able to run from start to finish without running in an issue you may click the *Check* button and a coherence check will be perfomed between your images (time consuming for large batch).  
![Batch_mode_sanity](./illustrations/Batch_mode_sanitycheck.png)  

Next step is to configure pipeline, all configuration are equivalent to classic use of Small Fish excepted for all options that use napari. Also note that to perform **segmentation** the option *Cell segmentation* must be ticked in the *Input* tab. Finally to access *Segmentation* and *Detection* parameters tabs the *Input* and *Map* tabs must be filled correctly.


# 2. Disabled functionalities during batch mode

# 3. Process visualization when using batch mode