# **Installation**

1. Start [ImageJ2](https://imagej.nih.gov/ij/?)/[FIJI](https://fiji.sc/) [1-3]
2. Start the ImageJ Updater [Help>Update...]
3. Click on _Manage update sites_
4. Click on _Add update site_ (see Figure 1)
5. A _New_ row is to be created at the bottom of the update sites list
6. Type **NeuroMol Lab** in the _Name_ column
7. Type **http://sites.imagej.net/Paucabar/** in the _URL_ column

> Please note that the _G-ratio_ plugin **requires** the _ilastik_ and _Morphology_ plugins. If you already have the plugins installed you can skip this step. Otherwise the process will stop to indicate the missing plugins and how to install them. To prevent the macro from stopping you can add the update sites of the plugins according to the instructions below:
> 
> * Check the _ilastik_ update site
> * Check the _Morphology_ update site

8. _Close_ the _Manage update sites_ window
9. _Apply changes_
10. Restart ImageJ2/FIJI
11. Check if _G-ratio_ appears now in the _Plugins_ dropdown menu (note that the plugins from the update sites are placed at the bottom of the dropdown menu)

![Snag_29e5797f](https://user-images.githubusercontent.com/39589980/58595799-27f8a500-8272-11e9-8c32-1c72b591c702.png)

**Figure 1.** _Manage update sites_ window. An update site is a web space used by the _ImageJ Updater_ which enables users to share their macros, scripts and plugins. By adding an update site the macros, scripts and plugins maintained there will be installed and updated just like core ImageJ plugins.

# **Format transformation (optional)**
**Supported File Formats**

Ilastik supports the following image formats:
* Hierarchical Data Format 5 (h5, hdf5, ilp)
* Microsoft Windows bitmap image file (bmp)
* OpenEXR high dynamic range image format (exr)
* CompuServe graphics interchange format; 8-bit color (gif)
* Joint Photographic Experts Group JFIF format; compressed 24-bit color (jpeg or jpg)
* Tagged Image File Format (tif or tiff)
* SUN Rasterfile (ras)
* Portable Network Graphic (png)
* Portable bitmap format (black and white) (pbm)
* Portable graymap format (gray scale) (pgm)
* Portable pixmap format (color) (ppm)
* Portable anymap (pnm)
* Radiance RGBE high dynamic range image format (hdr)
* Khoros Visualization image file (xv)
* NumPy binary array files (npy)

Therefore if the format of your image dataset is not one of those supported by Ilastik you will have to perform this additional step with [ImageJ2](https://imagej.nih.gov/ij/?)/[FIJI](https://fiji.sc/). The aim here is to convert the entire image dataset into **tif** files with a bit depth of **8-bit**. In order to preserve the original data the new files are saved in a new folder (from now on the **work folder**). Please skip this step if the image format of your dataset is already one of those supported by Ilastil.

1. Start the _Format transformation_ (Plugins>NeuroMol Lab>G-ratio>Format transformation)
2. A dialog window is to pop-up
3. Browse the **directory** containing the image dataset to be transformed
4. Type the **extension** of the files to be transformed. Files with a different extension will be ignored
5. Type a **postfix** (the **work folder** is to be named after the original folder adding the postfix separated by an underscore)
6. _OK_
7. Wait until the macro is done (it may take a few seconds)
8. Find the **work folder** in the parent directory of the original folder

# **Pixel classification (provided training)**
**Download**
1. Access the [g-ratio-provided-training-](https://github.com/paucabar/g-ratio-provided-training-) repository on GitHub
2. Click on the _Clone or download_ dropdown menu
3. Click on _Download ZIP_
4. Unzip files (Unzip Software is to be used, e.g.: WinRAR, 7-Zip...)

**Create an Ilastik project**

1. Start [Ilastik](https://www.ilastik.org/) [4]
2. Create a new _Pixel Classification_ project
3. Set the workflow modules:

**Input Data**

* Click on the _Add new.._ dropdown menu located in the _Raw Data_ tab
* Click on _Add separate Image(s)..._
* Browse the files from the _raw_data_ folder (downloaded from the [g-ratio-provided-training-](https://github.com/paucabar/g-ratio-provided-training-)

**Feature Selection**

* Click on _Select Features..._
* Suggested features (see Figure 2): select all features (**Color/Intensity**, **Edge** and **Texture**) and the following **Sigma**: 0.70, 1.00, 1.60, 3.50, 5.00
* Click _OK_

![Select Features plus](https://user-images.githubusercontent.com/39589980/58385715-ec9d7280-7ff4-11e9-81c1-06a616bcffc6.png)

**Figure 2.** _Features_ dialogue box displaying the suggested features selected.

**Training**

* Click on _Add Label_ (red rectangle in Figure 3) to have three different labels
* In the _Group Visibility_ section (purple rectangle in Figure 2) right-click on _Labels_ to select _Import..._ in the drop-down menu
* Load the file corresponding to the image selected in the _Current View_ drop-down menu (green rectangle in Figure 3). Browse the files from the _labels_pixel_classification_ folder (downloaded from the [g-ratio-provided-training-](https://github.com/paucabar/g-ratio-provided-training-)
* _OK_
* Repeat the process with the remaining images. For this purpose, first select a different image in the _Current View_ dropdown menu (green rectangle in Figure 3) and then import the corresponding labels as explained above.

![Training 3](https://user-images.githubusercontent.com/39589980/58872437-4c1a1300-86c4-11e9-96ce-2c2fa34de8f3.png)

**Figure 3.** Parameters of the _Training_ module of the _Pixel Classification_ workflow are to be set. The workflow classifies the pixels in three classes (see red rectangle). When performing a pixel classification workflow from scratch be aware that the classes must be sorted as follows: i) Label 1 for myelin, ii) Label 2 for axonal membrane and iii) Label 3 for cytoplasm. When working with the provided training the third class is to be added (see red rectangle) before importing the provided labels. In order to export/import labels right-click on _Labels_ (see purple rectangle). The import/export step is performed image to image. Different images from the _Input Data_ can be selected through the _Current View_ drop-down menu (see green rectangle).

**Prediction Export**

* In the _Source_ drop-down menu select _Probabilities_
* Click on _Choose Export Image Settings_
* Select _hdf5_ in the _Format_ drop-down menu
* **DO NOT** change the other settings
* Click _OK_

**Batch Processing**

* Click on _Select Raw Data Files..._
* Browse the entire image dataset
* Click on _Open_
* Click on _Process all files_
* Wait until the process is done (it may take several minutes or even hours, depending on your image dataset size)

# **Pixel classification (from scratch)**
1. Start [Ilastik](https://www.ilastik.org/)[4]
2. Create a new _Pixel Classification_ project
3. Set the workflow modules:

**Input Data**

* Click on the _Add new.._ dropdown menu located in the _Raw Data_ tab
* Click on _Add separate Image(s)..._
* Browse a few random files from your image dataset

**Feature Selection**

* Click on _Select Features..._
* Suggested features (see Figure 1): select all features (**Color/Intensity**, **Edge** and **Texture**) and the following **Sigma**: 0.70, 1.00, 1.60, 3.50, 5.00
* Click _OK_

**Training**

**Prediction Export**

**Batch Processing**

# **Object classification [Inputs: Raw Data, Pixel Prediction Map]**
1. Start [Ilastik](https://www.ilastik.org/)[4]
2. Create a new _Object Classification [Inputs: Raw Data, Pixel Prediction Map]_ project
3. Set the workflow modules

**Input Data**

* Click on the _Add new.._ dropdown menu located in the _Raw Data_ tab
* Click on _Add separate Image(s)..._
* Browse a few random files from your image dataset
* Select the _Prediction Maps_ tab
* Add the Pixel Prediction Map corresponding to each Raw Data
* Check that all the Raw Data files are linked properly to its corresponding Pixel Prediction Map

**Threshold and Size Filter** (see Figure 4)

* Select _Simple_ in the _Method_ dropdown menu
* Select _1_ in the _Input_ dropdown menu
* Set _0.6_ in the two _Smooth_ boxes
* Set _2500_ in the _Min Size Filter_ box
* Set _1000000_ in the _Max Size Filter_ box

![Snag_26dad41f](https://user-images.githubusercontent.com/39589980/58541240-571fff80-81fb-11e9-9179-3d436db9009f.png)

**Figure 4.** _Threshold and Size Filter_ module set to perform the axon segmentation.

**Object Feature Selection**

* Click on _Select Features_
* Click on _All excl. Location_
* Click _OK_

**Object Classification**

* Click on _Add Label_ to have three different labels (see Figure 5A)
* Label the white masks (see Figure 5B) to train the classifier. Use the **brush** to assign labels to different masks or the eraser to eliminate them (see Figure 5A)
* Please note that the labels must me sorted as follows: i) Label 1 for large axons, ii) Label 2 for samall axons and iii) Label 3 for cytoplasmic tongues. It is possible to rename the labels in order to make it clearer (see Figure 5A)
* Click on _Live Update_ to check how the classifier is performing (see Figure 5C). If necessary, try to improve the classification
* Change the _Current View_ (see Figure 5A) to check how the classifier is performing over different images and use them to complete the training

>  **Some tips to keep in mind while training the classifier:**
> 1. Ignore incomplete axons (touching the image edges)
> 2. Ignore axons that you would not use to measure the g-ratio (e.g. bad quality axons)
> 3. Just care about white masks (see Figure 5B) located inside the myelin sheath (axons and cytoplasmic tongues of the myelinated axons)
> 4. Label axon masks with and without holes (e.g. mitochondria)
> 5. Label elongated axons to distinguish them from cytoplasmic tongues
> 6. In later steps, neighboring masks classified as axons will be merged. Therefore, if for some reason there are axons composed of several masks label them all as axons

![OC steps](https://user-images.githubusercontent.com/39589980/58761085-56130900-8540-11e9-86c6-b23ee4917ea0.png)

**Figure 5.** Object classification training

**Object Information Export**

* Select _Object Predictions_ in the _Source_ dropdown menu
* Click on _Choose Export Image Settings..._
* Select _tiff_ in the _Format_ drop-down menu
* **DO NOT** change the other settings
* Click _OK_

**Batch Processing**

* On the _Raw Data_ tab, click on _Select Raw Data Files..._
* Choose the Raw Data images to be processed
* Select the _Prediction Maps_ tab
* Add the Pixel Prediction Map (probabilities) corresponding to each Raw Data
* Check that the order of the Raw Data files is the same as that of the Pixel Prediction Map files
* Click on _Process all files_
* Wait until the process is done (it may take a few minutes)

# **User inspection**

User inspection steps of the bioimage analysis workflow are to be performed using the _G-ratio Aide_ ImageJ Macro. By doing this, the macro will i) list the raw data images contained in the **work folder**, ii) ask the user to select the image to work with, iii) try to find the different g-ratio regions of interest (ROI) to be measured and iv) allow the user inspection and correction of those ROI. The output will be saved in the **work folder** as three diferent ROI sets per image: axon outlines, myelin inner outlines and myelin outer outlines.

1. Start [ImageJ2](https://imagej.nih.gov/ij/?)/[FIJI](https://fiji.sc/) [1-3]
2. Start the _G-ratio Aide_ (Plugins>NeuroMol Lab>G-ratio>G-ratio )
3. A dialog window is to pop-up
4. Browse the **work folder**
5. Click on _Select_
6. A _Field of view_ dialogue box is to pop-up
7. Select an image to analyze in the _Process_ dropdown menu
8. Wait while the Pixel Probability Map is imported and processed (it may take a few seconds)
9. The process will stop to allow the user inspection at three different stages

**Stage 1. Inner myelin outlines**

The active image  is a Colour Composite Image with three channels: i) a red overlay of the suggested inner myelin ROI, ii) a blue overlay of the masks rejected as inner myelin (i.e. potential candidates to be added as  ROI)  and iii) the raw data (original grayscale image). In addition, the _ROI Manager_ shows the inner myelin outlines on the image (see Figure 6A). As mentioned above, the macro will wait for the user's confirmation to continue the process. Before that, the user can add, delete or edit the ROI set.

![montage steps](https://user-images.githubusercontent.com/39589980/58670535-b5ee9180-833f-11e9-81ca-b97627ecaa0e.png)

**Figure 6.** Active images of the three different user inspection stages: **A)** inner myelin outlines, **B)** outer myelin outlines and **C)** axon outlines.

**How to modify the ROI set**
 
Add an ROI from the blue overlay:
* Set the _Wand Tool_ in the ImageJ toolbar (see Figure 7). Note that the _Wand Tool_ is set by default
* Set the _blue_ channel (channel 2) using the scroll bar at the bottom of the image window (see Figure 6A). Note that the blue channel is set by default
* Click on the blue overlay
* A selection is to be created outlining the blue overlay
* Add the selection to the _ROI Manager_: press the _Add_ button on the _ROI Manager_ or use the shortcut `[t]`
 
Add an ROI using the _Freehand Tool_:
* Set the _Freehand Tool_ in the ImageJ toolbar (see Figure 7)
* Create a selection
* Add the selection to the _ROI Manager_: press the _Add_ button on the _ROI Manager_ or use the shortcut `[t]`
 
Add an ROI using the _Freehand Line Tool_ (only for extremely thin axons that are to be counted but no measured):
* Right-click on the _Line selection tools_ in the ImageJ toolbar (see Figure 7)
* Switch the _Freehand Line Tool_ in the dropdown menu
* Create a selection (see Figure 8)
* Add the selection to the _ROI Manager_: press the _Add_ button on the _ROI Manager_ or use the shortcut `[t]`
 
Delete an ROI:
* Select the ROI label (number in the centroid coordinates)
* Delete the ROI: press the _Delete_ button on the _ROI Manager_ or use the `[Delete]` key
 
Edit an ROI (addition):
* Set the _Freehand Tool_ in the ImageJ toolbar (see Figure 7)
* Select the ROI label (number in the centroid coordinates)
* Hold down the `[Shift]` key while adding (next step)
* Create the selection to be added
* Press the _Update_ button on the _ROI Manager_
 
Edit an ROI (subtraction):
* Set the _Freehand Tool_ in the ImageJ toolbar (see Figure 7)
* Select the ROI label (number in the centroid coordinates)
* Hold down the `[Alt]` key while subtracting (next step)
* Create the selection to be subtracted. Note that only the overlying area will be removed (i.e. mouse is **NOT A KNIFE**)
* Press the _Update_ button on the _ROI Manager_

![toolbar notes](https://user-images.githubusercontent.com/39589980/58672592-079b1a00-8348-11e9-89b1-676f4f39df28.png)

**Figure 7.** ImageJ toolbar.

> Some tips to keep in mind while inspecting the ROI set at _Stage 1. Inner myelin outlines_:
> * This first ROI set will be used to count myelinated axons. Therefore, make sure that both the axons that must be measured and those that do not have their ROI
> * Do not waste time improving the selection of axons that should not be measured
> * Use the _Channels_ window [Image>Color>Channels Tool...] to switch on/off the colour overlays (Channel 1 for red, Channel 2 for blue). Do not switch off the raw data (Channel 3)
> * Use _Select None_ command [Edit>Selection>Select None] to deactivate a selection in the active image (e.g. when the _Wand Tool_ selects a region you are not keen on). Shortcut `[Shift+A]`
> * Use _Restore Selection_ command [Edit>Selection>Restore Selection] to restore the previous selection to its original position. Shortcut `[Shift+E]`

![frehand line](https://user-images.githubusercontent.com/39589980/58761950-28cb5880-854a-11e9-86de-cde5e62a30f2.png)

**Figure 8.** The _Freehand Line Tool_ is a good option to create ROIs of extremely thin myelinated axons that have to counted but not measured. Additionally, this ROI will likely improve the outer myelin segmentation.

**Stage 2. Outer myelin outlines**

The active image  is a Colour Composite Image with two channels: i) a magenta overlay of the inner myelin ROI  and ii) the raw data (original grayscale image). The _ROI Manager_ shows the suggested outer myelin outlines on the image (see Figure 6B). The macro will wait for the user's confirmation to continue the process. Before that, the user can add, delete or edit the ROI set.

> Some tips to keep in mind while inspecting the ROI set at _Stage 2. Outer myelin outlines_:
> * The outer myelin ROI set will determine which myelinated axons are measured: an axon with a inner myelin ROI set but without a outer myelin ROI will me counted but not measured
> * Delete the ROIs of those axons that should not be measured
> * Use the _Channels_ window [Image>Color>Channels Tool...] to switch on/off the colour overlay (Channel 2 for magenta). Do not switch off the raw data (Channel 1)

**Stage 3. Axon outlines**

The active image  is a Colour Composite Image with three channels: i) a blue overlay of objects classified as cytoplasmic tongue which could be recovered as axons just using the _Wand Tool_, ii) a magenta overlay of the myelin sheaths of those axons to be measured and ii) the raw data (original grayscale image). The _ROI Manager_ shows the suggested axon outlines on the image (see Figure 6C). The macro will wait for the user's confirmation to continue the process. Before that, the user can add, delete or edit the ROI set.

