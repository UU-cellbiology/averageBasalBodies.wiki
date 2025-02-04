This first part of the workflow calculates averages of basal bodies per volume (cell). 

For this part, we would need the contents of [part1_cells_processing](https://github.com/UU-cellbiology/extractBasalBodies/tree/main/part1_cells_processing) folder.  
Please download all macro files and store them in some folder on a hard drive.    
It consists of multiple macros that supposed to run one after another  
(their filenames have prefixes `s1_..`, `s2_...`, etc), performing a sequence of steps.  

There are two ways to run this part:
* batch processing of many folders (images) with all steps at once;  
* running individual steps (macros) at individual image files. 

We are going to start with 
# Batch processing
There is a special requirement on how the input data should be organized.  
### input folder structure
You need to make the following folder structure:  
```md
all_data_folder
├── proteinName1_proteinName2_decov_001
│   ├── CellStackAnyNameXYZ.tif
│   └── RoiSetAnyName.zip
├── proteinName1_proteinName2_decov_003
│   ├── CellStackAnyNameXYZ.tif
│   └── RoiSetAnyName.zip
├── proteinName3_decov_001
│   ├── CellStackAnyNameXYZ.tif
│   └── RoiSetAnyName.zip
...
``` 
* First of all, it is important that there are **no spaces** in all folder names and filenames.  
Please substitute them with underscores.
* The main `all_data_folder` (can have any name) should contain one folder per image (Z-stack).  
* Inside this folder should be only two files: 
   * TIF file with the multichannel Z-stack (any filename); 
   * ZIP file with the corresponding ROIs exported from FIJI (any filename, see more info below).   
* It is assumed that the reference "total protein" channel is always the last channel in the TIF file.   
* The TIF file itself can have 2, 3 or 4 channels. 
In case of 4 channels, channel 3 is going to be ignored. 
* The folder containing TIF and ROIs should have name in the format of
   * `proteinName1_proteinName2_decov_00N` for 2 protein stainings, corresponding to channels 1 and 2;
   * `proteinName3_decov_00N` for a single protein staining, corresponding to channels 1.
* so protein names should be written without gaps and separated by underscores.  
You need to add `_decov_00N` suffix in the end, where N could be any number.

**NB:** It is assumed that the TIF files have the same voxel size/calibration and it is specified in the properties   (_Fiji->Image->Properties..._)

## initial ROIs per file

For each Z-stack there should be a ZIP file containing multiple ROIs, exported from FIJI's ROI Manager.   
The ROI type could be circle or rectangle, with its center  
approximately aligning with a center of a basal body at the selected z-plane.  
It is important that the ROI is assigned to the specific z-plane.  
ROIs creation can be performed manually or using [[(part 1) Step 0: auto ROIs generation]] procedure (faster and preferrable).

## run batch processing
Drag and drop main `batch_many_folders_.ijm` macro to FIJI and press `Run` in the newly opened Script editor.  
This macro will execute all other macros in the folder in a proper order and generate final averages.   
First, a dialog with the analysis parameters should appear (see below).  
Next, a folder chooser dialog will prompt you to select the main `all_data_folder` location.  
Next, another folder chooser dialog will ask for the folder with code/macro (`part1_cells_processing`) 
location on the hard drive.   

Parameters dialog window looks like:    
  
![parameters dialog](https://github.com/user-attachments/assets/c21db036-b507-4f66-802c-4e39c194591f)  
These are parameters values that were used in our publication.  
If you want to adjust them for your dataset, please read [[Part 1 Batch Processing parameters]] page.  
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

### Diameter of extraction (px)   

**NB:** this parameter is specified in pixels (XY pixels).   
Since stained proteins could localize outside the BB ring, we need to decide, how much area around BB we should extract.  
This parameter specifies the diameter of the tube around the BB centerline, that is going to be extracted  
from the original volumetric data.   
So it is defined by the "furthest from the center" possible localization of proteins of interest.   
A rough initial estimate could be given by 2*maximum diameter / XY pixel size.  

### Rescale factors in XY and Z 

These factors allow scaling down pixels size of the volume in the specified axes (upscaling the data).
This will happen after BB detection, straightening, but before localization  
of the basal feet and rotation registration (and averaging).   
Upscaling should improve averaging, allowing more precise registration.   

### Averaging iterations N

This parameter represents the maximum number of iterations during consecutive averaging/registration.   
From our experience, on our data the value of 4 works pretty good, higher iterations do not improve the outcome.  

Once again, after the parameter dialog,  
a next "folder chooser" dialog will prompt you to select the main `all_data_folder` location.  
Next, another folder chooser dialog will ask for the folder with code/macro (`part1_cells_processing`) 
location on the hard drive. 


### Workflow description
* [[(part 1) Step 0: auto ROIs generation]]
* [[Step 1: detecting basal bodies (BB) in 3D]] 
* [[Step 2: extracting basal bodies]]
* [[Step 3: finding orientation (basal foot)]]