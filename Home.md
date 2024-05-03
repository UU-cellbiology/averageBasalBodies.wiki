## Welcome to the extractBasalBodies wiki!

This repository contains a set of [Fiji](https://fiji.sc/) macros/[GNU Octave](https://octave.org/) scripts  
for [basal bodies](https://en.wikipedia.org/wiki/Basal_body) extraction from [expansion microscopy](https://en.wikipedia.org/wiki/Expansion_microscopy) images.

***

Here is the description of the workflow.

First, make sure that the [[required software and plugins]] are installed.

The initial data represents multi-channel volumetric images of basal bodies with ExM.  
The whole workflow is organized as a sequence of steps. 

Please, read about organization of [[files and folders structure]] 
of the workflow, it is **important**.


One channel is used as a reference alignment channel.  
Usually, it is [pan-ExM](https://www.nature.com/articles/s41467-020-17523-8) channel (whole protein NHS staining).  

### Workflow description
* [[Step 0: auto ROIs generation]]
* [[Step 1: detecting basal bodies (BB) in 3D]] 
* [[Step 2: extracting basal bodies]]
* [[Step 3: finding orientation (basal foot)]]


