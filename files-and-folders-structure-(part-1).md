Each step of the workflow usually generates a set of individual volumes/tiff images of basal bodies,  
that are stored on the hard drive for reference.  

These volumes are automatically stored in a new subfolder with specific names.  
Usually, the next step/macro will ask you for the **data** folder and will look automatically  
for a subfolder with a specific name.   
Therefore it is recommended to make one **data** folder per input/analyzed file  
and store all intermediate steps there. 

It is expected that everything is organized in the following folder structure: 
```md
data_folder_file_001
├── code
│   ├── s1_extract_BB_BigTrace_single.ijm 
│   ├── s2_csv_to_BigTrace_rois.m
│   └── ...
├── s1_detected
│   ├── 001.tif
│   ├── 002.tif
│   └── ...
├── s2_extracted
│   ├── 001_straight.tif
│   ├── 002_straight.tif
│   └── ...
...
├── logs
│   ├── 20240226174319_log_s1_extract_BB_macro.txt
│   └── ...
├── Basal_body_Full_View_Volume_001.tif 
└── Initial_ROIS.zip

```

Also the **data** folder should contain **code** folder (copied from this repository),  
some macros will call for other macros and expect that 
they are in the **data**/**code** folder.   

Each macro will generate a log, stored in the **logs** folder for inspection/troubleshooting.