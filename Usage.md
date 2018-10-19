# Using a Datanode

starting a datanode is via 

`python3 srv.py -d <deviceid> -p <pincode> -o 80 --debug`

Removing the --debug will suppress output - Additionally you can serve multiple ports (like 80,443 or 80,8080) - Note that ports other than 80 or 8080 will expect an ssl certificate (located in the path www\default\certs) named cert.pem

This will run the service and provide a web server instance on port 80

After you do this, you will see the service connect to the configuration server (indexer.ledgable.com) and the chain information will be downloaded (for any associated chains).

Using a web browser, navigate to http://127.0.0.1

## Writing data to the chain

Create a file (called testdata.json) observing JSON formatting

Using curl, to write the data to the chain,

`curl -v -X POST http://127.0.0.1/api/<chainid> --data "@testdata.json"`

For developer reference see file www\default\controllers\DataNodeController.py:68

## Get data from the chain

To get the last 10 transactions in the chain,

Using curl,

`curl -v -X GET http://127.0.0.1/api/<chainid>/transactions/last/10`

For developer reference see file www\default\controllers\DataNodeController.py:38

## Get data In Block

To get the data in the first block (example 00000000000) from the chain,

Using curl,

`curl -v -X GET http://127.0.0.1/api/<chainid>/transactions/hash/00000000000`

For developer reference see file www\default\controllers\DataNodeController.py:38

## Get all hashes of the blocks in the chain

Using curl,

`curl -v -X GET http://127.0.0.1/api/<chainid>/hashes`

For developer reference see file www\default\controllers\DataNodeController.py:29