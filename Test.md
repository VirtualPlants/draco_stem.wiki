#Testing Draco-Stem

## Testing in TissueLab

### Launching and configuring TissueLab

* Make sure you have [TissueLab](http://github.com/VirtualPants/tissuelab) installed on your system, otherwise follow the installation procedure

* In a terminal window, type `oalab` and then select the *Tissue* environment, or directly type `oalab -e tissue`

* In TissueLab main window, you might need to add the widgets to enable mesh manipulation :
	* **Viewer 3D** : should be present by default in the bottom right corner
	* **World Controls** : should be present by default in the bottom left corner (with an empty combobox)
	* **Topomesh Controls** : follow [this procedure](https://github.com/VirtualPlants/draco_stem/wiki/PropertyTopomesh-in-TissueLab#adding-the-propertytopomesh-applet)) to add it in the bottom left corner

<img src="https://github.com/VirtualPlants/draco_stem/wiki/images/TissueLab3.jpg">

* Quit and restart the application for the new widgets to be initialized correctly

### Running the Draco-Stem example script

* In TissueLab, load the project provided in the Draco-Stem package
	* Go to *File/Open Project*
        * Click on "+ Add More Items" to add a new project directory
	* Add the *draco_stem/oalab* directory of your draco_stem installation
	* Select the **draco-stem** project in and open it by clicking on OK

<img src="https://github.com/VirtualPlants/draco_stem/wiki/images/TissueLab4.jpg"> 
	
* In the **Project Manager**, open the *test_draco.py* file by double clicking on it

* Click on the *Run* <img src="https://github.com/openalea/openalea/blob/master/oalab/src/openalea/oalab/widget/resources/run.png?raw=true" width="24" align="top"> button, or copy-paste the whole script in the **IPython Shell** and press enter

### Testing on your own images

* Instead of using the synthetic image provided in the example, you can load segmented tissue image files using the *openalea.image* import function

```
from openalea.image.serial.all import imread
filename = ".../.../***.inr.gz"
img = imread(filename)
```

<img src="https://camo.githubusercontent.com/f01fe15e4cb1b8c55fe3ddec566599bb3466ee4b/68747470733a2f2f637572726963756c756d2d636f6e74656e742e73332e616d617a6f6e6177732e636f6d2f696f732f696f732d6f626a632d66756e64616d656e74616c732d756e69742f78636f64655f7761726e696e675f69636f6e2e706e67" width="36" align="top"> |Segmented images are 16-bit label images in which the exterior region is supposed to be labelled **1**
---- | :----
<img src="https://camo.githubusercontent.com/f01fe15e4cb1b8c55fe3ddec566599bb3466ee4b/68747470733a2f2f637572726963756c756d2d636f6e74656e742e73332e616d617a6f6e6177732e636f6d2f696f732f696f732d6f626a632d66756e64616d656e74616c732d756e69742f78636f64655f7761726e696e675f69636f6e2e706e67" width="36" align="top">  |**.tif images are supported but they require PyLibTiff to be installed on your system**