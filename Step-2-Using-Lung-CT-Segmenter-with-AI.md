This page describes how to use the excellent external packages [lungmask](https://github.com/JoHof/lungmask), [MONAILabel](https://github.com/Project-MONAI/MONAILabel) or [TotalSegmentator](https://github.com/wasserth/totalsegmentator) from within Lung CT Segmenter.    
You will need a relatively strong computer with a medium to high end Nvidia GPU (RTX 1060 +, 6+ GB graphics memory) and CUDA enabled. Pytorch must be installed in 3D Slicer. Please refer to the [SlicerPytorch](https://github.com/fepegar/SlicerPyTorch) extension.
  
General remark: If nothing else apart from "use experimental AI" is selected, the segmentation will begin immediately after pressing the "Start" button. 


## lungmask

Using "lungmask" is relatively straightforward: 

Make sure you have installed Pytorch with 3D Slicer. There is an extension that can do that for you. 
Then load your lung CT in Slicer and run the Lung CT Segmenter. 
Select "experimental AI" and choose one of the "lungmask" options from the drop down box:

![image](https://user-images.githubusercontent.com/18140094/195989616-b58c0ef6-014f-4685-bf55-0800b1084e3c.png)

lungmask R231: right and left lung
lungmask LTRCLobes: lobe segmentation, model trained with LTRC dataset
lungmask LTRCLobes_R231: lobe segmentation, fusion
lungmask R231CovidWeb: right and lung segmentation trained with additional COVID data

Details see [here](https://github.com/JoHof/lungmask). The segmentations will take about 30 s to run. 
 
## MONAILabel

Will connect to a MONAILabel segmentation_lung server on http://127.0.0.1:8000/ and perform inference with the currently selected input volume.  

## TotalSegmentator

[TotalSegmentator](https://github.com/wasserth/TotalSegmentator) is a nnU-Net-based AI tool for the segmentation of 104 classes in CT images.

Using "TotalSegmenator" within 3D Slicer is now easy with the [TotalSegmentator 3D Slicer extension](https://github.com/lassoan/SlicerTotalSegmentator).
Please install and always update this extension beforehand. 

You can also run TotalSegmentator independently of 3D Slicer from the command line. 

Open a command shell and type:

(in case you had installed TotalSegmentator previously)
````
pip uninstall TotalSegmentator
```` 
then
````
pip install git+https://github.com/wasserth/TotalSegmentator.git
```` 

Windows users will have to apply a certain fix to modify their nnU-Net installation by replacing a line of code in a Python file (as of September 2022): 

File: 
C:\Users\yourname\AppData\Local\Packages\PythonSoftwareFoundation.Python.3.9_qbz5n2kfra8p0\LocalCache\local-packages\Python39\site-packages\nnunet\inference\predict.py

Change the line: 
````
from multiprocessing import Process, Queue
````
to
````
import sys
if 'win' in sys.platform:
    #fix for windows platform
    import pathos
    Process = pathos.helpers.mp.Process
    Queue = pathos.helpers.mp.Queue
else:
    from multiprocessing import Process, Queue
````
Then load your CT data in Slicer, call the Lung CT Segmenter extension and select "experimental AI" and "TotalSegmentator". 
Place one tracheal markup when instructed (not really needed for AI) and press "Apply". Be patient and watch Slicers´ 'Python Interactor' for progress or error messages. 


![image](https://user-images.githubusercontent.com/18140094/189738617-e30e329c-071c-48e7-b2aa-2db3efd55e79.png)


In addition, in the Lung CT Segmenter, all TotalSegmentator organ classes are converted to a reference segmentation with correctly named segments. 


![image](https://user-images.githubusercontent.com/18140094/189741709-35cd0a2f-0c13-413c-b2bc-bc1ed847746c.png)



Lung CT Segmenter will provide all TotalSegmenter classes in all CT volumes, they do not need to be lung CT. 
  





