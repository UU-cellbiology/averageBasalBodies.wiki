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

## what happens

First, macro takes only total protein stain channel z-stack  
and builds its XY maximum projection (image below, left).   
To get rig of background and enhance lines, we apply [tubeness filter](https://imagej.net/plugins/tubeness) (FIJI)   
with the sigma equal to the [XY SD of the PSF](https://github.com/UU-cellbiology/extractBasalBodies/wiki/(part-1)-Processing-parameters#sd-of-the-ring-um) (image below, right).   
![xy max proj and tubeness filtered](https://github.com/user-attachments/assets/6c8f5a04-1968-4960-b6f5-9f80d1eba402)   
Next, we determine the center and diameter of the ring   
using [the same procedure](https://github.com/UU-cellbiology/extractBasalBodies/wiki/(part-1)-Step-1:-detecting-basal-bodies-(BB)-in-3D#what-happens) as in step 1.   
Then we create a template of radial line segments with an angle step of 1 degree.  
They emanate from the center with a starting point outside of the ring image,   
spanning outwards for half the ring diameter (image below, top middle panel).  
It is a way to simulate the appearance of basal feet.    
We calculate the maximum of the normalized cross-correlation (NCC) between the images  
of line segments and tubeness filtered ring image, excluding any spatial shift (bottom panel).   

![basal feet determintation](https://github.com/user-attachments/assets/9103bd7a-3347-4f9a-ba02-750c34b2aeec)   
This gives us the angle of basal feet.   
The volumes are rescaled by provided factors and rotated in a way,  
so the basal feet points upwards.  

 
  
