# Unet
We have the following files dedicated to our unet code.
* dataToNpArray : This python file allows creating a numpy array file to store the images as numpy arrays which saves us a lot of space and computation time.
This file takes 3 arguments, path to images, path to mask images and path to save results.
example: 

```
$ python3 dataToNpArray --image_path \home\user\data\images --mask_path \home\user\data\masks  --save_path \home\user\results\
```

* independent neurons.py : This program removes the overlapping neuron coordinates, creates a mask from coordinates and a combined image from all images of dataset. The path is to be changed in the python file
```
$ python3 independent neurons.py
```
* unet_model.py : This is the unet model that we created and is called by our unet.py program to fit the parameters.

* unet.py : This is our main unet program file that takes 4 argument.
1) mode : "train" to train the model, "predict" to generate predicted mask for image
2) image_path: path to images
3) mask_path: path to mask images (optional)
4) save_path: Either to save trained model or predicted mask

```
$ python3 unet.py --mode train --image_path \home\user\data\images --mask_path \home\user\data\masks  --save_path \home\user\results\
```

# NMF:
* NMF_CombinedDataset: Gets neuron coordinate regions of all test dataset at once.
* NMF_SingleDataset: Gets neuron coordinate regions of a single dataset at a time