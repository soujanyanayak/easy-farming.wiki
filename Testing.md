## Summary of Testing

There are two detections to be performed on the images. One is for leaf and another for disease in leaf.

Based on the testing performed by us, we see that leaf detection has been quite successful. Overall goal was to detect diseases and the model is able to successfully detect diseases in 7 out of 10 images randomly chosen for testing and 10 out of 10 images were able to detect leaf in them, but not all leaves in the image were detected.

Among those images, accuracy of detecting the class - 'Blight' is high compared to other diseases.

Though the model is able to detect leaves or diseases, it is unable to detect all leaves or all disease areas in the image.

## Challenges

* Amount of data: Most of the images available are unrealistic consisting of single leaf plucked and placed on black background. We had to eliminate such images from our dataset and this reduced the dataset size we had.

* Authenticity of images: Some images of different classes look alike and are misleading to human eye (Example: Bacterial spot and Blight zoomed out images). Hence we cannot verify if all the data available from open source are classified correctly for each disease class.

* Diversity of data: The images we had are not diverse enough for improved accuracy.


## Test Results

Red bounding box for disease

Green bounding box for disease

1. Bacterial Spot - Success

|![image](https://user-images.githubusercontent.com/24238837/204400632-e2828c6f-bcbd-45c3-a995-591129b0ef92.png)|![image](https://user-images.githubusercontent.com/24238837/204400443-6afc5c90-52ce-4871-bbc3-1dfade8d67c2.png)|
| :---: | --- |

2. Blight - Success

|![image](https://user-images.githubusercontent.com/24238837/204402272-85a73249-c313-48e0-b1e3-3bd0faeb05c9.png)|![image](https://user-images.githubusercontent.com/24238837/204402358-0f0ae3cc-d9b9-4525-b2a1-a7e4d5046442.png)|
| :---: | --- |

3. Yellow Virus - Success

|![image](https://user-images.githubusercontent.com/24238837/204402936-67072def-089c-41cf-b1da-fbfcf58e8ae0.png)|![image](https://user-images.githubusercontent.com/24238837/204402996-0838c0e9-ebc4-4944-b145-a47196816b34.png)|
| :---: | --- |

4. Mosaic virus - Fail

|![image](https://user-images.githubusercontent.com/24238837/204404942-b097ba21-07b8-4226-a47b-2a63f01a2578.png)|![image](https://user-images.githubusercontent.com/24238837/204404803-129c5799-9821-48df-8baf-761c769084fd.png)|
| :---: | --- |

5. Yellow Virus - Fail

|![image](https://user-images.githubusercontent.com/24238837/204406497-37ca8808-ba34-43c2-8cdd-5e02bd00c235.png)|![image](https://user-images.githubusercontent.com/24238837/204406375-d8b33e47-9e62-4764-9c92-a98bcb79bf57.png)|
| :---: | --- |

6. Blight - Success

|![image](https://user-images.githubusercontent.com/24238837/204408073-026db899-3882-42b6-a588-8c7cb0c9ee82.png)|![image](https://user-images.githubusercontent.com/24238837/204407849-2ea36f32-84ca-45c7-89b4-2c43d720ff7a.png)|
| :---: | --- |

7. Blight - Success

|![image](https://user-images.githubusercontent.com/24238837/204409609-10572cdb-2f60-46f6-b892-2a6f095d14eb.png)|![image](https://user-images.githubusercontent.com/24238837/204408643-ea1ad96b-9dda-4b25-89e6-4534e715dfc7.png)|
| :---: | --- |

8. Yellow Virus - Success

|![image](https://user-images.githubusercontent.com/24238837/204409431-1103a304-592e-482c-9408-d58184f3f51c.png)|![image](https://user-images.githubusercontent.com/24238837/204409130-d49693cc-e2cf-4558-b485-de7faf3e7814.png)|
| :---: | --- |

9. Mosaic Virus - Success

|![image](https://user-images.githubusercontent.com/24238837/204410618-fb238ef7-ef86-4e2b-94b6-a1b938032543.png)|![image](https://user-images.githubusercontent.com/24238837/204410534-c0da2eff-bc49-4176-b599-5e7757f96946.png)|
| :---: | --- |

10. Bacterial Spot - Fail

|![image](https://user-images.githubusercontent.com/24238837/204411239-bea83d3c-b1e5-41ae-be52-63e5756faf3d.png)|![image](https://user-images.githubusercontent.com/24238837/204411109-0942023b-1961-46d7-82ba-a61bc873b639.png)|
| :---: | --- |


