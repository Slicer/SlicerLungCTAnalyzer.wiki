Use Lung CT Segmenter's batch processing function to initiate easy sequential lung segmentation with a few mouseclicks and the following workflow:

* Check "use AI" and select an appropriate AI engine
* Uncheck "Airway segmentation", as it would need manual input
* Select the input folder
* Select the output folder
* Enable "Testmode" if required
* Disable "Testmode" if all subfolders of the input directory should be processed (this may take a long time)
* Select "Input is NIFTI" if required. In this case, NIFTI output will be generated. 
* Press "Batch process"
  

![image](https://user-images.githubusercontent.com/18140094/222661020-cff34fb9-0074-4149-88b4-56d58cd6fbad.png)


The structure of the input folder should contain one immediate subdirectory for each dataset. 
In each subdirectory, either a "CT.nrrd" file or a "ct.nii.gz" file must be present. CT input files that are placed into the input folder directly (without subdirectories) will be ignored. 
 
![image](https://user-images.githubusercontent.com/18140094/222660507-8b6c577c-2af5-4b97-8c05-1c1dc6963b7e.png)

The structure of the input folder will be mirrored to the output folder during processing. 

The content of an output subfolder of the output folder could look like this ("Input is NIFTI" was checked): 

![image](https://user-images.githubusercontent.com/18140094/222664912-867fd645-cec2-4dc0-80fe-66095adf2343.png)

