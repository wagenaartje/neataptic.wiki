The built-in NEAT class allows you create evolutionary algorithms with just a few lines of code. This is an example of evolving a neural network to act like an XOR:

```javascript
  // Set up the NEAT algorithm
  neat = new Neat(2, 1, fitnessFunction, {
    mutation: [
      Methods.Mutation.ADD_NODE,
      Methods.Mutation.ADD_CONN,
      Methods.Mutation.MOD_WEIGHT,
      Methods.Mutation.MOD_BIAS,
      Methods.Mutation.SUB_NODE,
    ]
  }

  // Let's give it a fitness function
  function fitnessFunction(genome){
    var score = 0;

    // XOR distance
    score -= Methods.Cost.MSE([0], genome.activate([0, 0])) * 5000;
    score -= Methods.Cost.MSE([1], genome.activate([0, 1])) * 5000;
    score -= Methods.Cost.MSE([1], genome.activate([1, 0])) * 5000;
    score -= Methods.Cost.MSE([0], genome.activate([1, 1])) * 5000;

    // Size reduction
    if(score <= -5000){
      score -= Math.abs(6 - genome.nodes.length) * 1;
      score -= Math.abs(5 - genome.connections.length) * 1;
    }

    score -= genome.nodes.length + genome.connections.length * (-5000/score);
    if(!isFinite(score)) score = 0;

    return Math.round(score);
  }

  // Now loop the algorithm
  function loop(){
    neat.evolve();
    var fittest = neat.getFittest();

    if(fittest.score < -250 && neat.generation < 500){
     setTimeout(loop, 100);
    }

  };
```

<i> Please note that the built-in NEAT genetic algorithm does not support gated- and selfconnections yet </i>

## Options
The constructor comes with various options. The constructor works as follows:

```javascript
new Neat(input, output, fitnessFunction, options); // options should be an object
```` 

#### popsize
Sets the population size of each generation. Default is 50.

#### elitism
Sets the [elitism](https://www.researchgate.net/post/What_is_meant_by_the_term_Elitism_in_the_Genetic_Algorithm) of every evolution loop. Default is 0.

#### mutation
Sets the allowed mutation methods used in the evolutionary process. Must be an array (e.g. `[Methods.Mutation.ADD_NODE, Methods.Mutation.SUB_NODE]`). Default is `ADD_NODE` and `ADD_CONN`. A random mutation method will be chosen from the array when mutation occrus.

#### selection
Sets the allowed selection methdos used in the evolutionary process. Must be an array. Must be an array (e.g. `[Selection.FITNESS_PROPORTIONATE]`). Default is `FITNESS_PROPORTIONATE`.

#### crossover
Sets the allwed crososver methods used in the evolutionary process. Must be an array. **disabled as of now**

#### mutationRate
Sets the mutation rate. If set to `0.3`, 30% of the new population will be mutated. Default is `0.3`.

#### mutationAmount
If mutation occurs (`randomNumber < mutationRate`), sets the amount of times a mutation method will be applied to the network

#### network
If you want to start the algorithm from a specific network, specify your network here.

#### equal
If genomes should always be treated as if having equal score during the crossover method. This creates more diverse offspring (but offspring resemble their parents less).

## Properties
There are only a few properties

#### input
The amount of input neurons each genome has

#### output
The amount of output neurons each genome has

#### fitness
The fitness function that is used to evaluate genomes

#### generation
Generation counter

## Functions
There are a few built-in functions. For the client, only `getFittest()` and `evolve()` is important. In the future, there will be a combination of backpropagation and evolution. Stay tuned

#### createPool()
Initialises the first set of genomes. Should not be called manually.

#### evolve()
Loops the generation through a evaluation, selection, crossover and mutation process.

#### evaluate()
Evaluates the entire population by passing on the genome to the fitness function and taking the score.

#### sort()
Sorts the entire population by score. Should be called after `evaluate()`

#### getFittest()
Returns the fittest genome (highest score) of the current generation

#### mutate()
Mutates genomes in the population, each genome has `mutationRate` chance of being mutated.

#### getOffspring()
This function selects two genomes from the population with `getParent()`, and returns the offspring from those parents.

#### getAverage()
Returns the average fitness of the current population

#### getParent()
Returns a parent selected using one of the selection methods provided. Should be called after evaluation. Should not be called manually.

#### export()
Exports the current population of the set up algorithm to a list containing json objects of the networks. Can be used later with `import(json)` to reload the population

#### import(json)
Imports population from a json. Must be an array of networks that have converted to json (with `myNetwork.toJSON()`)