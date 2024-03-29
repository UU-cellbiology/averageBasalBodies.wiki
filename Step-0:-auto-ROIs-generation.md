For this step, make sure you installed [multi-template matching plugin](https://imagej.net/plugins/multi-template-matching) for Fiji. 

1. Open your multi-channel z-stack and duplicate only pan-ExM channel (make a new window). 
2. Select a z-slice where the majority of basal bodies cross-sections look like a donut.   
For example, this is a good slice:    
![good](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/5bcc5e02-7197-4d3e-a77a-4bc1faae9ea5)  
and this is a **bad** slice selection:   
![bad](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/9c3585ab-25df-4a46-8478-087d4ff69f21)  
3. Write down or memorize the slice number. Duplicate (create new image) with only that slice (called _single_slice.tif_ here).   
4. On the slice, choose a most representative image of basal body donut, select it with rectangular ROI and extract it to the new image (duplicate). Let's rename this image to _single_donut.tif_ for clarity.  
![template](https://github.com/UU-cellbiology/extractBasalBodies/assets/779131/5f514952-cb0f-4f0f-befa-078e7919cb84)


