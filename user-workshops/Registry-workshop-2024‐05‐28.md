# Agenda
- Status on the migration to MCP for the multitenant registry
- Q&A

## Multitenant migration status

1. Data migration is mostly done with logstash, but a few tens of products were missed on 3 nodes. We are doing a python verification of which products are missing and will update them on MCP.
2. Registry API a partial implementation is ready for deployment on MCP
3. Production infrastructure deployment is starting now.
4. Registry-sweeper is migrated 
5. Harvest/registry-manager is migrated but needs to be tested.
6. Validate-refs is being upgraded now.
7. Command line tool 
8. Dashboards (kibana), to be planned, important for GEO node.

Deployment of the partial API is planned by the end of this week.
Harvest/regsitry-mgr should be available for nodes to upload new products in 3 weeks from now.


Track progress of long harvest in the dashboard could be done.
Nucleus is another solution which will provide progress tracking when used.
Nucleus is going to be released for SBNPSI/Catalina Sky Survey shortly. Next we will work on Atlas datasets.
Anne mention Rosetta has a couple of big datasets which will require progress monitoring.



## QA

Anne asks when the new registry will be used by the web modernization for search. Jordan answers that that work will start during Summer to have a text search prototyped.













