Youtube video:

https://youtu.be/U9PUX-jLF0A

Run **Lung CT Segmenter** to create lung masks

*   Select the 'Lung CT Segmenter' extension. It can be found in 3D Slicer under the 'Chest Imaging Platform' category
*   Pick the input volume (required): Select a high resolution lung images series of the presently loaded DICOM CT data set

![](https://user-images.githubusercontent.com/18140094/102871725-0c01b900-443f-11eb-9f37-395f965804ae.png)

*   If you want to use the last markups you have created with LungCTSegmenter consider just pressing the "l" (L key, small letter) shortcut on the keyboard. This creates the necessary "R", "L", and "T" markups instantly with the ones you have used during your last "Lung CT Segmenter" session.
*   Otherwise: Press the "Start" button

![](https://user-images.githubusercontent.com/18140094/102871801-2a67b480-443f-11eb-8d74-abe5c9535c3f.png)

*   Follow the instructions on the screen, the manual procedures are simple and straightforward.
    *   Place three markers on the right lung, axial view (red slice)
    *   Place three markers on the right lung, coronal view
    *   Place three markers on the left lung axial view (red slice)
    *   Place three markers on the left lung, coronal view
    *   Place one marker on the trachea, axial view

![](https://user-images.githubusercontent.com/18140094/102872200-b4178200-443f-11eb-933a-d667decbb65b.png)

*   After placing the last mark (Trachea), watch temporary lung masks being created on the display
*   Place additional markers or delete from present ones if needed
*   If the temporary masks fit well, press "Apply" and produce permanent mask segmentations.

![](https://user-images.githubusercontent.com/18140094/102873015-d65dcf80-4440-11eb-98c9-ca5faaad3a2e.png)

*   In noisy or weak datasets you may want to adapt the volumetric threshold range (hidden in "Advanced").   
    If you get mask leakages please set the maximum value down to -400. Press "Update". 

![](https://user-images.githubusercontent.com/18140094/102873303-3fddde00-4441-11eb-8162-3dde95ca6b20.png)

A good mask result looks like this:

![](https://user-images.githubusercontent.com/18140094/102873714-c4306100-4441-11eb-9480-692275e672f6.png)