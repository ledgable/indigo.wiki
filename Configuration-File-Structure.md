# Configurations

All configuration are stored in the `__data/<deviceid>/config` directory

There is one file for each chain (in JSON format)

The format is as follows

`{
  "is_deleted":(0|1),
  "parters":[{array of replication partners}],
  "structure":{dictionary of record types},
  "uid":<chain_identifier>
}`

## Partner Structure

Each partner is defined by an ipaddress and port - this information is maintained centrally and updated when the Datanode synchronises or updates its information

`{
  "ip_address":<ip_address:port>,
  "mode":(m|r|rw|p|o),
  "type":(node|console|api|cluster),
  "uid":<partner_identifier>
}`

## Record Type Structure

Chains now support multiple record types. As a result, the record type identifier is recorded together with the structure. On data ingress the field $class corresponds to the appropriate record structure in this table.

`{
  "<record_type_identifier>":[{array of record fields}]
}`

## Record Field Structure

`{
  "uid":<recordfield_identifier>,
  "field_name":<field name>,
  "field_description":<description of field>,
  "position":<position in record>,
  "is_unique":(0|1),
  "is_pii":(0|1),
  "is_key":(0|1),
  "datatype":(string|integer|byte|long|float|bytes),
  "length":<length in bytes>
}`
