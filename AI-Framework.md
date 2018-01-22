# Possible choices

* Keras
* MXnet
* Caffe

These libraries are three of the most popular python libraries for deep learning. They have been chosen as a starting point because of this [pyimagesearch](https://www.pyimagesearch.com/2016/06/27/my-top-9-favorite-python-deep-learning-libraries/) article.

## Keras

### Description
From Keras' [homepage](https://keras.io/) 

Keras is a high-level neural networks API, written in Python and capable of running on top of TensorFlow, CNTK, or Theano. It was developed with a focus on enabling fast experimentation. Being able to go from idea to result with the least possible delay is key to doing good research.

Use Keras if you need a deep learning library that:

* Allows for easy and fast prototyping (through user friendliness, modularity, and extensibility).
* Supports both convolutional networks and recurrent networks, as well as combinations of the two.
* Runs seamlessly on CPU and GPU.

### Keras for predicting images

Images are used in many examples in Keras, and should be pretty straightforward. Some examples:

[MNIST Handwritten Digit Recognition in Keras](https://nextjournal.com/gkoehler/digit-recognition-with-keras)

[MNIST with Keras Github (99.25% accuracy)](https://github.com/hwchong/MNIST_DRAW/blob/master/Training/notebooks/Keras-1.2.2-mnist-cnn.ipynb)

### Keras and timeseries

Keras has great support for Recurrent neural networks and Long-short term memory(LSTM) model. An example:

[Multivariate Time Series Forecasting with LSTMs in Keras](https://machinelearningmastery.com/multivariate-time-series-forecasting-lstms-keras/)

## Caffe

### Description

CAFFE (Convolutional Architecture for Fast Feature Embedding) is a deep learning framework, originally developed at UC Berkeley. It is open source, under a BSD license. It is written in C++, with a Python interface. (From [wikipedia](https://en.wikipedia.org/wiki/Caffe_(software)))


Caffe is currently not supporting Recurrent neural network, (Caffe2 from facebook has included this in april 2017), and is therefore probably not the best match for our project.

## MXnet

### Description
Apache MXNet is a modern open-source deep learning framework used to train, and deploy deep neural networks. It is scalable, allowing for fast model training, and supports a flexible programming model and multiple languages (C++, Python, Julia, Matlab, JavaScript, Go, R, Scala, Perl, Wolfram Language)

The MXNet library is portable and can scale to multiple GPUs[1] and multiple machines. MXNet is supported by major Public Cloud providers including AWS[2] and Azure.[3] Amazon has chosen MXNet as its deep learning framework of choice at AWS. Currently, MXNet is supported by Intel, Dato, Baidu, Microsoft, Wolfram Research, and research institutions such as Carnegie Mellon, MIT, the University of Washington, and the Hong Kong University of Science and Technology. (From [wikipedia](https://en.wikipedia.org/wiki/MXNet))

### MXnet for predicting bitmaps
[MXnet notebooks - MNIST](https://github.com/dmlc/mxnet-notebooks/blob/master/python/tutorials/mnist.ipynb)

### MXnet for timeseries
[MXnet kaggle example](https://github.com/apache/incubator-mxnet/tree/master/example/kaggle-ndsb2)

# Conclusion

After looking at different examples, Keras seems to be a good starting point. It has a relativly simple API and support for all our needs. It can also be run using tensorflow backend. Keras also has many examples for use in Python.

### Other possible framworks

* Torch
* Lasagne
* Theano

