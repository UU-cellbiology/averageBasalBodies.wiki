The parameters dialog window for the batch processing looks like:    
  
![parameters dialog](https://github.com/user-attachments/assets/b7aedc5a-821d-40e4-9162-e3677565911d)  
These are the main parameters' values that were used in our publication.  
If you want to adjust them for your dataset, please read their description below. 

Additionally, there is a set of implicit "hardcoded" parameters in each macro,  
You can find them on the corresponding (steps) description pages.  


### SD of the ring (um)
represents standard deviation of the point spread function (PSF) of your microscope 
approximated with a Gaussian. It does not have to be super precise.     
A good estimation could be obtained by drawing a line ROI intersecting BB ring in a single plane,    
and build intensity profile (_Fiji->Analyze->Plot Profile_ or <kbd>Ctrl + K</kbd>).  
In the new plot window choose _Data->Add Fit->Fit Function:Gaussian_, see below.  
  
![fitting SD of the ring](https://github.com/user-attachments/assets/3024c5bb-850b-464e-8a8a-5cbd2c11852f)

Final fitting parameters will be displayed in the Log window, you need to take the value of the parameter **d**.
Notice, that it is provided in the scaled units (micrometers in this case).  
This parameter is used to calculate minimum diameter, when it is not possible to observe a hole in the simulated cross-section of a BB.  

### Maximum diameter (um)

This parameter estimates maximum possible diameter of BB cross-section ring.  
Again, it is provided in scaled units. 
It can be quickly estimated by inspecting the data and taking a bit higher value.   

### Diameter step (um)

During BB detection the macros will make a series of circles starting with max diameter and shrinking with this step.  
The circles images will be used to find position and diameter of BB ring cross-section at different planes.   
Smaller values of this parameter provide more precise detection at the expense of longer computational time.   
Again, it is provided in scaled units. 

### Extraction diameter coeff   
Since stained proteins could localize outside the BB ring, we need to decide how much area around the BB we should extract.  
From [detection stage](https://github.com/UU-cellbiology/averageBasalBodies/wiki/(part-1)-Step-1:-detecting-basal-bodies-(BB)-in-3D) we take information about maximum diameter for each BB.   
Then we take the maximum value of all of them and multiply by this coefficient   
and we get the "diameter of extraction", i.e. the final diameter of pipe around BB that is extracted.    
In the batch mode macro, the max of max diameter is estimated automatically,    
bu using the output of [s1b_statistics_BB_.ijm](https://github.com/UU-cellbiology/averageBasalBodies/blob/main/part1_cells_processing/s1b_statistics_BB_.ijm) macro.  
In older versions (0.0.2) it used to be a single **Diameter of extraction (px)** in pixels.   

### Rescale factors in XY and Z 

These factors allow scaling down pixels size of the volume in the specified axes (upscaling the data).
This will happen after BB detection, straightening, but before localization  
of the basal feet and rotation registration (and averaging).   
Upscaling should improve averaging, allowing more precise registration.   

### Averaging iterations N

This parameter represents the maximum number of iterations during consecutive averaging/registration.   
From our experience, on our data the value of 4 works pretty good, higher iterations do not improve the outcome.  
