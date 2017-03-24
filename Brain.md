# This documentation still has to be made, stay tuned.

I have been using Gynaptic for quite some time now and noticed that the `Networks` are a little bit rusty. They can only be created by combining layers, and you must set up the connections of these layers yourself. I was looking for a more **flexible** network type, so naturally I headed for the `Liquid Network` type. After checking the code, these networks aren't as _liquid_ as you might think.

**So I started developing what I call, brains.**

The way it works is quite different than normal networks. You don't have to set up connections yourself, this is what the constructor will do itself; but you still have the option to configure the connections yourself. The constructor is as follows:

```javascript
var network = new Flexible({
  input: 2,
  hidden: [new Layer(2), new Layer(2), new Neuron(), new Layer(4)],
  output: 1,
  memory: 1,
  ratio: 1
});
```

So the first interesting thing you might notice; _**what?** I can use `neurons` to create a brain?_ Yes you can. You can use `Layers`, `Neurons` AND `Networks` to construct a brain.

The next interesting part is that instead of having enormous nested objects, the input, hidden and output "nodes" as they are called from now on, are all in óne array. So from the given parameters above, this array is created:

![](http://i.imgur.com/G1CwJKw.png)

* Node 1 & 2: input neurons
* Node 3, 4, 5, 6: hidden neurons
* Node 7: output neuron

So what happens now? The algorithm is going to go iterate over each of these nodes, and connect it to a random node that lies up ahead. That means that every node will project a connection to another node. The `ratio` parameter given in the constructor sets the amount of connections a node should project. So after running the first part of the algorithm, the network might look like this:

![](http://i.imgur.com/DHDXOwb.png)

Notice something odd? Node 5 is not receiving any input! That's where the second part of the algorithm comes in play; this will go over each of the nodes again, and when it does not have an input connection it will connect that node to a randomly selected node before that node. So node 5 can get connected from `(1-4)`. So after running the second part:

![](http://i.imgur.com/clR5MTO.png)

So all the nodes are connected and play a role in the output. However, in the constructor we also passed an argument `memory`. We set it to 1, meaning that we want to have 1 connection which is a 'memory connection', it's called a memory connection because it connections the previous output of a neuron to the new activation call. It acts like a short term memory. The third part of the algorithm will randomly create this memory connection:

![](http://i.imgur.com/6enj2hz.png)

The orange arrow represents the memory connection. But wait, this doesn't look like a neural network at all, right? Well you're wrong:

![](http://i.imgur.com/grCdKUh.png)

**And that's all there is to the creation algorithm.**

But what are the advantages and disadvantages of the network?

Advantages:
* Very flexible, new nodes can be added without shifting all the connections
* Very easy to mutate for genetic algorithms

Disadvantages:
* Creation process is random, the same setup will not always work for the same problem
* If there are >2 inputs and >2 outputs, input might not always have effect on every output (this will be fixed)


