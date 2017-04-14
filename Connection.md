A connection instance defines the connection between two nodes. All you have to do is pass on a from and to node, and optionally a weight. 

```javascript
var B = new Node();
var C = new Node();
var connection = new Connection(A, B, 0.5);
```

Connection properties:

Property | contains 
-------- | --------
from | connection origin node
to | connection destination node
weight | the weight of the connection
gater | the node gating this connection
gain | for gating, gets multiplied with weight
