
***
# Plant Disease Detection


* Soujanya Ravindra Nayak - snayak@horizon.csueastbay.edu

* Lakshmi Salini Ivaturi - livaturi@horizon.csueastbay.edu

Easy-Farming is an android application to detect diseases in plants.

## 1. Goal
Plant diseases are causing huge losses to farmers and affecting the food supply as well as farmers' income. Given that leaves are the primary source of nutrition for plants, it is crucial to identify leaf diseases as soon as possible. Disease in the leaf affects photosynthesis, which kills the plant. The type of disease is determined by the signs and the areas of the diseased leaves. In the past, identifying plant diseases was often done by skilled farmers examining plants on a regular basis.

The goal of our project is to improve the quality and quantity of crop production by detection of diseases in plants using Computer Vision.


### 1.1.	Input
Images of the plant leaves captured via android mobile camera. Model will be trained on the images of leaves. Hence images must consist of leaves as part of plant image.

### 1.2.	Output
Disease identified by our system as a label for unhealthy leaf and corresponding remedy pointing to online article, which can be clicked by user to read through it. If the leaf is healthy, then it label would state it as healthy.


## 2. Development Platform and Target AVD and Device
We will target API 30, Android 11.0, using OpenCV version 4.6.0 in AndroidStudio and will test on Samsung Galaxy S8+

## 3. Algorithm
We will be implementing a deep convolutional neural network with TensorFlow.
We have the following components: Datasets, Data Processing and Argumentation, System Design, and  Experimentations and results.


### 3.1. Datasets
We use Plant Village Dataset [1]. The Plant Village dataset consists of 54303 healthy and unhealthy leaf images divided into 38 categories by species and disease. We analyzed more than 30,000 images of plant leaves with distributed labels from 38 classes and we tried to predict the class of diseases. We resize the image to 256 × 256 pixels and perform optimization and model predictions on this compressed image.  

![DataSets](https://github.com/soujanyanayak/easy-farming/blob/main/images/Dataset.png). 

### 3.2. Data Processing and Argumentation
Image augmentation plays a key role in building an effective image classifier. Though datasets may contain anywhere from hundreds to a couple of thousand training examples, the variety might still not be enough to build an accurate model. Some of the many image augmentation options are flipping the image vertically/horizontally, rotating through various angles and scaling the image. These augmentations help increase the relevant data in a
dataset. The size of each image in the Plant Village dataset is found to be 256 x 256 pixels. The data processing and image augmentation are done using Kera’s deep-learning framework.  

![](https://github.com/soujanyanayak/easy-farming/blob/main/images/Detailed%20Image.png)   
 
The augmentation options used for training are as follows:  
 
·Rotation - To rotate a training image randomly over various angles.  
·Brightness - Helps the model to adapt to variations in lighting while feeding images of varying brightness during training.   
·Shear - Adjust the shearing angle.  

### 3.3. System Design
Steps related to image processing to detect plant diseases. 

[[https://github.com/soujanyanayak/easy-farming/blob/main/images/sd.jpg]]
 
 
The whole process is divided into three stages:  
 
1.   Input images are first created by an Android device or uploaded to our web application by users.    
 
2.   Segmentation pre-processing includes the process of image segmentation, image enhancement and color space conversion. First, the digital image of the image is enhanced with a filter. Then convert each image into an array. Using the scientific name for Binarizes Diseases, each image name is converted to a binary field.  
 
3.   CNN classifiers are trained to identify diseases in each plant class. Level 2 results are used to call up a classifier, which is trained to classify various diseases in that plant. If not present, the leaves are classified as "healthy".  

[[https://github.com/soujanyanayak/easy-farming/blob/main/images/tasks.jpg]]

### 3.4. Experimentation

We will follow [2] for our model. Each image will be converted into an array. We will scale the points from [0, 255] (image minimum and most RGB values) to the vary [0, 1]. We then split the dataset into 70% of the training images and 30% for testing. 

Image generator objects are created which perform random rotations, movements, inversions, cultures, and parts of our image set.   In the standard model, we use a "last channel" architecture, but we also build backend switches that support the "first channel". Then we do Conv => Relu => Pool first. Our Conv layer has 36 filters with 3 x 3 core and Relu activation (linear correction module). We apply batch normalization, maximum aggregation, and a 27% reduction (0.26).   

Dropout is a control technology used to reduce neural network readjustment by preventing the correction of complex collaborative data for training. This is a very effective method for averaging neural network models.   Then we create two sets (Conv => Relu) * 2 => Pool blocks. Then just a series of fully connected layers (fully connected layers) => Relu.   

We use Adam's Hard Optimizer for our model. Our network starts where we call model.fit_generator. Our aim is to add data, train-test data, and the no.of epochs we want to train.

### 3.5. Result

The result of will be the type of the disease identified by our system if the leaf is infected by a disease else the output will be Healthy for healthy leaves.

For unhealthy leaves, along with the disease name, the user shall get a link to public article that has remedies for that disease.
  

 
## 4. GUI interface

### Home page
Users can click on take photo to capture image of a plant.

[[https://github.com/soujanyanayak/easy-farming/blob/main/images/screen1.png]]


### Camera Screen
[[https://github.com/soujanyanayak/easy-farming/blob/main/images/screen2.jpg]]


### Result Screen
The users can view the result, after capturing the image.
Users can view the disease identified by our system and also click on the suggested remedy for that disease.
Users can further click on Take Photo, if they want to try it again.
[[https://github.com/soujanyanayak/easy-farming/blob/main/images/screen3.jpg]]

## 5. References										

[1] David. P. Hughes, Marcel Salathe, "An open access repository of images on plant health to enable the development of mobile disease diagnostics". [arXiv:1511.08060](https://arxiv.org/abs/1511.08060) 

[2] Sumit Kumar, Veerendra Chaudhary,Supriya Khaitan Chandra, "Plant Disease Detection Using CNN", Turkish Journal of Computer and Mathematics Education Vol.12 No.12 (2021), 2106-2112.[Turcomat](https://www.turcomat.org/index.php/turkbilmat/article/download/7743/6139/13981)

[3] S. Arivazhagan, S.Vineth Ligi, "Mango Leaf Diseases Identification Using Convolutional Neural Network", International Journal of Pure and Applied Mathematics Volume 120 No. 6 2018, 11067-11079. [acadpubl](https://acadpubl.eu/hub/2018-120-6/8/731.pdf)

[4] Maria L Rodriguez, "Modelling for Leaf Disease Detection".[Medium](https://medium.com/@yrodriguezmd/modelling-for-leaf-disease-detection-e16554a14bee)   
 

[5] Alvaro Fuentes, Sook Yoon, Sang Cheol Kim, Dong Sun Park, "A Robust Deep-Learning-Based Detector for Real-Time Tomato Plant Diseases and Pests Recognition", Sensors (Basel, Switzerland). [MDPI](https://books.google.com/books?hl=en&lr=&id=sd2cDwAAQBAJ&oi=fnd&pg=PA153&dq=Alvaro+Fuentes,+Sook+Yoon,+Sang+Kim,+and+Dong+Park.+2017.+A+robust+deep-learning-based+detector+for+real-time+tomato+plant+diseases+and+pests+recognition.+Sensors+(Basel)+17,+9+(2017),+2022.&ots=iLrL9LumXz&sig=2ebnvJ5hFyITTsbv3GUiVaomIWs#v=onepage&q&f=false)


