Youtube Video: 

https://youtu.be/JcgMnDhlknM

Step 3: Run **Lung CT Analyzer**

*   Select the 'Lung CT Analyzer' extension. It can be found in 3D Slicer under the 'Chest Imaging Platform' category
*   Pick the input volume (required): Select a high resolution lung images series of the presently loaded DICOM CT data set

![](https://user-images.githubusercontent.com/18140094/102874526-d8289280-4442-11eb-8cf3-5209172bf4d1.png)

*   Pick the 'Right lung mask' segmentation (required)
*   Pick the 'Left lung mask' segmentation (required)

![](https://user-images.githubusercontent.com/18140094/102874651-073f0400-4443-11eb-9e04-5c9bf21b92f8.png)

*   Adjust the thresholds for areas of interest, if needed. Most CT's should work with the default thresholds.

![](https://user-images.githubusercontent.com/18140094/102875001-83d1e280-4443-11eb-8e8a-4c8683a63ecb.png)

*   Press 'Compute results'

![](https://user-images.githubusercontent.com/18140094/102875240-db704e00-4443-11eb-8154-380dc782c227.png)

*   Press "Show COVID-19 results table" to display an extended results table with COVID-Q
*   Press "Create PDF report" to produce one if needed.

![](https://user-images.githubusercontent.com/18140094/102875680-67827580-4444-11eb-9a9a-a4e84d3f285d.png)

*   Press "Show/hide final segments in 2D" to check the correctness of segments.
*   Press "Show final segments in 3D" to receive a spacial reconstruction of the final segments. Be patient - this procedure will take some minutes to complete.

![](https://user-images.githubusercontent.com/18140094/102876609-b8df3480-4445-11eb-9d7a-f58ed09a6861.png)