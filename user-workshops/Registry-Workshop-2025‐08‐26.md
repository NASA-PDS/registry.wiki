# Agenda

- New bugs information:
    * Not indexed fields https://github.com/NASA-PDS/registry/issues/422
    * API 403, https://github.com/NASA-PDS/registry/issues/423

- Q&A

# Notes


## Indexation bug

- For some reason the type definition of the field `pds:Person/pds:family_name` was not found in the property definition, should be in a JSON LDD file: https://pds.nasa.gov/pds4/pds/v1/PDS4_PDS_1O00.JSON
- Then, by design, the field was left loaded with undefined type in the OpenSearch database, with a WARNING provided to the user (?)
- Eventually sweeper was supposed to update the indexes by finding the new defined properties

We want to simplify the behavior by failing when the field is not defined.

Motivation:
- catch/fix errors early
- spare sweeper code
- simplify the system

Dan asks if other fields are impacted
Other fields are impacted for the same cause as family_name, e.g. given_name, that will be solved. There might be other causes for not typing properties. That needs to be investigated with Sweeper. To be confirmed with Alex Dunn.


## 403 error on registry-api

Thomas needs to investigate the logs. This requires to improve our tools for reading the logs. The Web Application Firewall might be the cause of the error, if confirmed the ticket will be forwarded to the Engineering Node System Administrators.

## Other Questions and Anwers

Pat asks about 2 issues:
- sweeper running again, it is preventing deep archive from running. Answer: Alex works on a fix for a bug found last week.
- harvest leap second, still not working: https://github.com/NASA-PDS/registry/issues/404




