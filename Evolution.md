The `Evolution` function lets you create your own genetic neural network algorithm with just a few lines of code. The function is highly configurable allowing you to adapt it to any situation. Nearly all options have a default setting, except for the `fitnessFunction`, which you have to write yourself. The main idea of the `Evolution` class comes from the [NEAT](http://nn.cs.utexas.edu/downloads/papers/stanley.gecco02_1.pdf) paper.

Visit [https://wagenaartje.github.io/neataptic/](https://wagenaartje.github.io/neataptic/) for a running example.

### Main usage

Creating a custom genetic algorithm is simple, e.g.:

```js
var evol = new Evolution({
  size: 50,
  mutationRate: 0.05,
  networkSize: [1,4,1],
  mutationMethod: [Methods.Mutation.MODIFY_RANDOM_BIAS],
  crossOverMethod: [Methods.Crossover.UNIFORM, Methods.Crossover.AVERAGE],
  selectionMethod: [Methods.Selection.FITNESS_PROPORTIONATE],
  generationMethod: [Methods.Generation.POINTS],
  elitism: 5,
  // fitnessFunction is the only compulsory option
  fitnessFunction: function(network){
     return Math.round(network.activate([0]) * 200);
  }
});
```

After you have set up the genetic algorithm, you should make a working loop as follows:

`.evaluate() -> .select() -> .crossOver() -> .mutate() -> .replace()`

* `.evaluate()` evaluates the current population, assigning them scores
* `.select()` selects neural networks for breeding
* `.crossOver()` creates new neural networks from the selection
* `.mutates()` mutates the new creatures with a `mutationRate` chance
* `.replace()` replaces the old population with the new population

The mutate operation does not have to be called, but should always be called after the crossover and before the replacement. All other functions should be called in the same other as provided above.

So a loop could look something like this:
```js
var notFinished = true;
while(notFinished){
  evol.evaluate();
  if(evol.getAverage() > 190){
    notFinished = false;
  }
  evol.select();
  evol.crossOver();
  evol.mutate();
  evol.replace();
};
```

### Options
##### size
Sets the size of your pool. If you set it to 100 for example, there will be 100 neural networks in each generation. The default value is `50`.
##### mutationRate
Sets the mutation rate of the new population. If you set the mutation to 0.1, there will be a 10% chance of a neural network mutating. If you have a neural network with size 100, there will be approximately 10 mutations. The default value is `0.05`.
##### mutationMethod 
Sets the [mutation method](https://github.com/wagenaartje/gynaptic/wiki/Mutation) used in the evolutionary algorithm. The methods should be specified in an array, e.g. `[Methods.Mutation.SWAP_BIAS]`. Multiple mutation methods can be given, the algorithm will choose one of these randomly, every mutation. The default value is `[Methods.Mutation.MODIFY_RANDOM_WEIGHT]`.
##### generationMethod
Sets the [generation method](https://github.com/wagenaartje/gynaptic/wiki/Generation) used in the evolutionary algorithm. The methods should be specified in an array, e.g. `[Methods.Generation.DEFAULT]`. Multiple mutation methods can be given, the algorithm will choose one of these randomly, every mutation. The default value is `[Methods.Generation.POINTS]`.
##### crossOverMethod
Sets the [crossover method](https://github.com/wagenaartje/gynaptic/wiki/Breeding) used in the evolutionary algorithm. The methods should be specified in an array, e.g. `[Methods.Crossover.TWO_POINT]`. Multiple crossover methods can be given, the algorithm will choose one of these randomly, every crossover. The default value is `[Methods.Crossover.UNIFORM]`.
##### selectionMethod 
Sets the [selection method](https://github.com/wagenaartje/gynaptic/wiki/Selection) used in the evolutionary algorithm. The methods should be specified in an array, e.g. `[Methods.Selection.FITNESS_PROPORTIONATE_SELECTION]`. Multiple selection methods can be given, the algorithm will choose one of these randomly, every selection. The default value is `[Methods.Selection.FITNESS_PROPORTIONATE]`.
##### fitnessFunction
Sets the fitness function used in the evolutionary algorithm. This is the most vital parent, and this is the only option that **has** to be set. The fitness function accepts a neural network as an input, activites it one or multiple time, and calculates a fitness from its output. 

An example of a fitness function looks like this:
```js
function(network){
  return Math.round(network.activate([0]) * 200);
}
```

As you see, the function activates the neural network with input `0` and multiplies the result with 200 to get the fitness of the network. This is returned to the evolutionary algorithm, which will take over control from then.
##### networkSize
Sets the network size of the evolutionary algorithm. Note that this is **not** the pool size. The network size should be given as an array of numbers, where the first number represents the input size and the last number represents the output size. All numbers in-between represent sizes of hidden layers. Take a look at this [wiki page](https://github.com/cazala/synaptic/wiki/Networks) to see how networks are constructed. When input `[1,2,2,1]` is given, there is an input layer with one neuron, two hidden layers with two neurons and one output layer with one neuron. The default value is `[1,4,1]`.
##### elitism
Sets the elitism amount of the evolutionary algorithm. [Elitism](https://en.wikipedia.org/wiki/Genetic_algorithm#Elitism) means copying the best `n` neural networks from the previous generation to the next generation without having a crossover step in between. These neural networks still have `mutationRate` chance of being mutated though! The default value is `1/20` of `size`.

### Functions
##### getFittestGenome
Returns the fittest genome, must be called after evaluate().
##### exportPool
Saves the entire pool to an array.
##### importPool
Replaces the entire pool with a given pool.