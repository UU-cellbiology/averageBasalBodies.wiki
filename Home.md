## Welcome to the averageBasalBodies wiki!

This repository contains a set of [Fiji](https://fiji.sc/) macros  
for extraction, averaging, normalization (rescaling), and quantification  
of [basal bodies](https://en.wikipedia.org/wiki/Basal_body) (BB) from [expansion microscopy](https://en.wikipedia.org/wiki/Expansion_microscopy) volumetric datasets.

***

This workflow corresponds to the manuscript:  
**"Microtubule organization and molecular architecture of ciliary basal bodies in multiciliated airway cells"**  
van Grinsven et al., _Current Biology_, 2026 [PubMed link](https://pubmed.ncbi.nlm.nih.gov/42019505/).  
The version used in the manuscript is [0.0.2](https://github.com/UU-cellbiology/averageBasalBodies/releases/tag/0.0.2)   
The paper's raw input data is available via [link](https://public.yoda.uu.nl/science/UU01/R1MHVT.html).
 
Higher version numbers contain bug fixes and optimizations.   
Please use the most recent one for your analysis. 


**NB:** First, make sure that the [[required software and plugins]] are installed.

### Input data
The input data represents multi-channel volumetric images of apical part of respiratory epithelia cells.  
They are stained for the "total protein" and proteins of interest and expanded using ExM.  
The [pan-ExM](https://www.nature.com/articles/s41467-020-17523-8) channel ("total protein" NHS staining) is used as a reference registration channel.   
It is assumed that all data has the same voxel size.   
For our data, prior to analysis, a deconvolution was performed (but it is optional).  

### Workflow

The whole workflow is split into three parts: 
1) [[Averaging of basal bodies per cell]]
2) [[Normalization (rescaling) of averages among cell]]
3) [[Quantification of proteins localizations]]

***
<img width="1030" height="545" alt="workflow" src="https://github.com/user-attachments/assets/120b3334-e241-4b14-99a8-08401f158009" />





