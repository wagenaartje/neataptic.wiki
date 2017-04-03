Networks are very easy to create. All you have to do is specify an `input` size and an `output` size.

```javascript
// Network with 2 input neurons and 1 output neuron
var myNetwork = new Network(2, 1);
```

Network properties:

Property | contains 
-------- | --------
input    | input size
output   | output size
nodes    | array of nodes
connections | array of connections
### activate
Activates the network. It will activate all the nodes in activation order and produce an output. 

``` javascript
// Create a network
var myNetwork = new Network(3, 2);

myNetwork.activate([0.8, 1, 0.21]); // gives: [0.49, 0.51]
```

### propagate
This function allows you to teach the network. If you want to do more complex training, use the [Trainer](https://github.com/wagenaartje/neataptic/wiki/Trainer) object.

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


### merge
The merge functions takes two networks, the output size of `network1` should be the same size as the input of `network2`. Merging will always be one to one to conserve the purpose of the networks. Usage:

```javascript
var XOR = Architect.Perceptron(2,4,1); // assume this is a trained XOR
var NOT = Architect.Perceptron(1,2,1); // assume this is a trained NOT

// combining these will create an XNOR
var XNOR = Network.merge(XOR, NOT);
```

### connect
Connects two nodes in the network:

```javascript
myNetwork.connect(myNetwork.nodes[4], myNetwork.nodes[5]);
```

### disconnect
Disconnects two nodes in the network:

```javascript
myNetwork.disconnect(myNetwork.nodes[4], myNetwork.nodes[5]);
// now node 4 does not have an effect on the output of node 5 anymore 
```

### mutate

Mutates the network. See [Methods/Mutation](https://github.com/wagenaartje/neataptic/wiki/Mutation).

### toJSON/fromJSON

Networks can be stored as JSON's and then restored back:

```js
var exported = myNetwork.toJSON();
var imported = Network.fromJSON(exported);
```

`imported` will be a new instance of `Network` that is an exact clone of `myNetwork`.


### crossOver

Creates a new 'baby' network from two parent networks. Networks are not required to have the same size, however input and output size should be the same!

```javascript
// Initialise two parent networks
var network1 = new Architect.Perceptron(2, 4, 3);
var network2 = new Architect.Perceptron(2, 4, 5, 3);

// Produce an offspring
var network3 = Network.crossOver(network1, network2);
```

