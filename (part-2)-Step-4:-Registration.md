Now that all BB shapes are normalized,   
we are going to register all volumes to each other   
using the same procedure as in [part 1, step 4](https://github.com/UU-cellbiology/extractBasalBodies/wiki/(part-1)-Step-4:-averaging-BB-per-cell).   

Open in FIJI script editor [a4_average.ijm](https://github.com/UU-cellbiology/extractBasalBodies/blob/main/part2_process_averages/a4_average.ijm) macro.

It has [an optional part](https://github.com/UU-cellbiology/extractBasalBodies/blob/31b30574f1d443c302b1fbda6cd288e0170900d3/part2_process_averages/a4_average.ijm#L16) for the registration of non-rescaled volumes that can be commented out.   

The final average of averaged shape of NHS/total protein stain   
was fitted again to find XY coordinates of the centerline using [a4c_estimate_center.ijm](https://github.com/UU-cellbiology/averageBasalBodies/blob/main/part2_process_averages/a4c_estimate_center.ijm) macro.   
These coordinates are used in the part3 (quantification) workflow.  

## input

The input are volumes in the `a3_rescaling/rescaled` folder generated at the [previous step](https://github.com/UU-cellbiology/extractBasalBodies/wiki/%28part-2%29-Step-3%3A-Rescaling-shapes).   

## what happens  

The macro will run [AveragingND](https://github.com/ekatrukha/AveragingND) plugin,   
that will make an iterative registration of average template (see explanation [here](https://github.com/UU-cellbiology/extractBasalBodies/wiki/(part-1)-Step-4:-averaging-BB-per-cell#what-happens)).  
In this case, we are not so much interested in the final averaged volume,   
but rather in the final positioning/alignment of the volumes used for averaging.   
They are the final result of this workflow.   

## output  

The macro will create an `a4_averaged/rescaled_avrg/` subfolder in the output folder.   
The final average volume is stored there under the filename `final_avg_N.tif`,   
where N is the best iteration.   

The main output (registered/aligned volumes) is located  
in the `a4_averaged/rescaled_avrg/registered` folder.   

In case of extra averaging of non-scaled volumes,   
a similar output is saved to a new `a4_averaged/not_rescaled_avrg/` subfolder.
