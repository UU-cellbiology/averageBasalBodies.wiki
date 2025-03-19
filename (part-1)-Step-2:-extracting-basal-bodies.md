For this step, make sure that you have the [BigTrace plugin version >= 0.5.1](https://github.com/ekatrukha/BigTrace/wiki/How-to-install-plugin) is installed on your FIJI. 

At this step, we will use .csv files (tables with XYZ coordinates) from the previous step   
to create 3D ROIs for BigTrace plugin and extract volumes around BBs.  
It is assumed they are located in the `s1_detected` subfolder of an arbitrary `proteinName1_proteinName2_decov_001` folder.

1. Open FIJI and run [s2_cvs_extract_BigTrace_rois.ijm](https://github.com/UU-cellbiology/extractBasalBodies/blob/main/part1_cells_processing/s2_cvs_extract_BigTrace_rois.ijm) macro and a parameter dialog will appear.  
![parameters dialog](https://github.com/user-attachments/assets/68bf0f00-0357-4a51-a8a2-7db399d89b0e)
* The first parameter is the pipe's [diameter of extraction](https://github.com/UU-cellbiology/extractBasalBodies/wiki/(part-1)-Processing-parameters#diameter-of-extraction-px) around the centerline of a BB in pixels.   
* The second parameter describes [a smoothing window size](https://github.com/ekatrukha/BigTrace/wiki/ROI-shape-interpolation#linetrace3d-roi) (in pixels), applied to the coordinates of the centerline. 

After clicking OK, a dialog with the choice of output storage folder will appear.  
Please select the corresponding `proteinName1_proteinName2_decov_001` folder with tif file and ROIs file, as described [here](https://github.com/UU-cellbiology/extractBasalBodies/wiki/Averaging-of-basal-bodies-per-cell#input-folder-structure).  

## output 

In the `proteinName1_proteinName2_decov_001` folder (specified in the last step), 
the macro will create `s2_extracted` subfolder.  
A set of tif files should appear in this subfolder with names in the format of `ROINAME_straight.tif`.   
Those are "straightened" versions of each BB.  
Notice, that the voxel size of these volumes **becomes isotropic**,   
i.e. Z-step is equal to XY pixel size.  
There is an extra `BT_rois` subfolder inside it with 3D ROIs in [BigTrace format](https://github.com/ekatrukha/BigTrace/wiki/File-format#saving-rois-in-bigtrace-format), used for extraction from the original tif volume.    

You can make XY XZ maximum intensity projections of these volumes using [generate_xy_xzyz_proj.ijm](https://github.com/UU-cellbiology/extractBasalBodies/blob/main/part1_cells_processing/generate_xy_xzyz_proj.ijm) macro.  

These files (or generated max projections) can be inspected individually or using [UnequalTiffs](https://github.com/ekatrukha/UnequalTiffs) plugin.   

Next step is [[(part 1) Step 3: finding orientation (basal foot)]]   

## what happens   

In the previous step we had XYZ centerline coordinates of all detected BBs.   
The macro converts each of them to the [linetrace](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d) 3D ROI of Bigtrace.  
And saves them in the corresponding [BigTrace format](https://github.com/ekatrukha/BigTrace/wiki/File-format#saving-rois-in-bigtrace-format).   
It looks like this:  
![centerline 3d illustration](https://github.com/user-attachments/assets/498cb05b-7f9e-4752-babd-b6a67414b0f2)

where the red lines represent detected centerlines.  
Using centerlines, it is possible to build a "pipe" around each of the BB,     
with a specified [diameter of extraction](https://github.com/UU-cellbiology/extractBasalBodies/wiki/(part-1)-Processing-parameters#diameter-of-extraction-px), as shown here:   
![pipe_movie2](https://github.com/user-attachments/assets/d00b5838-3d20-426d-9cda-11893a71d477)   

For that, we use the [rotation minimizing frame](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/Computation-of-rotation-minimizing-frames.pdf) algorithm.  

Once the pipe is constructed, it is possible to "straighten"   
volumetric intensity data inside it using the specific [BigTrace function](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#straighten).  
The details on geometry behind it and intensity interpolation are provided [here](https://github.com/ekatrukha/BigTrace/wiki/ROI-shape-interpolation#sampling-voxels-intensity-for-the-curve-like-rois). 

![unbend](https://github.com/user-attachments/assets/62b0d2b9-9e80-4b32-8b62-99c4e1e614f3)

