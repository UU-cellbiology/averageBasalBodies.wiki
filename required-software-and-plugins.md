
To run the whole workflow, first you need to install: 

* [Fiji](https://fiji.sc/)
* [GNU Octave](https://octave.org/)

## Fiji plugins

Macros and specific workflow steps require the following plugins to be installed: 

* [Correlescence](https://github.com/UU-cellbiology/Correlescence/wiki/How-to-install-plugin) >= version 0.0.7
* [BigTrace](https://github.com/ekatrukha/BigTrace) >= version 0.3.9
* [RegisterNDFFT](https://github.com/ekatrukha/RegisterNDFFT) >=0.0.4
* [UnequalTiffsMontageConcatenate](https://github.com/ekatrukha/UnequalTiffsMontageConcatenate/releases/tag/0.0.1) for inspection of tiff files

For the inspection of multiple generated TI

For the optional initial automatic ROIs detection at [[Step 0: auto ROIs generation]],  
we gonna need [multi-template matching plugin](https://imagej.net/plugins/multi-template-matching#installation) (see the link, it also requires IJ-OpenCV update site). 
