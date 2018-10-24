# How secure is Ledgable

Ledgable enforces TLS1.2 as a standard for all inter-node communications. Additionally all data packets are compressed during transfer. No on-disk caching is used at any time (all information is held memory resident).

## Protocol Enforcement (Server-side key exchange etc)

Our service enforces the key-exchange process such that no data may be passed without the server defining the protocol to be used. This is done via the `config/conf_ssl.py` file and specifically the directive

`"ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-GCM-SHA256:HIGH:!aNULL:!eNULL:!EXPORT:!DSS:!DES:!RC4:!3DES:!MD5:!PSK"`

## SSLLABS

Ledgable's HTTP engine (using SSL) is also graded A+ by SSLLABS when used with a domain or EV certificate (must be placed in the website root directory `www/default/certs` with the filename cert.pem).

## Access To Master Nodes

Obviously access to the master node is the potential security issue however creating multiple masters at geographically different locations ensures for this to be prevented given any high volume of transactions. 

Ledgable supports an optional extension to use a "GUARDDOG" algorithm where all files within the chain directory are watched for potential changes (other than the "head") and then to immediately request a reload of the chain should such occur.