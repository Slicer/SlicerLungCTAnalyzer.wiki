Checking the appropriate checkbox in LungCtSegmenter will use the Segment Editor´s "Local Threshold" effect (GrowCut segmentation effect) to produce a detailed airway segmentation.

![image](https://user-images.githubusercontent.com/18140094/169655581-9a6160b8-e61b-4eb3-aa86-c78bde152c21.png)

Select the detail level from the drop-down menu.

The airway segmentation can be further fine-tuned by altering the "Airway thresholds". In case of airway leaks: increase the upper threshold. In case of incomplete airways: decrease the upper threshold with care.

The airway segmentation and all changes to its parameters will only be visible after pressing "Apply". Best airway segmentation results are obtained by using high-resolution CTs and a slice thickness of 1 mm. CT volumes generated with soft tissue kernels (Br36) work better than lung kernels (Bl57). 