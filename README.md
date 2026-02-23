# deep_learning_shoe_CNN
CNN models for classifying Adidas vs Nike shoes

Deep Learning intro Final
Step 1,2

I wanted to create a convulutional nueral network to classify images into either nike or addidas shoes. I found a data source of a 460 training images and 60 testing images of nike and addidas shoes. I am going to use a standard CNN and then implement a ResNet model to see which is more accurate and a better classifier.

Data source is below.

Ifeanyi Nneji. (2022). Nike,Adidas Shoes for Image Classification Dataset. Kaggle.com. https://www.kaggle.com/datasets/ifeanyinneji/nike-adidas-shoes-for-image-classification-dataset

Step 3 EDA

I was able to preview most of the images as they were not that many. I also learned the classes were very equal. Every image however was very well clean and shaped properly and uniformly. Each file was 256,256,3. So each had 256 pixels in the rows and 256 pixels in the columns and 3 pixels for the RGB(colors).

There was only 460 train and 60 test images. I removed a few outliers and bad photos, saw some converse shoes and some where there were no shoes. and some pixelated photos where you could not make out the shoe.

The classes were perfectly balanced at 50% adidas and 50% and labeled 0 to 1.

It appeared the nike shoe images were more closely centered/correlated to the middle of the image and much darker there. Unfortunately it kept skewing the balance towards nike in the beginning and i wasnt able to get very good training scores in basic CNN.

The test data was even more dramatic where you can see correlation of multiple dark shoes where more like the adidas data set where nike is usually just one often with a white background.

I had to use a number of augmentation steps (flip ,rotate, zoom etc) on the front end to transform the images so it wouldn't force the nike output. These augmentations were also helpful due to limiting size of the data.

I started with a train set and split with validation but since the data was so limited I ended up removing the validation set as I needed it to help the train data learn. If i had to do it again I would have added significantly more photos and blended then split preset train data and test.


step 4 Results and Conclusions

I started with a basic CNN and was only able to reach a accuracy of 65% and area under the curve around 70%. I tried many different augmentaions and filter sizes. I originally had far too many parameters and the model did notlearn well. The biggest improvement in my base CNN was increasing the batch size. I also experiemented with early stoppping on different features loss/accuaray/auc and eventually using validation accuracy.

When I used ResNet the model was much more stable and train and validate data worked well improving almost each epoch. Since resnet has already trained on millions of images it was able to identify nike versus adidas much much better at 73 percent. However removing the validation split the model got really good at understanding the train data and predicted a high of 77% on the unseen test.

I could have tried to download more nike and adidas photos as the dataset wasnt very large the basic CNN model had a really hard time training no matter the hyper parameters. It did help to increasd the batch size.

I also could have ran some loops for batch size, learning rate, and the callback metric to see what each parameter gave the best validation and testing score as well as impleneted some other pre trained CNNs.
