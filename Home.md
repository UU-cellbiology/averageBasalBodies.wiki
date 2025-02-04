## Welcome to the extractBasalBodies wiki!

This repository contains a set of [Fiji](https://fiji.sc/) macros  
for extraction, averaging and normalization (rescaling) of [basal bodies](https://en.wikipedia.org/wiki/Basal_body) (BB)   
from [expansion microscopy](https://en.wikipedia.org/wiki/Expansion_microscopy) volumetric datasets.

***

This workflow corresponds to the published manuscript:  
_Name of the manuscript and link_

The raw input data is available here (_link to data_).

**NB:** First, make sure that the [[required software and plugins]] are installed.

### Input data
The input data represents multi-channel volumetric images 
of apical part of respiratory epithelia cells.  
They are stained for the "total protein" and proteins of interest  
and expanded using ExM.  
The [pan-ExM](https://www.nature.com/articles/s41467-020-17523-8) channel ("total protein" NHS staining) is used as a reference registration channel.   
It is assumed that all data has the same voxel size.   
Prior to analysis a deconvolution was performed.  

### Workflow parts

The whole workflow is split into three parts: 
1) [[Averaging of basal bodies per cell]];
2) Normalization (rescaling) of averages among cell; 
3) [[Quantification of proteins localizations]]. 


Please, read about organization of [[files and folders structure]] 
of the workflow, it is **important**. 


### Workflow description
* [[Step 0: auto ROIs generation]]
* [[Step 1: detecting basal bodies (BB) in 3D]] 
* [[Step 2: extracting basal bodies]]
* [[Step 3: finding orientation (basal foot)]]


