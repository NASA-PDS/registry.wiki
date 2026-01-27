# Agenda


    - operation status:
         - around 12/15 a new version of sweeper was deployed, objective was to simplify requirements (drop the bundle-observational relationships) so to be able to process the PSA node.

         - we missed to communicate internally/understand that sweeper is going to run on all the products
         - we left for winter break with new sweepers scheduled on all full nodes every 2 hours
         - when we went back the registry was down
         - big queries to be avoided
         - it took one more week to understand what the issue was
         - we reverted to previous version
    - other development tasks, plan:
         - still fixing sweeper/api integration
         - still analyzing missing collection members
         - have a airflow workflows to handle sweepers so that they don't start on top of each other
         - deployment of the new version of sweepers, with careful integration with API
    - Q&A
    
# Notes
- does deep-archive use pagination properly ?
- registry-client 10,000 per page, and selected fields, should be work
- pagination requires sorting, in this case on harvest_time, "_id", EN needs to check on what is the optimal sorting argument for pagination.
- Dan GEO/Thomas EN will iterate on the collection membership glitch.




