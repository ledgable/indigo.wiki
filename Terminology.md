Certain expressions/words are used throughout the service - Some clarification on the meaning is shown below

#### Block
1024 transactions

#### Hash
The start of a chain - The first hash is 00000000000 which signifies the beginning of a chain

#### MD5
A mathematic formulae applied to data that results in a 32 character sequence - Any change in the data will result in a different result. This mechanism is used to generate unique ids and verify content distribution amongst many other needs. Within Ledgable, this is used as one mechanism to assist to verify data integrity amongst data nodes

#### ShadowHash
As a transaction is written, the MD5 of the content (a 32 hex string) is appended to the previous transactions 'md5' in the current block to create a sequence which then is MD5'd - the result of this is used to coordinate the nodes to ensure data-corruption cannot take place

#### Chain
A sequence of blocks in a distinct order - The arrival at the end is only possible via the in-process traversing of each block and the formulated mathematical pointer created as a result of each transaction

#### Block-chain
A concept in which data is stored and replicated to other nodes to ensure data-integrity - Some mechanisms are used to ensure data consistency between nodes. Due to the nature of blockchain, some application service is required to control who may be permitted to write to the chain

#### Ledgable
A service that enables multiple chains on a single data-node to be accessed and queried in near realtime

#### Datanode
An instance of the software (under GPLv3) that provides a storage container and communication engine

#### Cluster
A logical grouping of data nodes that share the same configuration with regard to chains. The configuration is defined at the cluster and members inherit those modifications. A datanode can be part of a cluster AND also provide independent services outside of the cluster

#### TLS
Transport Layer Security - Using v1.2, TLS is used to encrypt traffic between data nodes
