First, for this step, make sure that the [Correlescence plugin version >= 0.0.7](https://github.com/UU-cellbiology/Correlescence/releases/) is installed on your FIJI.


1) Start Fiji and open a tiff file with basal bodies in ImageJ. It is recommended to remove channels that are not going to be used. For now, BigTrace (required for the later stage) can work only with 3 channels maximum.
2) Draw ROIs (of any type, preferably rectangular) at basal bodies (BB) locations at corresponding slice position and add them to the ROI Manager. The center of the ROI should approximately overlap with the center of BB. It is recommended to save the whole list of ROIs from ROI Manager to a disk. Alternatively, you can generate them at [[(part 1) Step 0: auto ROIs generation]].   
![rois](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/76ad4f22-3dc3-450c-a246-62ba8143800f)   


3) Run [s1_detect_BB_BigTrace_single.ijm](https://github.com/UU-cellbiology/extractBasalBodies/blob/main/part1_cells_processing/s1_detect_BB_BigTrace_single.ijm) macro and a parameter dialog will appear. 
The parameters are [described here](https://github.com/UU-cellbiology/extractBasalBodies/wiki/(part-1)-Processing-parameters).  
Additional options are:  
   - If you select _"Extract stacks?"_, the macro will save corresponding detected BB volumes without straightening. It is not necessary for the next steps, but could be nice to examine sometimes;
   - Option _"Show detection (in overlay)"_ will add to the original image ROI circles at the detected BB positions. If you re-save the original image, these circles of detection will be stored (recommended).

After clicking OK, a dialog with the choice of output storage folder will appear. Please select the top **data** folder, as described on [[files and folders structure]] page.  

**NB:** While this macro is running, it is a good idea to 'leave Fiji and PC alone', i.e. do not perform any other tasks, since it will break the execution of the macro.   
Sometimes some errors may appear in the _Console_ log window, they can be ignored, the data will be saved.  

## output 
   
In the **data** folder (specified in the last step), the macro will create '<i>s1_detected</i>' subfolder,  
where it will store .csv files with coordinates of BB central axis in 3D, required for the next step.  
Filenames would be the same as ROIs names.  
  
It could be that for some ROIs BB were not detected, check the end of the corresponding generated log file (in _logs_ subfolder).   
If you selected to save extracted stacks or XY/XZ projections, they will appear in the same subfolder. They can be inspected individually or using [UnequalTiffs](https://github.com/ekatrukha/UnequalTiffs) plugin.   

If you opted for "_Show detection_", in the initial file circular ROIs should appear in overlay at places/depths of detection. If you re-save this file as tif, they will be stored.  
![detections](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/32b41f0d-8c2b-4a71-b3a3-498035b5de56)

Next is [[Step 2: extracting basal bodies]].
