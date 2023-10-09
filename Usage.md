The library includes two different learning algorithms. Backpropagation is used for supervised learning, while the genetic Algorithm can be implemented for projects needing unsupervised methods. Everything uses the structure of a Feed Forward Neural Network.

## Neural Network & Backpropagation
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
|ff|Feed Forward Algorithm. Calculates the Output based on Inputs and the Weights. The Output gets returned. It needs the Inputs. With using the debug mode, more values and intermediate steps will be returned|Array[...number]|input : Array[...number]|debug = false : boolean (optional)|
|bp|Backpropagation Algorithm that trains the Neural Network by tuning the Weights. As Parameters are input and the corresponding desired output needed. It returns just debug data.|Array[...any]|input : Array[...number]|desired_output : Array[...number]|

## Genetic Algorithm