> Some tips to keep in mind while inspecting the ROI set at _Stage 3. Axon outlines_:
> * Sometimes a myelin sheath may have more than one suggested axon. If this happens the axon area can not be measured and instead will be saved as a not a number (NaN). Therefore make sure that no myelin sheath has more than one axon ROI
> * The lack of an axon ROI is interpreted as the absence of the cytoplamic tongue, i.e. the axon area is equal to the inner myelin area
> * Use the _Channels_ window [Image>Color>Channels Tool...] to switch on/off the colour overlay (Channel 1 for blue, Channel 3 for magenta). Do not switch off the raw data (Channel 1)

# **Results table**

Last step of the bioimage analysis workflow is to be performed using the _Results_table_ ImageJ Macro. By doing this, the ROI sets contained in the **work folder** will be used to generate a results table which will be saved in the **work folder** as a **csv** file.

1. Start [ImageJ2](https://imagej.nih.gov/ij/?)/[FIJI](https://fiji.sc/) [1-3]
2. Start _Results Table_ (Plugins>NeuroMol Lab>G-ratio>Results Table)
3. A dialog window is to pop-up
4. Browse the **work folder**
5. Click on _Select_
6. Wait until the macro is done (it may take a few minutes)
7. Find the results table in the **work folder** saved as a **csv** file

# **References**
1. Schneider CA, Rasband WS, Eliceiri KW (2012). [NIH Image to ImageJ: 25 years of image analysis](https://www.nature.com/articles/nmeth.2089). Nat Methods. 9(7): 671-675.
2. Rueden CT, Schindelin J, Hiner MC, DeZonia BE, Walter AE, Arena ET, Eliceiri KW (2017). [ImageJ2: ImageJ for the next generation of scientific image data](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-017-1934-z). BMC Bioinformatics. doi: 10.1186/s12859-017-1934-z.
3. Schindelin J, Arganda-Carreras I, Frise E, Kaynig V, Longair M, Pietzsch T, Preibisch S, Rueden C, Saalfeld S, Schmid B, Tinevez JY, White DJ, Hartenstein V, Eliceiri K, Tomancak P, Cardona A.(2012). [Fiji: an open-source platform for biological-image analysis](https://www.nature.com/articles/nmeth.2019). Nat Methods. doi: 10.1038/nmeth.2019.
4. Sommer C, Strähle C, Köthe U, Hamprecht FA (2011). [Ilastik: Interactive learning and segmentation toolkit](https://ieeexplore.ieee.org/document/5872394). Eighth IEEE International Symposium on Biomedical Imaging. Proceedings, 230-233.