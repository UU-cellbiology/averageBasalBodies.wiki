For this step, make sure that you have [GNU Octave](https://octave.org/) on the PC and   
the [BigTrace plugin version >= 0.3.9](https://github.com/ekatrukha/BigTrace/wiki/How-to-install-plugin) is installed on your FIJI. 

## part 1, making BigTrace ROIs

At this stage we will use .csv files (tables with XYZ coordinates) from the previous step to create 3D ROIs for BigTrace plugin.

1. Open GNU Octave and in it, open **code**/_s2_csv_to_BigTrace_rois.m_ script (or just double click on this file, it should be automatically open in Octave). 
2. Press green "Run" button on top of the editor. If the "Change Directory..." message appears, press "Change directory".
3. "Select Directory open" dialog should appear. At this point choose _s1_detected_ subfolder of your **data** folder and click "Choose".
4. The script should run relatively fast and as a result, in the _s1_detected_ there would be a new folder _BT_rois_ with the new file _BB_ROIs_btrois.csv_ containing 3D ROIs. 
5. You can close Octave.

## part 2, extracting BB using BigTrace

1. Start Fiji. Run _Plugins -> BigTrace -> Open 3D Image_ command. In the dialog select the initial original z-stack file. Wait for the file to load and appear on the 3D canvas.
2. In the [Tracing](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracing) tab of BigTrace panel, click "Load ROIs" button. Navigate to and select previously made _BB_ROIs_btrois.csv_ file.  
3. Select "Clean load ROIs and groups" in the appearing dialog and wait for 3D ROIs to be loaded and displayed.  
4. In your **data** folder create a new folder with the name **_s2_extracted_**.
5. In BigTrace, switch to the [Measure](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure) panel.
6. Click the button with the "Settings" icon ![settings icon](https://katpyxa.info/software/BigTrace/icons/settings.png). In the settings dialog, make sure you have:
    * _Intensity Interpolation_ parameter set as _Linear_;
    * _ROI Shape interpolation_ parameter set as _Spline_;
    * _Smoothing window_ parameter value: 15 points;   

click "OK" and the dialog will be closed.

7. Press the button with "Straighten" icon ![straighten icon](https://katpyxa.info/software/BigTrace/icons/pipe.png).
8. In the new dialog, set the values of:
    * _Straighten_ to _All visible ROIs_;
    * _Curve thickness_ to _Use ROI settings_;
    * _Line becomes output axis_ to _Z_;
    * _Output_ to _save as TIF_;   

![Straignten](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/36a10d00-6d5c-480e-8fb3-c39319c2eb47)   
9. Click "OK" and select the **_s2_extracted_** folder.   
10. Wait for BigTrace to finish extracting ROIs, it may take some time (see the progress bar in the bottom of the BigTrace panel). You can close plugin in the end.   

## output 

A set of tif files should appear in the **_s2_extracted_** folder with names in the format of _ROINAME_straight.tif_.  
You can make XY XZ maximum intensity projections of these volumes using **code**/_generate_xy_xz_proj.ijm_ macro.  
Again, these files or max projections can be inspected individually or using [UnequalTiffsMontageConcatenate](https://github.com/ekatrukha/UnequalTiffsMontageConcatenate) plugin.   

Next step coming soon...
