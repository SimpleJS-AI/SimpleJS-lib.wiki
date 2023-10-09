The library includes two different learning algorithms. Backpropagation is used for supervised learning, while the genetic Algorithm can be implemented for projects needing unsupervised methods. Everything uses the structure of a Feed Forward Neural Network.

## Neural Network & Backpropagation
A Neural Network can be defined by using the Class ```NeuralNetwork```. The Constructor of this class needs the following values in the following order:
|Parameter|Description|optional|Default|
|---|---|---|---|
|input|Size of the input layer|no|
|hidden|Size of the hidden layer|no|
|output|Size of the output layer|no|
|lr|Learning rate|yes|0.1|

This Class has the following usable Methods:
|Method|Description|Return value|First Parameter|Second Parameter|
|---|---|---|---|---|
|ff|Feed Forward Algorithm. Calculates the Output based on Inputs and the Weights. The Output gets returned. It needs the Inputs. With using the debug mode, more values and intermediate steps will be returned|Array[...number]|input : Array[...number]|debug = false : boolean (optional)|
|bp|Backpropagation Algorithm that trains the Neural Network by tuning the Weights. As Parameters are input and the corresponding desired output needed. It returns just debug data.|Array[...any]|input : Array[...number]|desired_output : Array[...number]|

## Genetic Algorithm
The genetic Algorithm can be defined by using the Class ```GeneticAlgorithm```. The Constructor of this class needs the following values in the following order:
|Parameter|Description|optional|Default|
|---|---|---|---|
|populationSize|Size of the Population|no|
|nnInput|Size of the input layer of the Neural Network|no|
|nnHidden|Size of the hidden layer of the Neural Network|no|
|nnOutput|Size of the output layer of the Neural Network|no|
|nnLr|Learning rate of the Neural Network|yes|0.1|
|objClass|Class that is used for the Object an Individual is based on|no|
|...args|Parameters for the Constructor defining the Object of an Individual|yes|

This Class has the following usable Methods:
|Method|Description|Return value|First Parameter|
|---|---|---|---|
|setThreshold|For setting the Threshold. The Threshold is used in the Selection process||threshold : number|
|setLr|For setting the genetic Learning Rate. By default, the genetic Learning Rate equals the Learning Rate of the Neural Network. The genetic Learning Rate is used in the Mutation process||lr : number|
|get|Returns the Object of the by the index selected Individual|object|index : number|
|getFittest|Returns the fittest (highest Fitness value) Individual of the current population|Individual|
|forEach|overwrites the original ForEach function. Applies some Function to every Individual's Object||func : function|
|evolve|trains the Population by generating a new generation based on Selection, Crossover and Mutation||newSize = this.populationSize : number (optional)

### Individual
A genetic Population is made out of Individuals. An Individual is defined by the Class ```Individual```. By using the ```get``` or ```getFittest``` Methods of the genetic Algorithm, Individual Objects can be obtained. The Individuals contain the following useful, usable variables: (These Variables should not be changed)
|Variable|Description|Type|
|---|---|---|
|objClass|Class of the assigned Object|function|
|args|Array of every Argument used for the Object|Array[...any]|
|nn|Neural Network from the Individual|NeuralNetwork|
|fitness|Fitness value from the Individual|number|
|obj|The Object where the Individual is based of|object|

The following Method allows the fitness value to be changed:
|Method|Return value|First Parameter|
|---|---|---|
|setFitness||fitnessValue : number|