# Agenda
- Status on the migration to MCP for the multitenant registry
- Q&A

## Multitenant migration status

Data migration is mostly done with logstash, but a few tens of products were missed on 3 nodes.
We are doing a python verification of which products are missing and will update them on MCP.


Registry API a partial implementation is ready for deployment on MCP

Production infrastructure deployment is starting now.

Registry-sweeper is migrated 

Harvest/registry-manager is migrated but needs to be tested.

Validate-refs is being upgraded now.

Command line tool

