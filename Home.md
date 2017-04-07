![](http://i.imgur.com/TS3Wsii.png)

## What is Neataptic?

Neataptic is thé Javascript neural network solution. Not only does it allow you to create neural networks on-the-go, it also allows you to visualise your networks to understand what's really going on. An important aspect that neataptic introduces in comparison with its competitors is neuro-evolution. You can evolve neural networks through a process described in the NEAT paper. 

This allows compability with all kinds of projects; training an XOR gate, controlling a robot or a image classifier.


## Genetic neural network example

This is an example of the creation and loop of a genetic neural network. The goal of this genetic algorithm is too create a population that will output a value that is as high as possible (=`1`) when inputted `0`. Please note that this is just an example, and this problem is much easier to 'solve' by backpropagating.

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

  });
```

If you want to know how to set up one of these algorithms yourself, feel free to take a look at the wiki pages! If you want to implement a genetic neural network algorithm, but don't know how, feel free to contact me at wagenaartje@protonmail.com!




