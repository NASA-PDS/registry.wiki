# Agenda
- Information on the Registry multi-tenant impact on Discipline Nodes
- Q&A



# Registry multitenant impact on discipline nodes

Reminder:
We want to use a single Opensearch domain. AWS provides a managed service called serverless which is cost-effective but requires upgrade of the clients (loader tools, api, sweeper)

Status: 
- migration tested
- initial harvest/registry-mgr developed
- api proof of concept
- sweeper upgrade started

Plan:
- migration in production will start early in May
- that will include downtime:
     - no more data loaded on current service until new harvest is released by EN and deployed by DN
     - API to access the registry might have downtime as well and be gradually migrated (e.g. first simple search, then membership...)


# Q&A




