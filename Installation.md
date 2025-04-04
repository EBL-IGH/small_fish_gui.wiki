# 1. Pypi installation
If you don't have a python installation yet I would recommend the [miniconda distribution](https://docs.anaconda.com/free/miniconda/miniconda-other-installer-links/); but any distribution should work.

It is higly recommanded to create a specific [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) or [virtual](https://docs.python.org/3.6/library/venv.html) environnement to install small fish.

```bash
conda create -n small_fish python=3.8
conda activate small_fish
```
Then download the small_fish package : 
```bash
pip install small_fish_gui
```
<b> (Recommended) </b> Results visualisation is achieved through *Napari* which you can install with :

```
pip install napari[all]
```

You are ready to launch you first quantification. Check out this section made to help you [get starterd](./Get-started.md)!

# 2. Setting up your GPU for Cellpose

This instructions describe how I installed CUDA and GPU cellpose on the machines I tested, unfortunatly, drivers installations don't always run smoothly, if you run into any difficulties please have a look at the *GPU version (CUDA) on Windows or Linux* section of the [cellpose documentation](https://github.com/MouseLand/cellpose) for assistance.

First step is to check that your GPU is CUDA compatible which it should be if from the brand NVIIDA.
Then you need to install CUDA from the [NVIDIA archives](https://developer.nvidia.com/cuda-toolkit-archive), any 11.x version should work but I recommend the 11.8 version.

Finally we need to make some modifcation to your small fish environnement : 

Remove the CPU version of torch

```bash
pip uninstall torch
```
Then install pytorch and cudatoolkit :

```bash
conda install pytorch==1.12.0 cudatoolkit=11.3 -c pytorch
```
If the installation succeeded next time your run segmentation with small fish you should see the "GPU is ON" notice upon entering the segmentation parameters.
If you run into any problems I would recommend following the official cellpose instructions as mentionned above.