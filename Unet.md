# Unet for neuron finding
Unet is a deep learning network that can be trained end-to-end from very few images and outperformed its prior state of the art models in the field of biomedical image segmentation.
## Preprocessing
### Mask Creation
We extract the coordinates in the JSON file and transform each set of coordinates that belong to a single neuron into a 512*512 matrix, which is referred as a mask.
### Independent Neurons
We removed the overlapping and adjacent pixels that belong to different neurons so that the neurons are independent of each other.
### Combining Image
We sum up all masks in order to combine all images of each neuron into a single image. For the training images, we first transform each tiff image into an np array, and then sum up all np arrays which are created from images belong to a single folder. In total, our training set contains 19 samples, each of which consists of a single input image and a mask.
### Normalizing Image
We normalize the images by subtracting them by mean and dividing by standard deviation
### Sample image for training
The pictures show one sample of image and mask created in the preprocessing process.
![](https://github.com/dsp-uga/Canady/blob/Ailing/intermediate%20output/mask.png)

## Unet model
We built our Unet model using Keras functional API which is based on the research paper 'U-Net: Convolutional Networks for Biomedical Image Segmentation' by Ronneberger et al.[2], we added a few modification, which are, adding dropout layers in each block of Unet to avoid overfitting and adding batch normalization layer after each convolution layers to control large shift in data points. The strategy to add batch normalization and dropout is inspired from the paper 'Fast, Simple Calcium Imaging Segmentation with Fully Convolutional Networks' by Klibisz et al.[1]

## Other model we tried
### Tensorflow Unet
We also tried to implement the built-in unet in Tensorflow as our baseline model. The documentation can be found here http://tf-unet.readthedocs.io/en/latest/usage.html.
However, we are not able to change the exact architecture under the hood, so we went into an issue that the size of the output image is 472*472 which is inconsistent with the original image. We did not use this model in the end.

## Reference
[1] Fast, Simple Calcium Imaging Segmentation with Fully Convolutional Networks https://arxiv.org/pdf/1707.06314.pdf
[2] U-Net: Convolutional Networks for Biomedical Image Segmentation https://arxiv.org/abs/1505.04597