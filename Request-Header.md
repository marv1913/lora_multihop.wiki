# Request Header
#### Message (Flag=1)
|  |  |  |  |  |  |
|--|--|--|--|--|--|
| source | flag | ttl | endNode | nextNode | payload

#### Route Acknowledgement (Flag=2)
|  |  |  |  |
|--|--|--|--|
| source | flag | ttl | id |

#### Route Request (Flag=3)
|  |  |  |  |  |
|--|--|--|--|--|
| source | flag | ttl | hops | endNode |

#### Route Reply (Flag=4)
|  |  |  |  |  |  |
|--|--|--|--|--|--|
| source | flag | ttl | hops | endNode | nextNode |


#### Route Error (Flag=5)
|  |  |  |  |
|--|--|--|--|
| source | flag | ttl | brokenNode |

#### Route Unreachable (Flag=6)

|  |  |  |  |   
|--|--|--|--|
| source  |flag|ttl|UnreachableNode|