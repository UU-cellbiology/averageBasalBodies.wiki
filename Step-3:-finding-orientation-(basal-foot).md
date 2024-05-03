Again, for this step, make sure that the [Correlescence plugin version >= 0.0.7](https://github.com/UU-cellbiology/Correlescence/releases/) is installed on your FIJI.  

At this point it is assumed that [step 2](https://github.com/UU-cellbiology/extractBasalBodies/wiki/Step-2:-extracting-basal-bodies) was performed and data extracted from BigTrace sits in the **s2_extracted** subfolder inside the [general data folder](https://github.com/UU-cellbiology/extractBasalBodies/wiki/files-and-folders-structure).

1. Run **code/s3_find_orientation_batch_scale.ijm** macro, a following parameter dialog will appear:  
 
![macrostep3](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/1bb576df-031c-439f-9b2a-909819926784)
   - <i>Reference channel</i> = the number of the channel with total (panExM) stain;  
`(following three values could be the same as in step 1)`
   - <i>SD of the ring</i> = standard deviation of the Gaussian function, fitted to the cross-section of BB ring;
   - <i>Maximum diameter</i> = of BB ring in micrometers;
   - <i>Diameter step</i> = with which step/precision to determine a diameter of the ring (in micrometers);
   - <i>Rescale XY factor</i> = if you want to scale output image in XY;
   - <i>Rescale Z factor</i> = if you want to scale output along Z.

2. After clicking "OK", the folder chooser dialog will appear. Please select the top **data** folder, as described on [[files and folders structure]] page.  

**NB:** While this macro is running, it is a good idea to 'leave Fiji and PC alone', i.e. do not perform any other tasks, since it will break the execution of the macro.   
Sometimes some errors may appear in the _Console_ log window, they can be ignored, the data will be saved.  

## output 
   
In the **data** folder (specified in the last step), the macro will create '<i>s3_rotated</i>' subfolder.  
Inside this folder, there would be tiff volumes that are rotated in a way that the detected basal foot is pointing upwards.  
This data will be used for the next step.  
To create XY and XZ max projections of these files, you can run **code/generate_xy_xz_proj.ijm** macro.  

In addition to that, the macro will create a **detected** subfolder inside.
In this folder, for each file there is a 3-channel image, where:  
- channel 3 contains maximum intensity projection of the reference channel (NOT ROTATED!);
- channel 2 contains the line marking the detected position of the basal foot;
- channel 1 contains max intensity projection image enhanced using [tubeness](https://imagej.net/plugins/tubeness) filter.  

Here is an example of [UnequalTiffs](https://github.com/ekatrukha/UnequalTiffs/wiki#ut-montage) plugin "Montage" command for the illustration  
  
![step3_montage](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/cef8f452-a943-4fbd-a07e-f1a4ec1c58c6)  

Next step is Step 4: Averaging.



