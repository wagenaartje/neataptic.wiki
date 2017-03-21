I have been using Gynaptic for quite some time now and noticed that the `Networks` are a little bit rusty. They can only be created by combining layers, and you must set up the connections of these layers yourself. I was looking for a more **flexible** network type, so naturally I headed for the `Liquid Network` type. After checking the code, these networks aren't as _liquid_ as you might think.

**So I started developing what I call, flexible networks.**

The way it works is quite different than normal networks. You don't have to set up connections yourself, this is what the constructor will do itself; but you still have the option to configure the connections yourself. The constructor is as follows:

```javascript
var network = new Flexible({
  input: 2,
  hidden: [new Layer(2), new Layer(2), new Neuron(), new Layer(4)],
  output: 1,
  memory: 1,
  ratio: 4
});
```

So the first interesting thing you might notice; _**what?** I can use `neurons` to create networks?_ Yes you can. 

The next interesting part is that instead of having enormous nested objects, the input, hidden and output "nodes" as they are called from now on, are all in óne array. So from the given parameters above, this array is created:

![](http://i.imgur.com/G1CwJKw.png)

* Node 1 & 2: input neurons
* Node 3, 4, 5, 6: hidden neurons
* Node 7: output neuron

So what happens now? The algorithm is going to go iterate over each of these nodes, and connect it to a random node that lies up ahead. That means that every node will project a connection to another node. The `ratio` parameter given in the constructor sets the amount of connections a node should project. So after running the first part of the algorithm, the network might look like this:

![](http://i.imgur.com/DHDXOwb.png)

Notice something odd? Node 5 is not receiving any input! That's where the second part of the algorithm comes in play; this will go over each of the nodes again, and when it does not have an input connection it will connect that node to a randomly selected node before that node. So node 5 can get connected from `(1-4)`. So after running the third part:

![](http://i.imgur.com/clR5MTO.png)

Woop! All the nodes have at least one input and at least one output! But it doesn't really look like a network... right? Well look again...

![](http://i.imgur.com/6jgjEn4.png)

// to be continued

