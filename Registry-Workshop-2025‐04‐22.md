Agenda:
- Update product properties in the registry
- Q&A

# File_ref

Dan: file types for each path

Pat: don't want to re-harvest everything for, cost
- typo in the filepath
- migrated data

Jose: same need. 

The overwrite option does not work if only the harvest configuration is updated. That happened in the single node registry. 
**EN need to confirm.**

Ann: similarity with a document with multiple formats (pdf, doc) which is handled in PDS4. Jordan says we don't have the equivalent for data files.


Scenarios to update:
1. Replace path or part of it
2. Add a new path to all path
3. Add alt path to specific files (e.g. compressed)

Scenario for initial harvest:
1. add alt path, 

Nodes inputs (by order of priorities): 
1. CSV table lidvid - path - type: make sure the user knows if it is replacing existing path or adding a new one.
2. Extend the harvest configuration to enable alt path
3. Apply a file replace on file ref.
4. bundle/collection root path: - (might trigger unexpected behavior ?), if applies collection is preferred.
5. API calls

CSV table can be read in chunks so we would not have size limitation.

Have a dry-run option.

# Q&A
Pat:
...87 products with registry-client all.
...86 products shown in the opensearch query with (staged, archived or certified), which is the expected number.

For all SBN_UMD.
See registry-client https://nasa-pds.github.io/registry-client/usage/index.html#get-all-the-distinct-values-for-one-property


What is the archive status of the missing product ?

How to find the missing product

Dan: any user statistics ? No yet. We should have if not statistics some kind of reports of success/failures in user requests.





 

