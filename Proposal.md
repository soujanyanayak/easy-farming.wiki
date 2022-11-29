***
# Plant Disease Detection


* Soujanya Ravindra Nayak - snayak@horizon.csueastbay.edu

* Lakshmi Salini Ivaturi - livaturi@horizon.csueastbay.edu

Easy-Farming is an android application to detect diseases in plants.

## 1. Goal
Easy-Farming is an android application to detect diseases in plants    
Plant diseases are causing huge losses to farmers and affecting the food supply as well as farmers' income. Given that leaves are the primary source of nutrition for plants, it is crucial to identify leaf diseases as soon as possible. Disease in the leaf affects photosynthesis, which kills the plant. The type of disease is determined by the signs and the areas of the diseased leaves. In the past, identifying plant diseases was often done by skilled farmers examining plants on a regular basis. Therefore, finding an automated, precise, quick, and less expensive system for identifying plant diseases is crucial.   
The goal of our project is to improve the quality and quantity of crop production by detecting diseases in plants using Computer Vision. 
Easy farming is an android app that will help farmers in identifying diseases in their plants by taking images of the infection and estimating the percentage of disease infection in leaves. 


### 1.1 Input
Images of the plant leaves were captured via an android mobile camera. The model will be trained on the images of leaves. Hence images must consist of leaves as part of the plant image.  

