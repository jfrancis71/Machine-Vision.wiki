## Overview

This is a library of Mathematica code to support my interests in machine vision.

It has been used to support a number of experiments, the most interesting of which are the face recognition system, and it has also been used to build a self driving lego EV3 robot.

# Demos:

[Face Recognition](https://www.youtube.com/watch?v=TdRtUnSppB0)

[EV3 Self Driving Robot](https://www.youtube.com/watch?v=DCad82UdDFA)


## Description

Codebase has an MIT open source license. The library makes it straightforward to design and train your own
neural nets. The main structure of the library is quite modular so it should be relatively straightforward to
add your own layer types. The codebase is a little "scruffy" in places, so please bear in mind it has been developed
for personal use, and is in need of a little maturing in places. I welcome constructive feedback, and welcome any support
in growing this into a proper open source project.

It runs just on the CPU, and back of the envelope calculations suggest performance of around 1GFLOPS which suggests quite
good efficiency. It does not run on a GPU (at present), so in its current form is probably not suitable for training up
the ImageNet database for example. However, the codebase is very small, most of the code is in two files comprising around 600 lines of code. So ability to easily introduce changes and add to the system has been prioritised over high performance on GPU's.

## Functionality

(*Layer Types

FullyConnected1DTo1D - Vector of weights required for each neurone in subsequent layer

Convolve2D - Convolves single 2D array to create single 2D array

Convolve2DToFilterBank - Performs several convolutions to create filter bank from single 2D array

FilterBankTo2D - Collapses filter bank to 2D array preserving locality, so single weight for each orginal filter bank

FilterBankToFilterBank - Preserves locality, builds new filter bank. Each new filter requires vector of weights for the previous filter bank

Adaptor2DTo1D - Flattens 2D structure. No weights required. Specify width of orginial 2D structure (so delta signals can be constructed)

ConvolveFilterBankTo2D - Each feature map in the filter bank has its own convolution kernel

ConvolveFilterBankToFilterBank - As ConvolveFilterBankTo2D but applied repeately to build filter bank layer

MaxPoolingFilterBankToFilterBank - 2*2->1*1 downsampling with max applied to filter bank. No parameters

Adaptor3DTo1D - Flattens 3D structure. No weights required. Specify features and width of orginial 3D structure (so delta signals can be constructed)

Softmax - Softmax layer, no weights

Tanh - Simple 1<->1 Non linear layer

ReLU - Rectified Linear Unit layer

Logistic - Logistic Activation layer

PadFilterBank - Padding for filter banks

RNorm - Local contrast normalisation layer

SubsampleFilterBankToFilterBank - subsamples the filter bank by 2.

PadFilter - Padding for filter

MaxConvolveFilterBankToFilterBank - Each filter in the filter bank is convolved with max operation, neighbourhood 1 (ie 1 on either side)

Dropout - Implements dropout

*)

Training is supported by gradient descent, and minibatch gradient descent. In each case, momentum is supported and either classical or Nesterov can be applied.