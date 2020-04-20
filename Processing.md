To prepare the images for the machine learning process, the following steps need to be performed:

1. Resize the images to 224x224
2. Convert them from BRG to RGB

To achieve that, functions from [OpenCv](https://pypi.org/project/opencv-python/) are used. 

Moreover, it is necessary to have a register of which image was perceived as safer in a pairwise comparison. 
