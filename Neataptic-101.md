This is a step-by-step tutorial aimed to teach you how to create and visualise neural networks using Neataptic. 

**Step 1**
Create a javascript file. Name it anything you want. But make sure to start it off with the following:

```javascript
var Node = neataptic.Node;
var Neat = neataptic.Neat;
var Network = neataptic.Network;
var Methods = neataptic.Methods;
var Architect = neataptic.Architect;
var Trainer = neataptic.Trainer;
```

This makes the whole developing a whole lot easier

**Step 2**
Create a html file. Copy and paste this template if you want:

```html
<html>
  <head>
    <script src="http://d3js.org/d3.v3.min.jss"></script>
    <script src="http://marvl.infotech.monash.edu/webcola/cola.v3.min.js"></script>

    <script src="https://cdn.rawgit.com/wagenaartje/neataptic/0fe30083/dist/neataptic.js"></script>
    <script src="https://cdn.rawgit.com/wagenaartje/neataptic/7f568804/graph/graph.js"></script>

    <script src="yourscript.js"></script>
  </head>
  <body>
    <div class="container">
      <div class="row">
        <svg class="draw" width="1000px" height="1000px"/>
      </div>
    </div>
  </body>
</html>
```

**Step 3** Create a network. You can do that in any of the following ways:

```javascript
var network = Architect.Random(2, 20, 2, 2);
```

```javascript
var network = Architect.Perceptron(2, 10, 10, 2);
```

```javascript
var network = Architect.Random(2, 20, 2, 2);
```

More comign soon!

