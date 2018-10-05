# Some things to come shortly

### Master dropout in master-master replication
Currently with multiple masters, expects all masters to be online to perform a sync. If there is no answer, the write transaction is cached waiting for a reply - this will continue until the next write is attempted

Solution: The failure to connect to a partner needs to be managed - if there is one partner, accept the lock and perform the write; otherwise wait

