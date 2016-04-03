MVTools.m
   Contains a number of utility functions. This is widely included by files in the library.

NeuralNetworks
   NeuralNetwork.m
      Provides the overall framework for the neural network infrastructure. Contains algorithms to support gradient descent
      training (including minibatch). Contains knowledge regarding how to propogate information forward through the network
      and backwards through the network (the backpropogation algorithm), and how to combine the gradients in the examples
      to form the overall gradient (for use by gradient descent). The loss functions are defined here, eg the squared error loss function and cross entropy loss. It does not have knowledge of individual layer types, it relies upon NeuralLayers.m to supply this knowledge.

   NeuralLayers.m
      This is where the layer types are defined. Each layer type is expected to supply the knowledge of how to forward propogate the inputs from the previous layer. It should also be able backpropogate the error function across the layer. Each layer needs also needs to be able to use the current neural values along with the error values to compute the gradient for each parameter within that layer. These three functions form the basis of a layer type definition and are required for each layer type. About twenty layer types are currently defined, including the standard non linearities (tanh, relu, sigmoid), the convolutional filter banks and fully connected layers.
      In some cases helper functions are defined, e.g. FullyConnected1DTo1DInit. This would be used when defining a particular neural network, and would create they layer and initialise parameters sensibly (eg using Xavier initialisation).

   Dream.m
      Contains code to determine which pattern maximally activates a chosen neuron. It performs gradient descent on a uniform input pattern where the gradient is backpropogated from that neuron. You could select the final output neuron to
ask what pattern maximally activates the face recognition output neuron for example.
      There is a saliency function, the purpose of which is to ask which parts of a given input are particularly relevant
to the classification decision made.

   FaceRecognition.m
      Various algorithms to run face recognition. 

PGM
   Various object recognition algorithms based on Bayesian graphical models. This code is largely superseded by the neural network code which empirically provides superior performance.

Legology
   Contains files to support controlling the Lego EV3 robot. There is a dependency in the self drive code on NeuralNetwork.m file, which controls the direction of the robot.
