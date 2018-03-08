# Thunder-project/Thunder-extraction

It is a special feature extraction tool which we are using in this project for neuron segmentation.
Source or feature extraction is the process of identifying spatial features of interest from data that varies over space and time. It can be either unsupervised or supervised, and is common in biological data analysis problems, like identifying neurons in calcium imaging data.

## Setting up Thunder Extraction
To install thunder-extraction on your machine run the following commands to install:

`pip install thunder-extraction`

Then you can just import your NMF library from thunder by using the following code:

`import thunder as td`

`from extraction import NMF`

* NMF Function and Variable

 
## NMF
Basically we are using NMF (Non-Negative Matrix Factorization) in our project code which is basically to ind two non-negative matrices:
(W, H) whose product approximates the non- negative matrix X. This factorization can be used for example for dimensionality reduction and feature extraction.

Let matrix V be the product of the matrices W and H,

V=W*H

Matrix multiplication can be implemented as computing the column vectors of V as linear combinations of the column vectors in W using coefficients supplied by columns of H. That is, each column of V can be computed as follows:

V(i)=W*h(i)

where V(i) is the i-th column vector of the product matrix V and h(i) is the i-th column vector of the matrix H.

[Git-hub Project Thunder Extraction](https://github.com/thunder-project/thunder-extraction)

[NMF-Wikipedia](https://en.wikipedia.org/wiki/Non-negative_matrix_factorization)
