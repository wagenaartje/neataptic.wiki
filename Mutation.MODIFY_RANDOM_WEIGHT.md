The `Methods.Mutation.MODIFY_RANDOM_WEIGHT` method will pick a random connection in the given node, and modify this by a configurable amount. 

 **Config**

Name | Effect
---- | ----
config.min | `decimal` Will set the lower bound of the modification
config.max | `decimal` Will set the upper bound of the modification

The modification get's calculated as follows: 

```javascript
var modification = Math.floor(Math.random() * (config.max - config.min) + config.min);
```

Allowed node types: `Neuron`, `Layer`, `Network`, `Brain`