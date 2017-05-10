> :warning: You may encounter log warnings, to turn this off, add `Config.warnings = false` to your script!

Architectures:
* [Construct](https://github.com/wagenaartje/neataptic/wiki/Architect#construct) (make your own network)
* [Perceptron](https://github.com/wagenaartje/neataptic/wiki/Architect#perceptron)
* [LSTM](https://github.com/wagenaartje/neataptic/wiki/Architect#lstm)
* [Random](https://github.com/wagenaartje/neataptic/wiki/Architect#random)
* [NARX](https://github.com/wagenaartje/neataptic/wiki/Architect#narx)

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

And voila, basically a square, but stretched out, right?

![Square](https://i.gyazo.com/16f43a9324236b0e79923aeb433b3734.png)

The `construct()` function looks for nodes that have no input connections, and labels them as an input node. The same for output nodes: it looks for nodes without an output connection (and gating connection), and labels them as an output node!

**You can also create networks with groups!** This speeds up the creation process and saves lines of code.

```javascript
// Initialise groups of nodes
var A = new Group(4);
var B = new Group(2);
var C = new Group(6);

// Create connections between the groups
A.connect(B);
A.connect(C);
B.connect(C);

// Construct a network
var network = Architect.Construct([A, B, C, D]);
```

Keep in mind that you must always specify your input groups/nodes in **activation order**. Input and output nodes will automatically get sorted out, but all hidden nodes will be activated in the order that they were given.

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
var myPerceptron = Architect.Perceptron(2, 10, 10, 10, 10, 1);
```

## LSTM

The [long short-term memory](http://en.wikipedia.org/wiki/Long_short_term_memory) is an architecture well-suited to learn from experience to classify, process and predict time series when there are very long time lags of unknown size between important events.

![long short-term memory](http://people.idsia.ch/~juergen/lstmcell4.jpg "Long Short-Term Memory Architecture")

To use this architecture you have to set at least one input layer, one memory block assembly (consisting of four layers: input gate, memory cell, forget gate and output gate), and an output layer.

```javascript
var myLSTM = new Architect.LSTM(2,6,1);
```

Also you can set many layers of memory blocks:

```javascript
var myLSTM = new Architect.LSTM(2, 4, 4, 4, 1);
```

That LSTM network has 3 memory block assemblies, with 4 memory cells each, and their own input gates, memory cells, forget gates and output gates.

You can pass options if desired like so:

```javascript
var options = {
  memoryToMemory: false,      // default is false
  outputToMemory: false,      // default is false
  outputToGates: false,       // default is false
  inputToOutput: true         // default is true
};

var myLSTM = new Architect.LSTM(2, 4, 4, 4, 1, options);
```

While training sequences or timeseries prediction to a LSTM, make sure you set the `clear` option to true while training. [See an example of sequence prediction here.](https://jsfiddle.net/9t2787k5/4/)

## Random
This is similar to a liquid state machine network. 

```javascript
Architect.Random(input_size, hidden_size, output_size, options);
```

* `input_size` : amount of input nodes
* `hidden_size` : amount of nodes inbetween input and output
* `output_size` : amount of output nodes

Options:
* `connections` : amount of connections (default is `2 * hidden_size`, should always be bigger than `hidden_size`!)
* `backconnections` : amount of recurrent connections (default is `0`)
* `selfconnections` : amount of selfconnections (default is `0`)
* `gates` : amount of gates (default is `0`)

For example:

```javascript
var network = Architect.Random(1, 20, 2, {
  connections: 20,
  gates: 4,
  selfconnections: 4
});

drawGraph(network.graph(1000, 800), '.svg');
```

will produce:

![Random network](https://i.gyazo.com/2ce9c2eb7b75c66f24bd54495fea99c4.png)

## NARX
Just like LSTM's, [NARX networks](https://en.wikipedia.org/wiki/Nonlinear_autoregressive_exogenous_model) are very good at timeseries prediction. That is because they use previous inputs and their corresponding output values as the next input to the hidden layer. 

![](http://i.imgur.com/qcLyVcw.png)

The constructor looks like this:

```js
var network = new Architect.NARX(inputSize, hiddenLayers, outputSize, previousInput, previousOutput);
```

A quick explanation of each argument:
* `inputSize`: the amount of input nodes
* `hiddenLayers`: an array containing hidden layer sizes, e.g. `[10,20,10]`. If only one hidden layer, can be a number (of nodes)
* `outputSize`: the amount of output nodes
* `previousInput`: the amount of previous inputs you want it to remember
* `previousOutput`: the amount of previous outputs you want it to remember

Example:

```javascript
var narx = new Architect.NARX(1, 5, 1, 3, 3);

// Train the XOR gate (in sequence!)
var trainingData = [
  { input: [0], output: [0] },
  { input: [0], output: [0] },
  { input: [0], output: [1] },
  { input: [1], output: [0] },
  { input: [0], output: [0] },
  { input: [0], output: [0] },
  { input: [0], output: [1] },
];

narx.train(trainingData, {
  log: 1,
  iterations: 3000,
  error: 0.03,
  rate: 0.05
});
```
[Run it here](https://jsfiddle.net/wagenaartje/1o7t91yk/1/)

The NARX network type has 'constant' nodes. These nodes won't affect the weight of their incoming connections and their bias will never change. Please do note that mutation CAN change all of these.

