## Overview

This is a library of Mathematica code to support my interests in machine vision.

It has been used to support a number of experiments, the most interesting of which are the face recognition system, and it has also been used to build a self driving lego EV3 robot.

# Demos:

[Face Recognition](https://www.youtube.com/watch?v=TdRtUnSppB0)

[EV3 Self Driving Robot](https://www.youtube.com/watch?v=DCad82UdDFA)

Codebase has an MIT open source license. The library makes it straightforward to design and train your own
neural nets. The main structure of the library is quite modular so it should be relatively straightforward to
add your own layer types. The codebase is a little "scruffy" in places, so please bear in mind it has been developed
for personal use, and is in need of a little maturing in places. I welcome constructive feedback, and welcome any support
in growing this into a proper open source project.

It runs just on the CPU, and back of the envelope calculations suggest performance of around 1GFLOPS which suggests quite
good efficiency. It does not run on a GPU (at present), so in its current form is probably not suitable for training up
the ImageNet database for example. However, the codebase is very small, most of the code is in two files comprising around 600 lines of code. So ability to easily introduce changes and add to the system has been prioritised over high performance on GPU's.
