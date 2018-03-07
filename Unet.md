# Unet for neuron finding

## Preprocessing
### Mask Creation
We extract the coordinates in the JSON file and transform each set of coordinates that belong to a single neuron into a 512*512 matrix, which is referred as a mask.
### Independent Neurons
We removed the overlapping and adjacent pixels that belong to different neurons so that the neurons are independent of each other.
### Combining Image
We sum up all masks in order to combine all images of each neuron into a single image. For the training images, we first transform each tiff image into an np array, and then sum up all np arrays which are created from images belong to a single folder. In total, our training set contains 19 samples, each of which consists of a single input image and a mask.
### Sample image for training
The pictures show one sample of image and mask created in the preprocessing process.
![](https://github.com/dsp-uga/Canady/blob/Ailing/intermediate%20output/mask.png)

## Unet model

## Other model we tried
### Tensorflow Unet
We also tried to implement the built-in unet in Tensorflow as our baseline model. The documentation can be found here http://tf-unet.readthedocs.io/en/latest/usage.html.
However, we are not able to change the exact architecture under the hood, so we went into an issue that the size of the output image is 472*472 which is inconsistent with the original image. We did not use this model in the end.

## Reference
The major reference of our Unet model is https://arxiv.org/pdf/1707.06314.pdf
