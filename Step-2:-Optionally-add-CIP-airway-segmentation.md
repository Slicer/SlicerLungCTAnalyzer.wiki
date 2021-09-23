By checking "Airway segmentation (CIP)" in the LungCTSegmenter you can automatically segment the airways in the present chest CT.  
This functionality is currently implemented by a CLI call to the specialized module of the chest imaging platform (CIP).

![](https://user-images.githubusercontent.com/18140094/134484303-bdfdb17a-ce8a-4d56-b2aa-53d5fac0b523.PNG)

  
All the user has to do is to select the appropriate kernel mode from the dropdown menu:

*   "STANDARD": many airway details, but high risk for leaks, frequent need for postprocessing
*   "LUNG": fewer airway details and a normal risk of leaks
*   "B70f": least details but very leak-resistant

LungCTSegmenter with airway segmentation kernel mode "LUNG": 

![](https://user-images.githubusercontent.com/18140094/134484582-0b55542b-5206-4c98-8e8b-ad488febf571.png)