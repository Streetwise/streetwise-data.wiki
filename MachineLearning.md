A custom siamese neural network based on VGG19 [1] is trained to be able to estimate which one of two places, represented by a picture taken in that place, is perceived as being safer.

## Model
The described model has been implemented using the [Keras API](https://keras.io/) with [Tensorflow](https://www.tensorflow.org/) backend, and crowd-sourced data from Place Pulse 2.0 [2], using images from [Mapillary](https://www.mapillary.com/) and [Google Streetview](https://www.google.com/streetview/).

The model is a siamese convolutional network, where the two branches correspond to the architecture of VGG19, pre-trained on [Imagenet](http://www.image-net.org/) [3]. The architecture of the network is the following, and it outputs the probability that the image input in the top branch is safer than the other, and vice-versa.

[[https://github.com/Streetwise/sw-data/blob/master/network_arch.jpg|Network architecture]]

The training consisted in a warm-up and a fine-tuning of the proposed network. In the warm-up phase, the last 4 layers of the network (Conv2D, Conv2D, MaxPool and Dense) were trained with a high learning rate (lr=0.02) and relatively big batch size (batch size = 64), with the VGG19 branches frozen. This was followed by a 20 epochs training of the complete network, including both VGG19 branches, with a lower learning rate (lr=0.000001) and a smaller batch size (batch size = 16).

## Preliminary Results

An accuracy of 65.5% was obtained on the validation set, with a loss of 0.6400, using a training set composed of 84384 image comparisons (after some data augmentation using images flipping) and a validation set with 10547 image comparisons, each of which containing at least one image that was never seen before in the training set. 

Further image augmentation techniques are being tested to see if they can provide an improvement in the accuracy of the model.

## References
[1] Simonyan, K., & Zisserman, A. (2014). Very deep convolutional networks for large-scale image recognition. arXiv preprint arXiv:1409.1556.

[2] Dubey, A., Naik, N., Parikh, D., Raskar, R., & Hidalgo, C. A. (2016, October). Deep learning the city: Quantifying urban perception at a global scale. In European conference on computer vision (pp. 196-212). Springer, Cham.

[3] Deng, J., Dong, W., Socher, R., Li, L. J., Li, K., & Fei-Fei, L. (2009, June). Imagenet: A large-scale hierarchical image database. In 2009 IEEE conference on computer vision and pattern recognition (pp. 248-255). Ieee.