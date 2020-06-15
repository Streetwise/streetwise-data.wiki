# Image filtering to target requirements of Campaigns
Given the specific image requirements for the campaign _«In welcher Umgebung würdest du dich lieber aufhalten?»_, an image pre-processing step was followed aiming to improve the image quality. The process consisted of the following main steps:

1. Definition of Geohashes at a lower granulation level.
2. Blurriness filtering
3. Brightness filtering
4. Vehicle detection.

## Definition of Geohashes at a lower granulation level
To avoid the inclusion of pictures taken from roads and increase the number of situations in parks, pedestrian areas, Geohashes of level 7 were used, specifically to target areas containing images with the aforementioned situations. Examples of level geohashes are `u0mgtj8`, `u0qj6vv`, and `u0qh3g2`

## Blurriness filtering
Based on the proposal of  [ Adrian Rosebrock](https://www.pyimagesearch.com/2015/09/07/blur-detection-with-opencv/), a Laplacian operator implemented in OpenCV was used to determine the level of blurriness of an image. As proposed by Rosebrock, a threshold to differentiate blurry and non-blurry images was defined, based on the images retrieved from Mapillary. It was found that a threshold of 500 was suitable for our goals. Lower values will increase the incidence of blurry images and a higher one will filter out more usable images.

## Brightness filtering 
Based on the implementation of user [imneonizer](https://github.com/imneonizer/How-to-find-if-an-image-is-bright-or-dark/blob/master/calculate_brightness.py) which consists of selecting regions of images to pickup the brightness level and finally averaging those value will give the average brightness level of the image, the function `def isDark(img,threshold)` was written. The threshold of 60 used to discriminate bright and dark pictures was selected, based on an image sample obtained from capillary. As in the previous case, this value has to be adjusted according to the data sources.

## Vehicle detection
As a way of avoiding pictures with high number of vehicles, object identification algorithms were used. The function `def hasVehicles(image_name)` was written using the implementation of [Moses Olafenwa](https://towardsdatascience.com/object-detection-with-10-lines-of-code-d6cb4d86f606). For our case, we decided to detect if an image as cars, trucks, buses, and train, which are considered as vehicles. If an image has more than 3 vehicles, then that image is discarded.  Moreover, the count of vehicles was done only when the probability that it is indeed a vehicle, is greater than 60%. This value was chosen once again on the behavior of a test dataset. 

A number lower than 3 will filter out many more images. And a probability lower than 60% will as well have the same result.

Finally, images meeting the aforementioned criteria were the ones kept and registered in the CSV file.