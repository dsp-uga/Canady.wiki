## Test DataSet
There are total 9(test) Dataset which are being evaluated and submitted on AutoLab.

The range of dataset includes:

`neurofinder.00.00`

`neurofinder.00.01`

`neurofinder.01.00`

`neurofinder.01.01`

`neurofinder.02.00`

`neurofinder.02.01`

`neurofinder.03.00`

`neurofinder.04.00`

`neurofinder.04.01`

The above dataset are available on [Neuro Finder website](http://neurofinder.codeneuro.org/)

In each data there are multiple files in form TIFF image, separated into folders, where each folder is a single sample.
Each folder contains a variable number of images; sample 00.00 contains 3,024 images, while sample 00.01 contains 3,048. The image files themselves are numbered, e.g.image00000.tiff, but all the images in a single folder represent the same sample, just taken at different times with different calcium levels. The training labels exist at the sample level, so you’ll use all the images in a single folder to learn the locations of the neurons. Each folder will have a unique sample with unique numbers and positions of neurons.

Along with the data itself, each download includes example loading scripts in `python`, `matlab`, and `javascript`, the source code of which are in this [reposistory](https://github.com/codeneuro/neurofinder-datasets). 

To Load the dataset in our following program we implement the following code:

`data = td.images.fromtif(path='/neurofinder.00.00/images',engine=sc,ext="tiff")`

where `engine=sc` is the spark configuration
`sc` set according to local machine [memory,master]

`tiff` is Tagged Image File Format.


Ref:// Project3 Documentation