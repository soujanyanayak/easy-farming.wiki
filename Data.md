In this project we train two models, one for disease detection and another for leaf detection.
Training was performed on Google compute engine using GPU runtime.

## Data for Plant diseases

The data was collected in the form of raw images from various data repositories like Plant Village, PlantDoc and Google images.
We annotated all the images in Roboflow and exported as Pascal VOC format.
[Roboflow Project for Plant Disease Detection](https://universe.roboflow.com/csueb/plant-diseases-c2yf6)

### Google Drive: [Plant Disease data set](https://drive.google.com/drive/folders/1hi8QKtmEjxflKNh_KX1tNwOvZZlQ9LTO?usp=sharing)

Data is divided as: Training set = 636 images, Validation set = 57 images, Testing Set = 30 images

Data is stored in folders as below:
* train - images for training
* valid - images for validation
* test - images for test
* train_annotations - .xml files of annotation of train images
* valid_annotations - .xml files of annotation of valid images
* test_annotations - .xml files of annotation of test images
* label_map.pbtxt - contains label mappings

Image size: 400 x 400

### Augmentation: We applied augmentation on images as below
* 90° Rotate: Clockwise, Counter-Clockwise
* Hue: Between -25° and +25°
* Exposure: Between -40% and +40%
* Bounding Box: Flip: Horizontal
* Bounding Box: Brightness: Between -25% and +25%


## Data for Plant Leaf Detection

The same images used for plant disease detection were annotated for Leaf detection in Robflow and exported as and exported as Pascal VOC format.
[Roboflow Project for Leaf Detection](https://universe.roboflow.com/csueb/leaf-detection-3yq5n)

### Google Drive: [Plant Leaf data set](https://drive.google.com/drive/folders/1Ahi3H8GP8AC-7pWdT8zjucaeTlcRTmTq?usp=sharing)

Data is divided as: Training set = 693 images, Validation set = 39 images, Testing Set = 16 images

Data is stored in folders as below:
* train - images for training
* valid - images for validation
* test - images for test
* train_annotations - .xml files of annotation of train images
* valid_annotations - .xml files of annotation of valid images
* test_annotations - .xml files of annotation of test images
* label_map.pbtxt - contains label mappings

Image size: 400 x 400

### Augmentation: We applied augmentations to the images.
* 90° Rotate: Clockwise, Counter-Clockwise, Upside Down
* Saturation: Between -25% and +25%
* Brightness: Between -25% and +25%
* Noise: Up to 5% of pixels
* Bounding Box: Noise: Up to 5% of pixels

Initial training was performed on runtime with CPU. This data was later copied to Google compute engine for training using GPU runtime