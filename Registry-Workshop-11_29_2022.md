# Agenda

## Review of the **opensearch architecture** underlying the registry

Cluster/scalable configuration (Jimmie), as fix for bug [#132](https://github.com/NASA-PDS/registry/issues/132)

A change of configuration is going to be done to use the 3 nodes of each OpenSearch database (one for each discipline node).

Jimmie is going to contact each discipline node to schedule the upgrade. The upgrade for GEO node is on-going. None of the other node reached a volume limit.
 
 
## Requested changes & bugs

### Delete bundle

[#52](https://github.com/NASA-PDS/registry-mgr/issues/52)

### Archive status management:

Bug on update: [#118](https://github.com/NASA-PDS/registry/issues/118)

Update by package-id: [#131](https://github.com/NASA-PDS/registry/issues/131)

Dashboards/requests:
- [#135](https://github.com/NASA-PDS/registry/issues/135)
- [#130](https://github.com/NASA-PDS/registry/issues/130)

## Other Q&A

**Matt:** request on all entries referring to a specific LID. 

**Answer:** An example web API request will be send



**Dan:** what to do when products are superseeded and the artifacts are moved from one location to another.

**Answer:** change the path directly in the OpenSearch database or re-ingest all the label updated with new path. If the artifacts are offline we would need a splash page telling that the data is now offline.



**Pat:**: is there a superseeded or offline archive status

**Answer:** not yet. That would need a discussion with the DDWG.
 