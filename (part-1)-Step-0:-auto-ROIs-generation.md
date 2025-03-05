For this step, make sure you installed [multi-template matching plugin](https://imagej.net/plugins/multi-template-matching#installation) (see the link, it also requires _IJ-OpenCV_ update site) for Fiji. 

1. Open your multi-channel z-stack in Fiji and duplicate only pan-ExM channel (make a new window). 
2. Select a z-slice where the majority of basal bodies cross-sections look like a donut.   
For example, this is a good slice:    
![good](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/5bcc5e02-7197-4d3e-a77a-4bc1faae9ea5)  
and this is a **bad** slice selection:   
![bad](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/9c3585ab-25df-4a46-8478-087d4ff69f21)  
3. Write down or memorize the slice number. Duplicate (create new image) with only that slice (called `single_slice.tif` here).   
4. On the slice, choose a most representative image of basal body donut, select it with rectangular ROI and extract it to the new image (duplicate). Let's rename this image to `single_donut.tif` for clarity.  
![template](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/5f514952-cb0f-4f0f-befa-078e7919cb84)
5. Run _Plugins -> Multi-Template-Matching -> Template Matching Image_ command. In the new dialog, specify:
     * _Template_ field should be `single_donut.tif` (or whatever you called it);
     * _Image_ field should be `single_slice.tif` (or whatever you called it);
     * _Matching method_ selection is not so important, we want approximate detection;
     * _Number of objects expected_ should be approximately equal to the number of basal bodies. You can iterate this process and try different values;
     * _Add ROI detected to ROI manager_ field should be checked.
![template_matching](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/efdd1132-a3cf-4ac5-9372-2457b2c433fb)  


6. In the end it should produce a set of rectangular ROIs detections added to the ROI manager.  
 
![template_matching_results](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/c61723b6-8b66-48ca-8f7d-9e8d14cf5367)  

7. At this point you can add/delete/edit ROIs of detected basal bodies.  
8. Run `s0_rename_ROIs_set_position.ijm` macro (in the [part1_cells_processing](https://github.com/UU-cellbiology/extractBasalBodies/tree/main/part1_cells_processing) folder). It will ask you to provide the slice number (from the step 2-3).
9. Now all ROIs' names in the ROI manager should be in the number format and positioned at the proper slice. Select all ROIs in ROI manager and save them on disk as zip file. We are going to use them in the next step.

Next is [[(part 1) Step 1: detecting basal bodies (BB) in 3D]] 




