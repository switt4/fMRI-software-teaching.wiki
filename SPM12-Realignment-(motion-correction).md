SPM12 performs a two-pass realignment that realigns all of the EPI volumes to the first volume in the first pass and then to the mean volume in the second pass.  The estimation step calculates the six rigid-body alignment parameters for each EPI volume.  The reslice step applies the alignment parameters.

1. From the main menu window, select `Realign (Est & Res)`.  
[[https://github.com/switt4/fMRI-software-teaching/blob/main/images/spm12/SPM12-Realign-launch-1.png|width=800px]]

2. An SPM Batch window will launch.  The SPM Batch window has several key sub-parts.  The left-hand window shows the function or function(s) loaded into the Batch system.  The upper right-hand window shows the input and options for the function highlighted in the left-hand window.  The lower right-hand window is used to show and specify function option values.  Finally, the bottom-most window shows the documentation for the main function, as well as the documentation for any highlighted function option.  Any function option with an initial value of `<-X` must be specified by the user before running the function.

   For Realignment, the only option requiring user specification is the input Data.  Highlight `Data` in the upper right-hand window, and click on `New: Session` in the lower right-hand window.  For this teaching example, we will be focusing on analyzing one session (functional run) at a time, but there is the option to specify more than one session of data if desired.

[[https://github.com/switt4/fMRI-software-teaching/blob/main/images/spm12/SPM12-Realign-create-session-2a.png|width=800px]]

3. After clicking on `New: Session`, the upper-right hand window should show that there is now a `Session` under the `Data` option.  To specify the input data, highlight `Session` in the upper-right hand window and then click the `Specify...` button just below the lower-right hand window.

[[https://github.com/switt4/fMRI-software-teaching/blob/main/images/spm12/SPM12-Realign-create-session-2b.png|width=800px]]

4. Clicking the `Specify...` button will launch an SPM File Select Window.  There are a lot of different elements to the SPM File Select Window.  This tutorial will be covering the main functionality only.

   There are three main windows within the SPM File Select window.  The left-hand window is used to navigate within the directory/folder structure to locate the correct directory/folder containing the desired files.  The right-hand window displays a list of files in the current directory/folder specified in the left-hand window.  To select a file, click on the filename in the right-hand window.  The bottom-most window shows a list of files selected.  (SPM uses unix-style short-cuts for navigating among nested directories/folders, so `./` means the current directory/folder I'm in, and `../` means the directory/folder directly above the directory/folder I'm in.)

   In the upper portion of the SPM File Select window are a listing of the current directory/folder: `Dir`, a pull-down menu allowing you to navigate to any directory above the current directory: `Up`, and a pull-down menu allowing you to navigate to any folder previously accessed by the SPM File Select window: `Prev`.  These options are useful when data are located in a different location (e.g., another drive) from where the results are being saved.

   Finally, immediately below the right-hand file listing window are two small windows.  The upper one (default value: `.*`) allows you to specify a filename pattern for filtering a file list.  For example if you only want to limit the list of files shown in the upper right-hand window to only show those files beginning with the letter `r`, then you can type `^r` in this filtering window.  The `Reset` button immediately to the left of this filtering window will reset any filtering back to show all files.  Immediately below the filtering window is the 4D-to-3D file expansion window.  Historically, fMRI data was handled as a series of 3D files, one for each timepoint.  By default, SPM will only select the first 3D volume within a 4D file, so we need to tell SPM to expand the 4D file and show all of the 3D volumes.  In practice, this means replacing the default value of `1` with say `1:200` (or some integer value greater than the number of BOLD timepoints in our dataset).

   For the test dataset, navigate to the directory containing the `sub-01_ses-test_task-fingerfootlips_bold.nii` dataset.  This task has 184 timepoints, so specify `1:184` in the 4D-to-3D file expansion window and press `Return` on your keyboard.  The upper right-hand window should now list all 184 3D volumes for the `sub-01_ses-test_task-fingerfootlips_bold.nii` dataset.  Select all of the files.  Two easy options are to either right-click in the upper-right hand window and select `Select All Files`, or use the shift-click method to select all of the files listed in the upper right-hand window.

[[https://github.com/switt4/fMRI-software-teaching/blob/main/images/spm12/SPM12-Realign-select-data-3a.png|width=800px]]

5. Once you have selected all of the files from the upper right-hand window, make sure that the number shown after `Selected` above the bottom-most window matches the number of timepoints (also, make sure that the files are in numeric order by bold timepoint) and then click the `Done` button.

[[https://github.com/switt4/fMRI-software-teaching/blob/main/images/spm12/SPM12-Realign-select-data-3b.png|width=800px]]

6. After clicking `Done` in the SPM File Select window, it will automatically close and return you to the Batch window.  You should see that there are no additional options requiring user-input.  You can click the green 'Play' button near the upper left-hand side of the window to start the Realignment step.

[[https://github.com/switt4/fMRI-software-teaching/blob/main/images/spm12/SPM12-Realign-start-4.png|width=800px]]

7. Depending on the number of timepoints in your dataset, the Realignment step may finish quickly or take a bit longer.  Once the Realignment step has finished, graphs of the translational and rotational realignment parameters will be displayed in the Display window.

   Note that the y-axis scale of these graphs adapts to the magnitude of the realignment parameters being plotted.  This is a good time to examine the overall quality and magnitude of the head motion and make notes.

   If you look in the directory/folder with the original `sub-01_ses-test_task-fingerfootlips_bold.nii` dataset, you will now see a new dataset named, `rsub-01_ses-test_task-fingerfootlips_bold.nii`.  This new dataset contains the realigned data created by this SPM12 `Realign (Est & Res)` step.

[[https://github.com/switt4/fMRI-software-teaching/blob/main/images/spm12/SPM12-Realign-graph-5.png|width=800px]]


Congratulations, you have now completed your first preprocessing step in SPM12 :slightly_smiling_face:    

   
