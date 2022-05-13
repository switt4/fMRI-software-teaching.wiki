SPM12 does not natively read in or write out zipped nifti files (e.g., `image.nii.gz`).  Before proceeding with this SPM12 tutorial, it is important that you unzip the following files in the example OpenNeuro dataset.

1. `sub-01/ses-test/anat/sub-01_ses-test_T1w.nii.gz`
2. `sub-01/ses-test/func/sub-01_ses-test_task-fingerfootlips_bold.nii.gz`
3. `sub-01/ses-retest/anat/sub-01_ses-test_T1w.nii.gz`
4. `sub-01/ses-retest/func/sub-01_ses-test_task-fingerfootlips_bold.nii.gz`

If you are using your own sample dataset, please make sure that you have at least one high-resolution 3D T1-weighted image and at least one 4D functional task file unzipped.

You can either use a GUI-based file decompressor program, or the following command in a unix/linux terminal window: `gunzip <image>.nii.gz`.  (Where you would replace `<image>` with the actual nifiti image filename.)
