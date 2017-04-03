You can construct networks designed entirely by your own with the following function:

## Construct
For example, I want to have a network that looks like a square:

```javascript
var A = new Node();
var B = new Node();
var C = new Node();
var D = new Node();

// Create connections
A.connect(B);
A.connect(C);
B.connect(D);
C.connect(D);

// Construct a network
var network = Architect.Construct([A, B, C, D]);
```

And voila:

![Square](https://i.gyazo.com/16f43a9324236b0e79923aeb433b3734.png)

Basically a square, but stretched out, right? The `construct()` function basically looks for nodes that have no input connections, and labels them as an input node. The same for output nodes: it looks for nodes without an output connection, and labels them as an output node!

<hr>

The Architect also contains built-in architectures, ready to use.

## Perceptron

This architecture allows you to create multilayer perceptrons, also known as feed-forward neural networks. They consist of a sequence of layers, each fully connected to the next one. 

![multilayer perceptron](http://www.codeproject.com/KB/dotnet/predictor/network.jpg "Multilayer Perceptron Architecture")

You have to provide a minimum of 3 layers (input, hidden and output), but you can use as many hidden layers as you wish. This is a `Perceptron` with 2 neurons in the input layer, 3 neurons in the hidden layer, and 1 neuron in the output layer:

```javascript
var myPerceptron = new Architect.Perceptron(2,3,1);
```

And this is a deep multilayer perceptron with 2 neurons in the input layer, 4 hidden layers with 10 neurons each, and 1 neuron in the output layer

```javascript
var myPerceptron = new Architect.Perceptron(2, 10, 10, 10, 10, 1);
```

## Random
This is similar to a liquid state machine network. However, gating connections has not yet been integrated.

```javascript
Architect.Random(input_size, hidden_size, output_size, ratio);
```

`input_size` : amount of input nodes
`hidden_size` : amount of nodes inbetween input and output
`output_size` : amount of output nodes
`ratio` : amount of connections with respect to hidden_size (connection amount: hidden_size * ratio)

For example:

```javascript
network = new Architect.Random(1, 20, 2, 1);
drawGraph(parent1.graph(1000, 800), '.svg');
```

will produce:

![Random network](https://i.gyazo.com/8eadf7d6d87b2daa53fd54ba8be10a9f.png)


