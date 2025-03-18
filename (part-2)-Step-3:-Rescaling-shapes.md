At this step, we are going to adjust BBs shapes (homogenize them)   
and normalize dimensions to some (taken from electron microscopy) reference.  

Open in FIJI script editor [a3_rescaling.ijm](https://github.com/UU-cellbiology/extractBasalBodies/blob/main/part2_process_averages/a3_rescaling.ijm) macro and run it.   

The parameters dialog will appear:  

![parameters dialog](https://github.com/user-attachments/assets/84d61afd-eca7-4ee3-93cf-cf401cf9b5ea)   

A description of the parameters is provided below.  

The next dialog will prompt the selection of `all_data_folder`  
and the next dialog will allow you to select an output folder (the same as in [the previous steps](https://github.com/UU-cellbiology/extractBasalBodies/wiki/%28part-2%29-Step-1%3A-Segmenting-basal-body)).  

## input

As the input, this macro takes averaged volumes of all cells with all channels,    
and the `ZScale1`, `ZScale2`, `XScale`, `YScale` values from `summary_XYZ_scales.csv` file   
generated during [previous step](https://github.com/UU-cellbiology/extractBasalBodies/wiki/(part-2)-Step-2:-Segmentation-verification).   

## what happens 

