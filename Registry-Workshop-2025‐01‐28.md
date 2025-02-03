## development status on the registry service and tools:
### New releases 
* [Harvest Version 4.0.5](https://github.com/NASA-PDS/harvest/releases/tag/v4.0.5)
* [Registry Manager Version 5.0.4](https://github.com/NASA-PDS/registry-mgr/releases/tag/v5.0.4)
 
**What’s New?**

This release includes enhancements to the registry-common library, which implements the OpenSearch database connection. Key improvements include:

* By default harvest does not overwrite pre-loaded products (regression fix)
* Registry-manager set-archive-status on bundle or collection updates all the product members (regression fix)
* Optimized error handling of non-published LDD (for performance): products are loaded but unknown fields will not be searchable until the LDD is published.
* Improved logs and summary reporting.

### Other fixes, since:
   - harvest summary counts
   - registry-mgr arguments

## Other updates

peppi and jupyter-notebooks:
* https://nasa-pds.github.io/peppi/
* https://github.com/NASA-PDS/search-api-notebook/

### Nodes status
Number of bundles per discipline node for the latest months:
<img width="1300" alt="image" src="https://github.com/user-attachments/assets/b5aed160-ff3c-47c7-b086-40093f0e0548" />


## Questions & Answers.

Question on set-archive-status on bundle or collection without impacting the product members, for efficiency purpose.
Work-around suing the harvest status option.

To Be Checked by EN:
* EN could add a flag in registry-mgr to override the default behavior
* EN need to double check that harvest with status option does not override the status of pre-loaded products in a bundle or collection.

The counts made with registry-client in the opensearch database are not immediately up to date after harvest.
Question could we know when the dta is going to be fully indexed.

Indexing of the full xpath design need to be provided to the node this Summer for the discipline node to be able to write their proposals. The plan should be written by EN during next build. An example use case would be: select the products according to the distance to a given target.

distance[<target>]< XX

Plan the dahsboard development: https://github.com/NASA-PDS/registry/issues/323

Change color scheme for product counts and change y-axis to linear scale.

