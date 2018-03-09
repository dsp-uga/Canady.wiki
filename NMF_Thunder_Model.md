## Usage

Basic work flow include: 

`importing thunder-loading dataset-creating algorithm model-fitting model-transform model-storing the output`

Example:

`from extraction import NMF`

`model=algorithm.fit(train)`

`output=model.transform(test)`

where `train`=training data and`test`=testing data

## Creating the Model

`NMF(k=5, max_iter=20, max_size='full', min_size=20, percentile=95, overlap=0.1)`

where,the algorithm takes the following parameters.
`k` number of components to estimate per block

`max_size` is maximum size of each region

`min_size` is minimum size for each region

`max_iter` is maximum number of algorithm iterations

`percentile`is value for thresholding (higher means more thresholding)

`overlap` is value for determining whether to merge (higher means fewer merges)

Now once the algorithm is created we fit our data into the above define algorithm

`model = algorithm.fit(data, chunk_size=(50,50))`

where `chunk_size`  is the size of each chunk in pixels, and padding is the amount by which to pad the chunks in each dimension. 

Once the model is trained on the given algorithm the data is then passed into `jsonString` to store the output in the desired format.

Also, the above code was processed for Multiple Dataset whose code is being available in Master Branch.

## Tunning the Model

Once the model was trained, the results were calculated and efficiency was tested.
In order to make the output more efficient we tried to play with various parameters of the model on each individual dataset such that we can get a better values for each particular set of parameters.
The research includes the following:

![](https://github.com/dsp-uga/Canady/blob/Hiten/data_analysis)

[Reference](https://github.com/thunder-project/thunder-extraction)

