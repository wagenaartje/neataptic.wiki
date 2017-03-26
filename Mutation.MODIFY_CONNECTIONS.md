The `Methods.Mutation.MODIFY_CONNECTIONS` will either create or break a connection (50/50%) in the given node. Please note, that for `Brain` it will (dis)connect two complete nodes. This means that multiple connections can be broken or created.

 **Config**

Name | Effect
---- | ----
config.memory | (boolean) if it should create memory connections (connections pointing backwards)

Allowed node types: `Network`, `Brain`