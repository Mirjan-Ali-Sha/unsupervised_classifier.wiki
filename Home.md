# Unsupervised Classifier:
The Unsupervised Classification Plugin for QGIS is a powerful tool designed to facilitate the classification of satellite images using unsupervised learning algorithms. 
This plugin provides an easy-to-use interface for loading satellite images and selecting from a variety of unsupervised classification methods, including K-means and ISODATA. 
## Key Features: 
1. __User-Friendly Interface:__ Intuitive dialog for selecting classification parameters. 
2. __Multiple Algorithms:__ Support for K-means and ISODATA algorithms. 
3. __Seamless Integration:__ Directly integrates with QGIS, allowing for easy access and visualization of classification results. 
4. __Flexible:__ Handles different types of satellite images and provides robust classification results. 
This plugin is ideal for remote sensing professionals, GIS analysts, and researchers looking to perform efficient and accurate unsupervised classification of satellite imagery within the QGIS environment. 
## To use this Tool follow the below steps: 
1. Click on the tool or chose __"Raster"__ menu --> __"MAS Raster Processing"__ menu item --> __"Unsupervised Classifier"__ option. 
2. Select 'Stack Image' or Image as Input and select output file name. 
3. Select clustering method. 
4. Adjust all parameters according to your needs. 
_'Number of Bands:'_ give you total number of bands, If you decrease it then it will remove that no of bands from process the clustering. 
or you can directly select those bands by check mark on _'Do you want to select available bands?'_ 
5. Decide do you wants to open the output or not (By marking on _"Do you want to open output in QGIS Interface?"_). 
6. Click on __"Run Clustering"__ button.
### FOR Version >= 1.0.0 follow below steps:
1. Launch the tool via the __MAS Raster Processing__ toolbar or the __Raster__ menu—all loaded raster layers in QGIS will automatically appear in the input list table. 
2. Add additional rasters by clicking "__Browse...__" to select multiple files at once, or use the "__Remove from List__" button to remove unwanted entries. 
3. Click anywhere on the "__Select__" or "__Raster Name__" columns to select/deselect rasters for batch processing, or use "__Select All/Unselect All__" for quick selection. 
4. Click on the "__Output File Name__" column to edit output names for each raster as needed. 
5. Select bands for processing: click "__...__" in the "__Selected Bands__" column or highlight a row and click "__Select Bands__" button to open the band selection window where you can __check/uncheck__ individual bands. 
6. Optionally set the output folder or check "__Save output same as input folder?__" to save outputs next to their source files. 
7. Select your preferred clustering method (__K-means or ISODATA__) and adjust parameters such as number of clusters. 
8. Check "__Open the output in QGIS__" if you want results loaded automatically after processing. 
9. Click "__Run Classification__" to process all selected rasters in batch—a progress bar will display processing status and completion messages will show when finished.

---
## 📹 Video Tutorials

<div align="center">

### Classify a Raster Data or a satellite image:
<img src="https://github.com/Mirjan-Ali-Sha/unsupervised_classifier/blob/main/assets/Unsupervised_Classifier.gif" width="750" alt="Installation Tutorial"/>

*Learn how to classify a Raster Data or a satellite image*

</div>

### 
** **Note:** After installation make sure the following points; 
1. Check Mark the Installed plugins (under 'Manage and Install Plugins...' menu) 
2. Check Mark 'MAS Raster Processing' toolbar (by right click on toolbar).

## Errors or Warnings [Solution]:
```
WARNING    AttributeError: _ARRAY_API not found
```
Solution: It happens because of a version compatibility issue. You can follow bellow steps;
Recommended & Compatible Versions (2025):
1. Python: 3.9, 3.10 or 3.11 (these are best supported by current QGIS and scikit-learn)​
2. NumPy: 1.22.0 up to 1.24.x (or higher if compatible with your QGIS/Python)
3. SciPy: 1.8.0 or higher (optional for most scikit-learn clustering)
4. scikit-learn: 1.2.x up to 1.7.x (matches NumPy 1.22+ and Python 3.10+/3.11)​

Installation Order:
1. First, install/upgrade `NumPy` (as scikit-learn needs compiled C-extensions from the installed NumPy version).
2. Then, install/upgrade `scikit-learn`.
3. Optionally, upgrade `SciPy` (do this before scikit-learn if you use it extensively).

## How to Install (in OSGeo4W Shell or Go to your QGIS bin PATH in terminal):
1. Upgrade pip (optional but recommended):
```
python -m pip install --upgrade pip
```
2. Install/Upgrade NumPy:
```
python -m pip install --upgrade numpy==1.23.5
```
* This is a safe version for Python 3.9+/3.10/3.11 and modern scikit-learn.
3.  Install/Upgrade scikit-learn:
```
python -m pip install --upgrade scikit-learn==1.2.2
```
* Matches well with NumPy 1.22+ and Python 3.9+/3.10+/3.11.
4. (Optional) Install/Upgrade SciPy:
```
python -m pip install --upgrade scipy==1.9.3
```
* Not strictly required for most sklearn clustering, but useful in workflows using it.
### Verify installation with:
```
python
```
```
import numpy, sklearn
print(numpy.__version__)
print(sklearn.__version__)
```
**OPTIONAL:**
```
import scipy
print(scipy.__version__)
```