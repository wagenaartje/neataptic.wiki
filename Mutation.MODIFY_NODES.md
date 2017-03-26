The `Methods.Mutation.MODIFY_NODES` will either create or delete a node in the given node. It works differently for networks and brains; the config only applies to brains. In a network, it will create a neuron in one of the layers, or remove one. In a brain, it will create a neuron, layer or network, or remove one. 

 **Config**

Name | Effect
---- | ----
config.network.size | `list` Minimal and maximal size of new networks, minimal can't be lower than 3
config.network.hidden | `list` The amount of hidden layers of new networks, minimal can't be lower than 1
config.layer.size | `list` Minimal and maximal size of new layers, minimal can't be lower than 1

Allowed node types: `Network`, `Brain`