This page describes how to use ([lungmask](https://github.com/JoHof/lungmask) or TotalSegmentator for lung and lobe segmentation. 

lungmask

Using "lungmask" is relatively straightforward: 

Make sure you have installed Pytorch with 3D Slicer. There is an extension that can do that for you. 
Then load your lung CT in SLicer and run the Lung CT Segmenter. 
Select "experimental AI" and choose "lungsegmenter" from the drop down box:

![image](https://user-images.githubusercontent.com/18140094/189734994-6a4fb014-0670-4653-8e3c-8e70ced2eb8d.png)

Within 30 s you will see the lung lobe segmentation in the 3D view. 

Totalsegmentator

Using "TotalSegmenator" is a bit more complicated, processing will take 3-4 minutes but the results are very excellent. 104 organ classes will be segmented for you. Lobes are 
 


T