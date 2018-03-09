# Environment Setting

## Anocanda
Anaconda is a full featured Python development IDE that enables large-scale data processing, simplifies package management and deployment.

To download and install Anaconda: https://www.continuum.io/downloads.

## Tensorflow
TensorFlow is an open-source software library for dataflow programming across a range of tasks. Tensorflow is well-known for use in machine learning tasks such as neural networks.

To install Tensorflow:
`$ pip install tensorflow      # Python 2.7; CPU support`
`$ pip3 install tensorflow     # Python 3.n; CPU support`

Despite pip install, one can also use Virtualenv, Docker, or install from source.
For detailed installation instruction, please refer to https://www.tensorflow.org/install/install_mac

## Keras
Keras is an open source neural network library written in Python. It is capable of running on top of TensorFlow and provides a much easier API.

To install Keras:
`sudo pip install keras`

For more detailed installation instruction, please refer to https://keras.io/#installation

## Thunder
Thunder is a modular collection of tools for the analysis of image and time series data in Python. Supports fast and interactive analysis of small, medium, or very large datasets. Runs locally or against a Spark distributed Environment.
All data structures and analyses in Thunder are designed to run identically and with the same API whether local or distributed.

To install Thunder:
`pip install thunder-python`

It is built on numpy, scipy, scikit-learn, and scikit-image, and is compatible with Python 2.7+ and 3.4+

### Loading Thunder

To use thunder on your machine just import the installed thunder package in your code.

`import thunder as td`

We used the thunder extraction library from thunder which has the NMF model that we used to extract the neuron regions.
Use the following command to install the thunder extraction: 
`pip install thunder-extraction`

To use the NMF just import the following:
`pip install thunder-extraction`

Thunder usually doesn't require Spark and can run locally without it, but Spark and Thunder work great together! For this project we are configuring spark engine are running thunder locally on it.
For more details please refer the Spark Documentation:

http://spark.apache.org/docs/latest/

