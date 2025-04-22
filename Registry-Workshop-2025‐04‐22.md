Agenda:
- Update product properties in the registry
- Q&A

# File_ref updates

## Need

Dan: file types for each path

Pat: don't want to re-harvest everything for, cost
- typo in the filepath
- migrated data

Jose: same need. 

Pat remembers the overwrite option did not work if only the harvest configuration is updated. That happened in the single node registry. 
**EN need to confirm.**

Ann question: similarity with a document with multiple formats (pdf, doc) which is handled in PDS4. Jordan says we don't have the equivalent for data files.

## Collected File_ref update scenarios

Proposed high level scenarios to update:
1. Replace path or part of it
2. Add a new path to all path
3. Add alt path to specific files (e.g. compressed)

Scenario for initial harvest:
1. add alt path, 


## Update interfaces for Nodes:

By order of priority:
 
1. Must: CSV table (lidvid - path - type): make sure the user knows if it is replacing existing path or adding a new one.
2. Must: Extend the harvest configuration to enable alt path
3. Should: Apply a file replace on file ref.
4. Could: bundle/collection root path: - (might trigger unexpected behavior ?), if applies collection is preferred.
5. Won't: API calls

CSV table can be read in chunks so we would not have size limitation.

Have a dry-run option.

# Q&A

## Pat question on archive status
For all SBN_UMD, PAt woud
...87 products with registry-client all products:
...86 products with registry-client products with archive status (staged, archived or certified), which is the expected number.

What is the archive status of the unkonwn product ?

See registry-client https://nasa-pds.github.io/registry-client/usage/index.html#get-all-the-distinct-values-for-one-property


## Dan: any API user statistics

No. not yet. We should have if not statistics some kind of reports of success/failures in user requests.





 

