## subscribe/unsubscribe
For subscription/unsubscription a message containing the peerId has to be send to each node if the network-
### header format (flag=6)
|        |      |     |            |      |    
|--      |--    |--   |--          |--    |
| source | flag | ttl |un/subscribe|peerId|

Die Route Reply Nachricht geht als Broadcast an alle Knoten im Empfangsbereich. 
- **|** is the delimiter which is inserted between each value
- **source** contains the address of the node which has created the message (e.g. 0131) 
- **flag** contains the integer value ``6`` 
- **ttl** count of remaining hops before the message will be discarded
  - start value = 5
  - each sending node decreases the value by one
  - if the value is zero the node, which has received the message, still processes the message but does not forward it
- **endNode** contains the destination address
- **un/subscribe** if ``true`` the message is for subscribing to the network, else the peerId will be unregistered
- **peerId** alias for registered connection name 

### example: node 1 is subscribing for the network with the peerId ``test``:

![](https://github.com/marv1913/lora_multihop/blob/master/diagrams/subscribing_process.png)

1. node-1 is sending the following header as broadcast message


| source | flag | ttl |un/subscribe|peerId|   
|--      |--    |--   |--          |--    |
|  0001  |   6  |  5  |     true   | test |

2. node-2 receives the message
- the peerId is added to a table mapped to the source address of the message
- the ttl value is decreased
- and this message is forwarded:

| source | flag | ttl |un/subscribe|peerId|   
|--          |--    |--    |--     |--    |
|  0001  |   6  |  4  |     true   | test |

The message will be forwarded until the ttl is 0. So each node should receive the message at least once. If a node already has processed the subscribe message once, the same message will be ignored for a short time to prevent cycles.

After a new peerId was registered to the network, each node is able to connect to the new node using the peerId.