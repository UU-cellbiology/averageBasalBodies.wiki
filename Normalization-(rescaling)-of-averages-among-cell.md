The second part of the workflow "normalizes" shapes of average BB volume images (per cell)  
built during the previous part.   

The reason is that per cell average BB images are distorted by   
slightly varying ExM factors and intracellular variability.   
To compare and overlay protein of interest stains from different cells,   
we'd need to adjust the shape and register reference "total protein stain" channel. 

The workflow consists of four steps (see links below).   
It is assumed that the data/folder structure is the same as the first part's [output](https://github.com/UU-cellbiology/extractBasalBodies/wiki/Averaging-of-basal-bodies-per-cell#output).   
There is a need for a manual correction after step 1, so it cannot   
be run in a "fully automated" manner.   

[[(part 2) Step 1: Segmenting basal body]]  
[[(part 2) Step 2: Segmentation verification]]  
[[(part 2) Step 3: Rescaling shapes]]  
[[(part 2) Step 4: Registration]]  
