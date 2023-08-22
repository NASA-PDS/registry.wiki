## Agenda:
* New dashboards for Discipline Node data managers
* New versions of harvest and registry-mgr
* Status of the registry deployments
* Next build plan
* Q&A

Meeting Recording: https://jpl.webex.com/jpl/ldr.php?RCID=85ac070c1659954505a1b2c9e5cc948c

## New dashboards for Discipline Node data managers

See https://github.com/NASA-PDS/registry/wiki/Registry-Workshop-06_28_2022#check-your-access-to-your-opensearch-database

Column kibana.

For example https://search-geo-prod-6iz6lwiw6luyffpsq52ndsrtbu.us-west-2.es.amazonaws.com/_dashboards

You need to access the dashboard from an IP whitelisted to access the Registry OpenSearch.

Add requests for dashboards to https://github.com/NASA-PDS/archive-analytics

You can also edit the dashboard yourself using the edit button at the upper-right of the screen.

## New versions of harvest and registry-mgr

Follow instructions on https://nasa-pds.github.io/registry/install/tools.html

Latest versions are:
- harvest 3.7.4
- registry-mgr 4.5.4

Purpose: update of oddity on property management in registry where single valued properties are stored in string and multi-valued properties are stored in list at run time and independently of the property definition. Now all properties are stored in lists. See ticket [NASA-PDS/registry-common#29](https://github.com/NASA-PDS/registry-common/issues/29)

## Status of the registry deployments

All registries have been upgraded:
- to make full use of the OpenSearch 3-node clusters available for each discipline node
- to the latest API version

Known bugs:
- https://github.com/NASA-PDS/registry-api/issues/231
- https://github.com/NASA-PDS/registry-api/issues/234

Which are both linked to the management of the latest/all vid: the solution is about to be deployed in production.

- https://github.com/NASA-PDS/registry-api/issues/229 which has been translated into a feature request to enable to flush the caches.

## Next build plan

See roadmap