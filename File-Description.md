# Unet
We have the following files dedicated to our unet code.
* dataToNpArray : This python file allows creating a numpy array file to store the images as numpy arrays which saves us a lot of space and computation time.
This file takes 3 arguments, path to images, path to mask images and path to save results.
example: 

```
$ python3 dataToNpArray --image_path \home\user\data\images --mask_path \home\user\data\masks  --save_path \home\user\results\
```

* independent neurons.py: This program removes the overlapping neuron coordinates, creates a mask from coordinates and a combined image from all images of dataset. The path is to be changed in the python file
```
$ python3 independent neurons.py
```
