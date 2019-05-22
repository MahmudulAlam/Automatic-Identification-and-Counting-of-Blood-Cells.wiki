# Welcome to the Automatic-Identification-and-Counting-of-Blood-Cells wiki!
This a very short and brief step by step guideline of how to run the code in your computer. 

### Step 01: 
Clone the repo by direct [download](https://github.com/MahmudulAlam/Automatic-Identification-and-Counting-of-Blood-Cells/archive/master.zip) and unzip the repo or clone using 
```
git clone https://github.com/MahmudulAlam/Automatic-Identification-and-Counting-of-Blood-Cells.git
```

### Step 02: 
Download the [Weights](https://mega.nz/#F!2kVUnKjS!z15tM9WLfga3l1gCNSLNGw) files. Go to the link and click on ```Download as ZIP```. After completing the download unzip and copy the Weights folder to your current working directory. 
That's it. You do not need to download or change any other file. 

### Step 03: 
Run ```Blood Cell Detection.py```. This is the main file which will run the prediction on ```image_001.jpg``` contained in the ```Images\``` folder. As command line argument is not implemented you may use an IDE or text editor to change any code or image file. To run the code in command line use
```
python "Blood Cell Detection".py
```
Images folder contains five test images. For the full dataset, please visit [Complete Blood Cell Count Dataset](https://github.com/MahmudulAlam/Complete-Blood-Cell-Count-Dataset). 

Output Image: 

<p align="center">
  <img src="https://user-images.githubusercontent.com/37298971/44617785-17eb0980-a88b-11e8-9018-c84f8be5cefa.png" width="480">
</p>

### Step 04: For HRI 
Images folder contains two high-resolution images (HRI). To run the prediction on HRI run the ```Prediction_on_HRI.py``` file or 
```
python python Prediction_on_HRI.py
```
It will save the output image in the ```Output\``` folder.

#### Thanks