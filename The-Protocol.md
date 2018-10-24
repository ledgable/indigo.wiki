# Intra-node Communications

All nodes communicate over TCP-IP sockets as defined in their configuration files from the indexer.

The structure of the configuration can be found in another wiki article

## TLS/SSL 1.2

Ledgable provides access to a self-signing authority that enables nodes to acquire an SSL certificate (in PEM format) to encrypt communications between nodes using TLS1.2. These certificates are downloaded from the indexer as part of the configuration update process.

## Compression (using ZLIB)

All packets are compressed using ZLIB compression to reduce data burden - Additionally since the format of the data pack is quite legible, the compression algorithm achieves 42% compression on average.

## Structure

Messages are dispatched between data nodes using a standardised format

This is

BYTE     Message Id
STRING   Transaction Id (for track & trace)
STRING   Device Id (device invoking the requested
STRING   Chain Id (chain for which the message is intended)
.... (more data depending upon message type)

Note - Strings are NULL (char '0') terminated and are structured

INT      Length
BYTE*    Bytes of string encoded in UTF8

Note - Integers are BIG ENDIAN (!I) 4 byte unsigned integers

## Chain Synchronisation

Chains synchronise using an announcement mechanism where they request from other nodes the status of the chain. The handshake protocol goes along the lines of (simplistically!)

1. Hi network i'm here
2. (Recipient) HELLO - THIS IS THE LIST OF HASHES FOR THE CHAIN
3. Ok - Go through each HASH
4. Am I at the end, if so goto step 7
5. If I have the hash, goto the next and step 4
6. If I don't have it, request it - then goto step 4
7. Start reading chain
8. Did I reach the last hash? Yes ! Awesome - The Chain is active - Otherwise ERROR

## Data Synchronisation Mechanism

For Multiple Master Server Chains to write data, they operate a SEMAPHORE/MUTEX mechanism where the Master will request the SEMAPHORE from the other masters prior to writing. When received it will write and then release the SEMAPHORE and inform the Masters of an update to the chain

## Status Changes

Whenever a write occurs, the master informs the network - It sends a message to each partner in the network with the status and shadow-hash of the current transaction.

The recipients receive the message, and on the basis of their information request the transaction delta from their current index until the new index (in the message) - They then append the data to their chain validating the transactions as entered. The shadow hash of the result should equal the status of the received message.


