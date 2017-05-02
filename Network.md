Networks are very easy to create. All you have to do is specify an `input` size and an `output` size.

```javascript
// Network with 2 input neurons and 1 output neuron
var myNetwork = new Network(2, 1);
```

And if you want to create a layered network, use:

```javascript
// Network with 3 input neurons, 2 hidden layers with 2 hidden neurons each and 4 output neurons
var myNetwork = new Architect.Perceptron(3, 2, 2, 4);
```

Network properties:

Property | contains 
-------- | --------
input    | input size
output   | output size
nodes    | array of nodes
connections | array of connections
gates | array of gated connections
selfconns | array of activated self connections


## train
The train method allows you to train your network with given parameters. It also has an option for [cross-validation](https://en.wikipedia.org/wiki/Cross-validation_(statistics)).

```javascript
myNetwork.train(set, options)
```

Where set is an error containing objects in the following way: `{ input: [input(s)], output: [output(s)] }. So for example, this is how you would train an XOR:

```javascript
var network = new Architect.Perceptron(2,4,1);

// Train the XOR gate
network.train([{ input: [0,0], output: [0] },
               { input: [0,1], output: [1] },
               { input: [1,0], output: [1] },
               { input: [1,1], output: [0] }]);

network.activate([0,1]); // 0.9824...
```

However, options allow you to finetune the training process:

* **log**. If set to `n`, will output every `n` iterations (`log : 1` will log every iteration)
* **error**. The target error to reach, once the network falls below this error, the process is stopped. Default: `0.005`
* **cost**. The cost function to use. See [cost methods](https://github.com/wagenaartje/neataptic/wiki/Cost). Default: `Methods.Cost.MSE`
* **rate**. Sets the learning rate of the backpropagation process. Default: `0.3`.
* **shuffle**. When set to `true`, will shuffle the training data every iteration. A good option to use if your network is performing less in cross validation than in the real training set. Default: `false`
* **iterations**. Sets the amount of iterations the process will maximally run, even when the target error has not been reached. Default: `NaN`
* **clear**. If set to `true`, will clear the network after every activation. This is useful for training [LSTM](https://github.com/wagenaartje/neataptic/wiki/Architect#lstm)'s, more importantly for timeseries prediction. Default: `false`

So this setup will train until the error of `0.0001` is reached or if the iterations hit `1000`. It will log the status every iteration as well. The rate has been lowered to `0.2`.

```javascript
var network = new Architect.Perceptron(2,4,1);

// Train the XNOR gate
network.train([
                { input: [0,0], output: [1] },
                { input: [0,1], output: [0] },
                { input: [1,0], output: [0] },
                { input: [1,1], output: [1] }
              ],
              {
                 log: 1,
                 iterations: 1000,
                 error: 0.0001,
                 rate: 0.2
              });

```

The last option is the **crossValidate** option, which will validate if the network also performs well enough on a non-trained part of the given set. Options:

* **crossValidate.testSize** sets the amount of test cases that should be assigned to cross validation. If set to `0.4`, 40% of the given set will be used for cross validation.
* **crossValidate.testError** sets the target error of the validation set.

So an example of cross validation would be:

```javascript
var network = new Architect.Perceptron(2,4,1);

// Train the XNOR gate
network.train([
                { input: [0,0], output: [1] },
                { input: [0,1], output: [0] },
                { input: [1,0], output: [0] },
                { input: [1,1], output: [1] }
              ],
              { crossValidate : {
                                  testSize: 0.4, 
                                  testError: 0.02
                                 }
              });
```

PS: don't use cross validation for small sets, this is just an example!

## activate
Activates the network. It will activate all the nodes in activation order and produce an output. 

``` javascript
// Create a network
var myNetwork = new Network(3, 2);

myNetwork.activate([0.8, 1, 0.21]); // gives: [0.49, 0.51]
```

## propagate
This function allows you to teach the network. If you want to do more complex training, use the `network.train()` function.

```javascript
var myNetwork = new Network(1,1);

// This trains the network to function as a NOT gate
for(var i = 0; i < 1000; i++){
  network.activate([0]);  
  network.propagate(0.2, [1]);

  network.activate([1]); 
  network.propagate(0.3, [0]);
}
```

The above example teaches the network to output `[1]` when input `[0]` is given and the other way around. Main usage:

```javascript
network.activate(input);
network.propagate(learning_rate, desired_output);
```

## merge
The merge functions takes two networks, the output size of `network1` should be the same size as the input of `network2`. Merging will always be one to one to conserve the purpose of the networks. Usage:

```javascript
var XOR = Architect.Perceptron(2,4,1); // assume this is a trained XOR
var NOT = Architect.Perceptron(1,2,1); // assume this is a trained NOT

// combining these will create an XNOR
var XNOR = Network.merge(XOR, NOT);
```

## connect
Connects two nodes in the network:

```javascript
myNetwork.connect(myNetwork.nodes[4], myNetwork.nodes[5]);
```

## remove
Removes a node from a network, all its connections will be redirected. If it gates a connection, the gate will be removed.

```javascript
myNetwork = new Architect.Perceptron(1,4,1);

// Remove a node
myNetwork.remove(myNetwork.nodes[2]);
```
## disconnect
Disconnects two nodes in the network:

```javascript
myNetwork.disconnect(myNetwork.nodes[4], myNetwork.nodes[5]);
// now node 4 does not have an effect on the output of node 5 anymore 
```

## gate
Makes a network node gate a connection:

```javascript
myNetwork.gate(myNetwork.nodes[1], myNetwork.connections[5]
```

Not the weight of connection 5 is multiplied with the activation of node 1!

## ungate
Removes a gate from a connection:

```javascript
myNetwork = new Architect.Perceptron(1, 4, 2);

// Gate a connection
myNetwork.gate(myNetwork.nodes[2], myNetwork.connections[5]);

// Remove the gate from the connection
myNetwork.ungate(myNetwork.connections[5]);
```

## mutate

Mutates the network. See [Methods/Mutation](https://github.com/wagenaartje/neataptic/wiki/Mutation).

## toJSON/fromJSON

Networks can be stored as JSON's and then restored back:

```js
var exported = myNetwork.toJSON();
var imported = Network.fromJSON(exported);
```

`imported` will be a new instance of `Network` that is an exact clone of `myNetwork`.


## crossOver

Creates a new 'baby' network from two parent networks. Networks are not required to have the same size, however input and output size should be the same!

```javascript
// Initialise two parent networks
var network1 = new Architect.Perceptron(2, 4, 3);
var network2 = new Architect.Perceptron(2, 4, 5, 3);

// Produce an offspring
var network3 = Network.crossOver(network1, network2);
```

## set
Sets the properties of all nodes in the network to the given values, e.g.:

```javascript
var network = new Architect.Random(4, 4, 1);

// All nodes in 'network' now have a bias of 1
network.set({bias: 1});
```

## clear
Clears the context of the network. Useful for predicting timeseries with LSTM's. `clear()` has little to no effecton regular NN, use on RNN's!
