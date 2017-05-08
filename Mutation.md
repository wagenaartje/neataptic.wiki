[Mutation](https://en.wikipedia.org/wiki/Mutation_(genetic_algorithm)) is an important aspect of genetic algorithms. Without any mutation, there is low probability of improvement. Mutating will change the bias or weights in neural networks, changing the output of the neural network. It can have a positive, but also a negative effect on the outcome of the neural network. However, one of the [guidelines](https://en.wikipedia.org/wiki/Genetic_algorithm#Selection) of genetic algorithms is too make sure that only the positive effects will be carried on.

# Methods

At the moment, there are 7 built-in mutation methods (all for networks):

Name | Action | 
---- | ------ | 
ADD_NODE | Adds a node
SUB_NODE | Removes node
ADD_CONN | Adds a connection between two nodes
SUB_CONN | Removes a connection between two nodes
MOD_WEIGHT | Modifies the weight of a connection
MOD_BIAS | Modifies the bias of a node
MOD_ACTIVATION | Modifies the activation function of a node
ADD_SELF_CONN | Adds a self-connection to a node
SUB_SELF_CONN | Removes a self-connection from a node
ADD_GATE | Makes a node gate a connection
SUB_GATE | Removes a gate from a connection
ADD_BACK_CONN | Adds a recurrent connection
SUB_BACK_CONN | Removes a recurrent connection
SWAP_NODES | Swaps the bias and squash function between two nodes

# Usage
All of these mutation functions can be executed on any kind of network:

```javascript
myNetwork.mutate(Methods.Mutation.<MUTATION_METHOD>);

// eg.
myNetwork.mutate(Methods.Mutation.ADD_NODE);
```

And some on them on nodes (`MOD_BIAS` and `MOD_ACTIVATION`):

```javascript
myNode.mutate(Methods.Mutation.<MUTATION_METHOD>);

// eg.
myNode.mutate(Methods.Mutation.MOD_BIAS);
```

# Config
Some methods are configurable! Check out the methods/mutation.js file and take a look.