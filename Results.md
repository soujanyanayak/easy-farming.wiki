We trained Leaf model for 600 epochs and disease model for 3500 epochs on Google Cloud via Google Compute Engine with 1 GPU.


# Tensor Board Results of collab training for Plant Leaf detection

Average Precision is increasing with epochs, but there are many highs and lows, this could be due to inadequate data.
Learning rate varies with epochs but after 350 epochs the learning rate is consistently increasing.
Epoch Loss is decreasing for training as epochs increase but the validation doesn’t decline with same slope as Learning. This could be due to diversity of training data set is not enough for validation.

* det_loss: 1.3128
* cls_loss: 0.8261
* box_loss: 0.0097
* reg_l2_loss: 0.0668
* loss: 1.3796

AP

![image](https://user-images.githubusercontent.com/24238837/204421659-0556df4f-f6aa-4043-861f-4791bead4008.png)

AP50

![image](https://user-images.githubusercontent.com/24238837/204421769-318f9dd0-8401-44de-8d63-5d593baea6a0.png)

AP75

![image](https://user-images.githubusercontent.com/24238837/204421924-c08f7dc5-9947-4d37-bb01-f4a7a77f9e71.png)

APm

![image](https://user-images.githubusercontent.com/24238837/204422307-f28a4f5c-026b-4f7a-8b62-ade485441ca4.png)

Epoch Learning Rate

![image](https://user-images.githubusercontent.com/24238837/204422043-bfc9a0b0-cbdd-44ae-92aa-7cbb7277619a.png)

Epoch Loss

![image](https://user-images.githubusercontent.com/24238837/204421242-91c0a8ff-46e0-4f1d-acf5-ab348cdf75ff.png)

Evaluation Loss

![image](https://user-images.githubusercontent.com/24238837/204422200-0f034b03-1f56-45b0-9a32-38803a69c4ca.png)

# Tensor Board Results of collab training for Plant disease detection

Average precision is not varying much after initial increase.
Learning rate has lot of highs and lows and is not as expected. This could be due to the amount of data we chose for training being very less.
Epoch  loss sees steady decline for training unlike validation. This could be again due to inadequate diversity in data of training or overfitting. But most likely later as the data set was very small.

* det_loss: 2.2799
* cls_loss: 1.5127
* box_loss: 0.0153
* reg_l2_loss: 0.0620
* loss: 2.3419

AP

![image](https://user-images.githubusercontent.com/24238837/204423346-274234e3-0f55-4d4b-a478-380e18b3ccba.png)

AP50

![image](https://user-images.githubusercontent.com/24238837/204423430-8e67b005-4de9-4494-be53-e747c3c46e4b.png)

AP75

![image](https://user-images.githubusercontent.com/24238837/204423685-0901e4d6-46ae-46cf-be9d-6611ecbd9fc2.png)

APm

![image](https://user-images.githubusercontent.com/24238837/204423754-814ea955-bf6c-461f-955e-e48c087cc939.png)

Epoch Learning Rate

![image](https://user-images.githubusercontent.com/24238837/204423829-336adfb5-d95c-447d-9273-3548fd38c181.png)


Epoch Loss

![image](https://user-images.githubusercontent.com/24238837/204423104-ed7654b3-adac-498f-a56c-81680777770b.png)


