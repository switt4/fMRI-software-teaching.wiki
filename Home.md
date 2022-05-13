Welcome to the fMRI-software-teaching wiki!

## Please read before proceeding
The teaching materials in this wiki are designed to help new researchers get experience running a single fMRI dataset through a number of popular fMRI processing toolboxes.  New researchers using these materials should not expect to become an expert in any of the toolboxes after working through the tutorials, however, they should gain a better comfort level interacting with the toolbox interfaces and how to perform the basic steps for fMRI data analysis.  While effort has been made to ensure that the tutorial materials demonstrate good practices for each toolbox, the author of these materials makes no guarantee that the teaching materials presented here represent best practices for each toolbox.

## Example dataset
All of the examples use the following OpenNeuro dataset: https://openneuro.org/datasets/ds000114/versions/1.0.1

For each toolbox, both the `test` and `retest` sessions of the `fingerfootlips` task are analyzed for a single subject.

## SPM12

### [Getting to know the GUI interface](https://github.com/switt4/fMRI-software-teaching/wiki/SPM12---Getting-to-know-the-GUI-interface)

### Preprocessing a single fMRI dataset
1. #### [Preparing the dataset](https://github.com/switt4/fMRI-software-teaching/wiki/SPM12---Preparing-the-dataset)
1. #### [Realignment (motion correction)](https://github.com/switt4/fMRI-software-teaching/wiki/Realignment-(motion-correction))
1. #### Coregistration to a structural scan
1. #### Segmentation
1. #### Normalization to standard space
1. #### Smoothing
1. #### Batch GUI - creating pipelines
1. #### Recap

### Running a first-level GLM
1. #### Creating the design file
1. #### Estimating the design file
1. #### Creating t-test contrasts
1. #### Recap