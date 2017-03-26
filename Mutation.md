[Mutation](https://en.wikipedia.org/wiki/Mutation_(genetic_algorithm)) is an important aspect of genetic algorithms. Without any mutation, there is low probability of improvement. Mutating will change the bias or weights in neural networks, changing the output of the neural network. It can have a positive, but also a negative effect on the outcome of the neural network. However, one of the [guidelines](https://en.wikipedia.org/wiki/Genetic_algorithm#Selection) of genetic algorithms is too make sure that only the positive effects will be carried on.

> **Important! When mutating networks, please do `network.setOptimize(false)`, this carries through changes!**

# Methods

At the moment, there are 7 built-in mutation methods:

Name | Action | Availability 
---- | ------ | ------------
[SWAP_WEIGHT](https://github.com/wagenaartje/gynaptic/wiki/Mutation.SWAP_WEIGHT) | Swaps two random connection weights | `Neuron`, `Layer`, `Network`, `Brain`
[SWAP_BIAS](https://github.com/wagenaartje/gynaptic/wiki/Mutation.SWAP_BIAS) | Swaps two random neuron biases | `Layer`, `Network`
[MODIFY_RANDOM_WEIGHT](https://github.com/wagenaartje/gynaptic/wiki/Mutation.MODIFY_RANDOM_WEIGHT) | Modifies a randomly selected connection weight | `Neuron`, `Layer`, `Network`, `Brain`
[MODIFY_RANDOM_BIAS](https://github.com/wagenaartje/gynaptic/wiki/Mutation.MODIFY_RANDOM_BIAS) | Modifies a randomly selected neuron bias | `Neuron`, `Layer`, `Network`
[MODIFY_CONNECTIONS](https://github.com/wagenaartje/gynaptic/wiki/Mutation.MODIFY_CONNECTIONS) | Adds or removes a random connection in a network<sup>1</sup> | `Network`, `Brain`
[MODIFY_NODES](https://github.com/wagenaartje/gynaptic/wiki/Mutation.MODIFY_NODES) | Adds or removes a random node/neuron<sup>2</sup> | `Network`, `Brain`
[MODIFY_SQUASH](https://github.com/wagenaartje/gynaptic/wiki/Mutation.MODIFY_SQUASH) | Modifies the squash of a randomly selected neuron | `Neuron`, `Layer`, `Network`
[MUTATE_NODES](https://github.com/wagenaartje/gynaptic/wiki/Mutation.MUTATE_NODES) | Mutates a node in a brain | `Brain`

<sub><sup><sup>1</sup> if a neuron is left with no input connection by this method, the neuron will be removed from the network!</sup></sub>

<sub><sup><sup>2</sup> connects 'Layer.connectionType.ALL_TO_ALL' This method does not work on layers and neurons because the neuron has to be connected to some other neuron or layer. </sup></sub>

***

# Usage
These methods can be executed on individual `Neurons`, `Layers` and `Networks`. Keep in mind that some methods don't work on certain neural objects. The main function looks like this:

```javascript
object.mutate(METHOD); // METHOD is optional, default is Methods.Mutation.MODIFY_RANDOM_WEIGHT;
```

###### networks
```javascript
var network = new Architect.Perceptron(2,4,2);
network.clear();
network.mutate(Methods.Mutation.SWAP_BIAS);
```

###### layers
```javascript
var layer = new Layer(4);
layer.clear();
layer.mutate(Methods.Mutation.SWAP_WEIGHT);
```
###### neurons
```javascript
var neuron = new Neuron();
neuron.clear();
neuron.mutate(Methods.Mutation.MODIFY_RANDOM_WEIGHT);
```