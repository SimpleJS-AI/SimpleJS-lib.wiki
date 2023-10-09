The library includes two different learning algorithms. Backpropagation is used for supervised learning, while the genetic Algorithm can be implemented for projects needing unsupervised methods. Everything uses the structure of a Feed Forward Neural Network.

## Neural Network
A Neural Network can be defined by using the Class ```NeuralNetwork```. The Constructor of this class needs the following values in the following order:
|Parameter|Description|optional|Default|
|---|---|---|---|
|input|Size of the input layer|no|
|hidden|Size of the hidden layer|no|
|output|Size of the output layer|no|
|lr|Learning rate|yes|0.1

This Class has the following usable Methods:
|Method|Description|Return value|First Parameter|Second Parameter|
|---|---|---|---|---|