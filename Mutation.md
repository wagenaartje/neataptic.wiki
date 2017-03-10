[Mutation](https://en.wikipedia.org/wiki/Mutation_(genetic_algorithm)) is an important aspect of genetic algorithms. Without any mutation, there is low probability of improvement. Mutating will change the bias or weights in neural networks, changing the output of the neural network. It can have a positive, but also a negative effect on the outcome of the neural network. However, one of the [guidelines](https://en.wikipedia.org/wiki/Genetic_algorithm#Selection) of genetic algorithms is too make sure that only the positive effects will be carried on.

> Important! When mutating networks, please do `network.setOptimize(false)`, this carries through changes!

# Methods

At the moment, there are 6 built-in mutation methods:
#### SWAP_WEIGHT
```javascript
Mutate.SWAP_WEIGHT
```
Swaps two random weights.

Works on `Neuron`, `Layer` and `Network`.
#### SWAP_BIAS
```javascript
Mutate.SWAP_BIAS
```
Swaps to random biases.

Works on `Layer` and `Network`.
#### MODIFY_RANDOM_WEIGHT
```javascript
Mutate.MODIFY_RANDOM_WEIGHT
```
Modifies a randomly selected connection weight by a random configurable amount.
Works on `Neuron`, `Layer` and `Network`.
#### MODIFY_RANDOM_BIAS
```javascript
Mutate.MODIFY_RANDOM_BIAS
```
Modifies a randomly selected neuron bias by a random configurable amount.

Works on `Neuron`, `Layer` and `Network`.
#### MODIFY_CONNECTIONS 
```javascript
Mutate.MODIFY_CONNECTIONS; // adds or removes a random connection
```
Adds or removes a random connection in a network. Could possibly create memory networks or liquid networks. If a neuron is left with no input connection by this method, the neuron will be removed from the network!

Works on `Network`.

> This method does not work on layers and neurons because a connection object is referenced at two places; if a connection gets removed from a layer or neuron, the other end of that connection still exists somewhere. Working on a workaround.

#### MODIFY_NEURONS
(not working for Neurons and Layers yet)
```javascript
Mutate.MODIFY_NEURONS
```
Adds or removes a random neuron, connects 'Layer.connectionType.ALL_TO_ALL'. 

Works on `Network`.

> This method does not work on layers and neurons because the neuron has to be connected to some other neuron or layer. 

***

# Usage
These methods can be executed on individual `Neurons`, `Layers` and `Networks`. Keep in mind that some methods don't work on certain neural objects. The main function looks like this:

```javascript
object.mutate(METHOD); // where METHOD is optional, default is Mutate.MODIFY_RANDOM_WEIGHT;
```

###### networks
Accepted mutation methods: `ALL`

```javascript
var network = new Architect.Perceptron(2,4,2);
network.clear();
network.mutate(Mutate.SWAP_BIAS);
```

###### layers
Accepted mutation methods: `ALL`

```javascript
var layer = new Layer(4);
layer.clear();
layer.mutate(Mutate.SWAP_WEIGHT);
```
###### neurons
Accepted mutation methods: `ALL but Mutate.SWAP_BIAS`
```javascript
var neuron = new Neuron();
neuron.clear();
neuron.mutate(Mutate.MODIFY_RANDOM_WEIGHT);
```