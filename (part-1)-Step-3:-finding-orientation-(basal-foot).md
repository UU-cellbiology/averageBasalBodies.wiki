Again, for this step, make sure that the [Correlescence plugin version >= 0.0.7](https://github.com/UU-cellbiology/Correlescence/releases/) is installed on your FIJI.  

At this point it is assumed that [step 2](https://github.com/UU-cellbiology/extractBasalBodies/wiki/Step-2:-extracting-basal-bodies) was performed and data extracted from BigTrace sits in the `s2_extracted` subfolder inside one `proteinName1_proteinName2_decov_001` folder.

Open FIJI and run [s3_find_orientation_batch_scale.ijm](https://github.com/UU-cellbiology/extractBasalBodies/blob/main/part1_cells_processing/s3_find_orientation_batch_scale.ijm) macro. The window with parameter choices is going to appear, where all but one parameter are described [here](https://github.com/UU-cellbiology/extractBasalBodies/wiki/(part-1)-Processing-parameters). The one extra parameter that needs to be specified is <i>Reference channel</i> = the number of the channel with total protein (panExM) stain;  

After clicking OK, a dialog with the choice of output storage folder will appear.  
Please select the corresponding `proteinName1_proteinName2_decov_001` folder with tif file and ROIs file, as described [here](https://github.com/UU-cellbiology/extractBasalBodies/wiki/Averaging-of-basal-bodies-per-cell#input-folder-structure).  

**NB:** While this macro is running, it is a good idea to 'leave Fiji and PC alone', i.e. do not perform any other tasks, since it will break the execution of the macro.   
Sometimes some errors may appear in the _Console_ log window, they can be ignored, the data will be saved.  

## output 
   
In the folder specified in the last step, the macro will create a new `s3_rotated_XY[scale]_Z[scale]` subfolder.  
(if XY or Z scales are equal to 1, these suffixes will be omitted)      
Inside this subfolder, there would be tiff volumes that are rotated in a way that the detected basal foot is pointing upwards.  
This data will be used for the next step.  
To create XY and XZ max projections of these files, you can run [generate_xy_xzyz_proj.ijm](https://github.com/UU-cellbiology/extractBasalBodies/blob/main/part1_cells_processing/generate_xy_xzyz_proj.ijm) macro.  

In addition to that, the macro will create a `detected` subfolder inside.    
 
In this folder, for each file there is a 3-channel image, where:  
- channel 3 contains maximum intensity projection of the reference channel (NOT ROTATED!);
- channel 2 contains the line marking the detected position of the basal foot;
- channel 1 contains max intensity projection image enhanced using [tubeness](https://imagej.net/plugins/tubeness) filter.  

Here is an example of [UnequalTiffs](https://github.com/ekatrukha/UnequalTiffs/wiki#ut-montage) plugin "Montage" command for the illustration  
  
![step3_montage](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/cef8f452-a943-4fbd-a07e-f1a4ec1c58c6)  

The next step is [[(part 1) Step 4: averaging BB per cell]].


