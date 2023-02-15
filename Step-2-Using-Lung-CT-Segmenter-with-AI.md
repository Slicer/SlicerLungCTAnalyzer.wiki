This page describes how to use the excellent external packages [lungmask](https://github.com/JoHof/lungmask), [MONAILabel](https://github.com/Project-MONAI/MONAILabel) or [TotalSegmentator](https://github.com/wasserth/totalsegmentator) from within Lung CT Segmenter.    
You will need a relatively strong computer with a medium to high end Nvidia GPU (RTX 1060 +, 6+ GB graphics memory) and CUDA enabled. Pytorch must be installed in 3D Slicer. Please refer to the [SlicerPytorch](https://github.com/fepegar/SlicerPyTorch) extension.
  
General remark: If nothing else apart from "use experimental AI" is selected, the segmentation will begin immediately after pressing the "Start" button. 


## lungmask

Using "lungmask" is relatively straightforward: 

Make sure you have installed Pytorch with 3D Slicer with [SlicerPytorch](https://github.com/fepegar/SlicerPyTorch). 
Then load your lung CT in Slicer and run the Lung CT Segmenter. 
Select "use AI" and choose one of the "lungmask" options from the drop down box:

![image](https://user-images.githubusercontent.com/18140094/195989616-b58c0ef6-014f-4685-bf55-0800b1084e3c.png)

lungmask R231: right and left lung
lungmask LTRCLobes: lobe segmentation, model trained with LTRC dataset
lungmask LTRCLobes_R231: lobe segmentation, fusion
lungmask R231CovidWeb: right and lung segmentation trained with additional COVID data

Details see [here](https://github.com/JoHof/lungmask). The segmentations will take about 30 s to run. 
 
## MONAILabel

In case a MONAILabel segmentation lung server is installed on the same computer and running, this option will establish a connection on http://127.0.0.1:8000/ and inference willö be performed using the currently selected input volume.  

## TotalSegmentator

[TotalSegmentator](https://github.com/wasserth/TotalSegmentator) is a nnU-Net-based AI tool for the segmentation of 104 classes in CT images.

Using "TotalSegmentator" within 3D Slicer is realized via the [TotalSegmentator 3D Slicer extension](https://github.com/lassoan/SlicerTotalSegmentator).
Please make sure the extension is installed and keep it updated.  

Load your CT data in Slicer, select the Lung CT Segmenter extension, "use AI" and one of the "TotalSegmentator" options. 
Press "Apply". Be patient, the process may take up to 5 minutes depending on the option selected.  


![image](https://user-images.githubusercontent.com/18140094/189738617-e30e329c-071c-48e7-b2aa-2db3efd55e79.png)

You can also run TotalSegmentator independently of 3D Slicer from the command line.