![Input](https://user-images.githubusercontent.com/78173069/204445156-db1c9627-9096-4c4f-80a9-712933d609cd.jpg)

### 1.2.Output
Diseases identified by our system as a label for unhealthy leaves and corresponding remedy pointing to online article, which can be clicked by users to read through it. If the leaf is healthy, then its label would state it as healthy.  
 
In addition, the application would give the percentage of infection in the image. 

![Output](https://user-images.githubusercontent.com/78173069/204445261-c452df60-0bc1-40ca-8f3c-62f5e95e08f8.jpg). 


## 2. Development Platform and Target AVD and Device
We will target API 30, Android 11.0, using OpenCV version 4.6.0 in AndroidStudio and will test on Samsung Galaxy S8+

## 3. Algorithm
We will be implementing a deep convolutional neural network with TensorFlow.
We have the following components: Datasets, Data Processing and Argumentation, System Design, and  Experimentations and results.


### 3.1. Datasets
We will use open-source raw images from various datasets like Plantdoc and Plant Village, to identify 4 types of diseases - Mosaic Virus, Yellow Virus, Blight, and Bacterial Spot. We will focus on tomato plants for this disease detection based on the data we have collected. As most of the datasets are very ideal and not based on real-time scenarios, we will be filtering the data so that images consist of multiple leaves rather than individual leaves.   


![Picture1](https://user-images.githubusercontent.com/78173069/204444456-b20a32d2-bf94-4ac6-9194-8c0fd645ed1b.jpg)
 
![Picture2](https://user-images.githubusercontent.com/78173069/204445380-0acf8397-bc58-4eb7-938d-71009b4b1447.jpg). 

![Picture3](https://user-images.githubusercontent.com/78173069/204445398-496bffe8-bd57-4980-8ef0-73b4f62a69bd.jpg). 

![Picture4](https://user-images.githubusercontent.com/78173069/204445425-682ef1a6-c356-4909-80ef-833518eebb24.jpg). 



### 3.2. Data Processing and Argumentation
Image augmentation plays a key role in building an effective image classifier. Some of the image augmentation options that we will use are flipping the image vertically/horizontally, rotating through various angles, and scaling the image. These augmentations help increase the relevant data in a dataset. We will resize the image to 400 x 400 pixels and perform optimization and model predictions on this image. 
We have collected all the raw images from various datasets which will be stored in the Roboflow workspace for annotation. And then we will download the dataset in Pascal VOC format to be consumed in our training.  
 

![](https://github.com/soujanyanayak/easy-farming/blob/main/images/Detailed%20Image.png)     

### 3.3. System Design
Steps related to image processing to detect plant diseases. 

[[https://github.com/soujanyanayak/easy-farming/blob/main/images/sd.jpg]]
 
 
The whole process is divided into the following:   
1.     Input images are captured by an Android device which is the input to our system. 
2.     Efficientdet Model classifiers are trained to identify diseases in images. 
3.     Leaf detection model will be trained to detect leaves in the image and generate a bounding box for the leaves in the image.  
4.     Calculate the area of bounding boxes of both leaf detection and disease detection. Next calculate the percentage of diseases infection as 


        %    𝑖𝑛𝑓𝑒𝑐𝑡𝑖𝑜𝑛  =    𝐴𝑟𝑒𝑎   𝑜𝑓   𝑎𝑙𝑙   𝑏𝑜𝑢𝑛𝑑𝑖𝑛𝑔   𝑏𝑜𝑥𝑒𝑠  𝑜𝑓  𝑑𝑖𝑠𝑒𝑎𝑠𝑒
                                    ————————————————————————     
                                  𝐴𝑟𝑒𝑎   𝑜𝑓   𝑏𝑜𝑢𝑛𝑑𝑖𝑛𝑔  𝑏𝑜𝑥𝑒𝑠  𝑜𝑓  𝑙𝑒𝑎𝑣𝑒𝑠
  



### 3.4. Result
   
The result will be the type of disease identified by our system along with the bounding box for the disease. In addition to this the app will calculate the percentage of the area of infected disease when compared to the area of leaves in the image which is the approximate estimation of % the region infected.   

  

 
## 4. GUI interface

### Home page
Users can click on take photo to capture an image of a plant.

[[https://github.com/soujanyanayak/easy-farming/blob/main/images/screen1.png]]


### Camera Screen
[[https://github.com/soujanyanayak/easy-farming/blob/main/images/screen2.jpg]]


### Result Screen
The users can view the result, after capturing the image.
Users can view the disease identified by our system and also click on the suggested remedy for that disease.
Users can further click on Take Photo if they want to try it again.  

![Screen3](https://user-images.githubusercontent.com/78173069/204445499-aa78e262-9f1e-4876-966a-8ac49fb06a8c.jpg)


## 5. References										

[1] David. P. Hughes, Marcel Salathe, "An open access repository of images on plant health to enable the development of mobile disease diagnostics". [arXiv:1511.08060](https://arxiv.org/abs/1511.08060) 

[2] Sumit Kumar, Veerendra Chaudhary,Supriya Khaitan Chandra, "Plant Disease Detection Using CNN", Turkish Journal of Computer and Mathematics Education Vol.12 No.12 (2021), 2106-2112.[Turcomat](https://www.turcomat.org/index.php/turkbilmat/article/download/7743/6139/13981)

[3] S. Arivazhagan, S.Vineth Ligi, "Mango Leaf Diseases Identification Using Convolutional Neural Network", International Journal of Pure and Applied Mathematics Volume 120 No. 6 2018, 11067-11079. [acadpubl](https://acadpubl.eu/hub/2018-120-6/8/731.pdf)

[4] Maria L Rodriguez, "Modelling for Leaf Disease Detection".[Medium](https://medium.com/@yrodriguezmd/modelling-for-leaf-disease-detection-e16554a14bee)   
 

[5] Alvaro Fuentes, Sook Yoon, Sang Cheol Kim, Dong Sun Park, "A Robust Deep-Learning-Based Detector for Real-Time Tomato Plant Diseases and Pests Recognition", Sensors (Basel, Switzerland). [MDPI](https://books.google.com/books?hl=en&lr=&id=sd2cDwAAQBAJ&oi=fnd&pg=PA153&dq=Alvaro+Fuentes,+Sook+Yoon,+Sang+Kim,+and+Dong+Park.+2017.+A+robust+deep-learning-based+detector+for+real-time+tomato+plant+diseases+and+pests+recognition.+Sensors+(Basel)+17,+9+(2017),+2022.&ots=iLrL9LumXz&sig=2ebnvJ5hFyITTsbv3GUiVaomIWs#v=onepage&q&f=false)
