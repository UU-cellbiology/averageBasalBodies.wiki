This first part of the workflow calculates    
averages of basal bodies per volume (cell). 

For this part, we would need the contents of part1_cells_processing folder.  
It consists of multiple macros that supposed to run one after another  
(their filenames have prefixes `s1_..`, `s2...`, etc), performing a sequence of steps.  

There are two ways to run this part:
* batch processing of many folders with all steps at once;  
* running individual steps (macros) at individual image files. 

We are going to start with 
## Batch processing

Drag and drop main `batch_many_folders_.ijm` macro to FIJI and press  
`Run` in the newly opened Script editor.  
This macro will execute all other macros in the folder   
in a proper order and generate final averages.  


Please, read about organization of [[files and folders structure]] 
of the workflow, it is **important**. 


### Workflow description
* [[Step 0: auto ROIs generation]]
* [[Step 1: detecting basal bodies (BB) in 3D]] 
* [[Step 2: extracting basal bodies]]
* [[Step 3: finding orientation (basal foot)]]