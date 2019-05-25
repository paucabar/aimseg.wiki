# **Download**
1. Access the [G_ratio](https://github.com/paucabar/G_ratio) GitHub repository
2. Click on the _Clone or download_ dropdown menu
3. Click on _Download ZIP_
4. Unzip files (Unzip Software is to be used, e.g.: WinRAR, 7-Zip...)
# **Format transformation**
**PLEASE SKIP THIS STEP IF THE IMAGE FORMAT OF YOUR DATASET IS ALREADY SUITABLE TO BE USED AS ILASTIK WORKFLOW INPUT**

First steps of the bioimage analysis workflow are to be performed using the _Format_transformation_ ImageJ Macro (IJM). By doing this, the files contained in the **work folder** (chosen by the user) will be converted to 8-bit and saved as TIF files in a new folder named _Ilastik_suited_datset_ and located in the same directory as the **work folder**.

1. Start [ImageJ2](https://imagej.nih.gov/ij/?)/[FIJI](https://fiji.sc/) [1-3]
2. Drag and drop the _Format_transformation.ijm_ file into the ImageJ bar
3. Run the macro
4. A _Choose a Directory_ dialog window is to pop-up
5. Choose the directory containing the image dataset to transform (**work folder**)
6. Click on _Select_
5. Wait until the macro is done (it may take a few seconds)

# **Pixel classification (provided training)**
1. Start [Ilastik](https://www.ilastik.org/) [4]
2. Create a new _Pixel Classification_ project
3. Set the workflow modules:

**Input Data**

* Click on the _Add new.._ dropdown menu
* Click on _Add separate Image(s)..._
* Browse the files from the _raw_data_ folder (downloaded from the [G_ratio](https://github.com/paucabar/G_ratio) GitHub repository)

**Feature Selection**

* Click on _Select Features..._
* Suggested features (see Figure 1): select all features (**Color/Intensity**, **Edge** and **Texture**) and the following **Sigma**: 0.70, 1.60, 5.00
* Click _OK_

![Select Features](https://user-images.githubusercontent.com/39589980/58374998-bce56080-7f49-11e9-8694-766e1c5abae6.png)

**Figure 1.** Features dialogue box displaying the suggested features selected.

**Training**

**Prediction Export**


# **Pixel classification (from scratch)**
1. Start [Ilastik](https://www.ilastik.org/)[4]
2. Create a new _Pixel Classification_ project
3. Set the workflow modules:

**Input Data**

* Click on the _Add new.._ dropdown menu
* Click on _Add separate Image(s)..._
* Browse the files from the _raw_data_ folder (downloaded from the [G_ratio](https://github.com/paucabar/G_ratio) GitHub repository)

**Feature Selection**

* Click on _Select Features..._
* Suggested features (see Figure 1): select all features (**Color/Intensity**, **Edge** and **Texture**) and the following **Sigma**: σ1, σ3, σ5
* Click _OK_


# **Object classification**
1. Start [Ilastik](https://www.ilastik.org/)[4]
2. Create a new _Object Classification_ project

# **User inspection**
1. Start [ImageJ2](https://imagej.nih.gov/ij/?)/[FIJI](https://fiji.sc/) [1-3]
2. Drag and drop the _G_ratio.ijm_ file into the ImageJ bar
3. Run the macro

# **Results table**
1. Start [ImageJ2](https://imagej.nih.gov/ij/?)/[FIJI](https://fiji.sc/) [1-3]
2. Drag and drop the _Results_table.ijm_ file into the ImageJ bar
3. Run the macro

# **References**
1. Schneider CA, Rasband WS, Eliceiri KW (2012). [NIH Image to ImageJ: 25 years of image analysis](https://www.nature.com/articles/nmeth.2089). Nat Methods. 9(7): 671-675.
2. Rueden CT, Schindelin J, Hiner MC, DeZonia BE, Walter AE, Arena ET, Eliceiri KW (2017). [ImageJ2: ImageJ for the next generation of scientific image data](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-017-1934-z). BMC Bioinformatics. doi: 10.1186/s12859-017-1934-z.
3. Schindelin J, Arganda-Carreras I, Frise E, Kaynig V, Longair M, Pietzsch T, Preibisch S, Rueden C, Saalfeld S, Schmid B, Tinevez JY, White DJ, Hartenstein V, Eliceiri K, Tomancak P, Cardona A.(2012). [Fiji: an open-source platform for biological-image analysis](https://www.nature.com/articles/nmeth.2019). Nat Methods. doi: 10.1038/nmeth.2019.
4. Sommer C, Strähle C, Köthe U, Hamprecht FA (2011). [Ilastik: Interactive learning and segmentation toolkit](https://ieeexplore.ieee.org/document/5872394). Eighth IEEE International Symposium on Biomedical Imaging. Proceedings, 230-233