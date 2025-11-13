# Agenda

Q&A

# Q&A

- latest registry tools version: latest build update mostly requires registry-mgr update to get a bug fix.
- leap second date times in labels: this is being worked on as high priority.
- collections with only secondary members: SBN is going to "test" the tools (validate, harvest) with this specific case.

- EN needs to clarify when sweeper has completed the post-processing of the data:
   - while sweeper is unstable: have a warning on membership links not well managed.
   - when sweeper becomes stable: have an information telling when the data is going to be ready after ingestion.

- Additional features we could have to help with the second bullet above:
   - trigger the sweeper after bundle is loaded
   - not preferred because it requires human power: provide metrics for the node to know if the bundle is properly indexed (with sweeper).
   - could have a sweeper "valid" tag on the collection and bundle. The API should not publish the bundle until sweeper is done. That could be done by running validate-ref internally.

- a partition of the node index in the registry (opensearch) will be needed. EN is working on that now, first trying to understand when the new partition needs to be created, by discussing with AWS support.



 