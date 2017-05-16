The built-in NEAT class allows you create evolutionary algorithms with just a few lines of code. This is an example of evolving a neural network to act like an XOR:

```javascript
/** The XOR training set */
var trainingSet = [
  { input: [0, 0], output: [0] },
  { input: [0, 1], output: [1] },
  { input: [1, 0], output: [1] },
  { input: [1, 1], output: [0] },
];

/** Set up the built-in genetic algorithm */
var neat = new Neat(2, 1, fitnessFunction, {
  mutationAmount: 3,
  mutationRate: 0.6,
  equal: true
});

/** Fitness function, calculate the error */
function fitnessFunction(genome){
  return -genome.test(trainingSet, Methods.Cost.MSE).error;
}

/** The main loop */
function loop(){
  neat.evolve();
  var fittest = neat.getFittest();

  if(fittest.score < -0.03 && neat.generation < 500){
   setTimeout(loop, 100);
  }
};
```
Run it [here](https://jsfiddle.net/wagenaartje/2L0dnyg6/2/)!


## Options
The constructor comes with various options. The constructor works as follows:

```javascript
new Neat(input, output, fitnessFunction, options); // options should be an object
```` 

<details> 
  <summary>popsize</summary>
   Sets the population size of each generation. Default is 50.
</details>

<details> 
  <summary>elitism</summary>
   Sets the <a href="https://www.researchgate.net/post/What_is_meant_by_the_term_Elitism_in_the_Genetic_Algorithm">elitism</a> of every evolution loop. Default is 0.
</details>

<details> 
  <summary>mutation</summary>
Sets the allowed <a href="https://github.com/wagenaartje/neataptic/wiki/Mutation">mutation methods</a> used in the evolutionary process. Must be an array (e.g. <code>[Methods.Mutation.ADD_NODE, Methods.Mutation.SUB_NODE]</code>). Default mutation methods are all non-recurrent mutation methods. A random mutation method will be chosen from the array when mutation occrus.
</details>

<details> 
  <summary>selection</summary>
Sets the allowed <a href="https://github.com/wagenaartje/neataptic/wiki/Selection">selection methods</a> used in the evolutionary process. Must be an array. Must be an array (e.g. <code>[Selection.FITNESS_PROPORTIONATE]</code>). Default is <code>FITNESS_PROPORTIONATE</code>.
</details>

<details> 
  <summary>crossover</summary>
Sets the all0wed crossover methods used in the evolutionary process. Must be an array. <b>disabled as of now</b>
</details>

<details> 
  <summary>mutationRate</summary>
Sets the mutation rate. If set to <code>0.3</code>, 30% of the new population will be mutated. Default is <code>0.3</code>.
</details>

<details> 
  <summary>mutationAmount</summary>
If mutation occurs (<code>randomNumber < mutationRate</code>), sets the amount of times a mutation method will be applied to the network
</details>

<details> 
  <summary>network</summary>
If you want to start the algorithm from a specific network, specify your network here.
</details>

<details> 
  <summary>equal</summary>
If you want to start the algorithm from a specific network, specify your network here.
</details>

## Properties
There are only a few properties

<details> 
  <summary>input</summary>
   The amount of input neurons each genome has
</details>

<details> 
  <summary>output</summary>
   The amount of output neurons each genome has
</details>

<details> 
  <summary>fitness</summary>
   The fitness function that is used to evaluate genomes
</details>

<details> 
  <summary>generation</summary>
   Generation counter
</details>

<details> 
  <summary>population</summary>
   An array containing all the genomes of the current generation
</details>

## Functions
There are a few built-in functions. For the client, only `getFittest()` and `evolve()` is important. In the future, there will be a combination of backpropagation and evolution. Stay tuned

<details> 
  <summary>createPool()</summary>
   Initialises the first set of genomes. Should not be called manually.
</details>

<details> 
  <summary>evolve()</summary>
   Loops the generation through a evaluation, selection, crossover and mutation process.
</details>

<details> 
  <summary>evaluate()</summary>
   Evaluates the entire population by passing on the genome to the fitness function and taking the score.
</details>

<details> 
  <summary>sort()</summary>
   Sorts the entire population by score. Should be called after <code>evaluate()</code>
</details>

<details> 
  <summary>getFittest()</summary>
   Returns the fittest genome (highest score) of the current generation
</details>

<details> 
  <summary>mutate()</summary>
   Mutates genomes in the population, each genome has <code>mutationRate</code> chance of being mutated.
</details>

<details> 
  <summary>getOffspring()</summary>
   This function selects two genomes from the population with <code>getParent()</code>, and returns the offspring from those parents.
</details>

<details> 
  <summary>getAverage()</summary>
   Returns the average fitness of the current population
</details>

<details> 
  <summary>getParent()</summary>
   Returns a parent selected using one of the selection methods provided. Should be called after evaluation. Should not be called manually.
</details>

<details> 
  <summary>export()</summary>
   Exports the current population of the set up algorithm to a list containing json objects of the networks. Can be used later with <code>import(json)</code> to reload the population
</details>

<details> 
  <summary>import(json)</summary>
   Imports population from a json. Must be an array of networks that have converted to json (with <code>myNetwork.toJSON()</code>)
</details>

