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


## Key Takeaways from AI

## Key Takeaways:

- **File Path Management**: There is a need for improved flexibility in the registry regarding file paths. This includes the ability to update existing paths, register alternate paths (e.g., S3 links), and manage multiple file paths for a product. The team discussed the challenges of reharvesting large datasets due to errors in file paths and the high cost of reharvesting.

- **Efficiency in Updates**: Efficient methods are required for updating file paths without reharvesting entire datasets. This could include using tables, API queries, or a combination of both to ensure the updates are handled dynamically and correctly.

- **Harvest Configuration**: Extending the harvest configuration to support multiple file paths is necessary to provide more control and flexibility during data updates and ensure accurate data management.

- **Archive Status Discrepancies**: There are discrepancies in archive status counts, which need to be resolved to maintain accurate tracking of products.

- **User Feedback and Error Tracking**: It's important to gather user feedback and track errors to improve the registry’s performance and reputation. Error tracking in API responses is essential to prevent issues that might impact users.

## Clear Action Items:

- **File Path Update Issue**: Investigate why the override function did not update the file path correctly in the single-tenant registry and ensure it works in the multi-tenant registry. *(Assigned to Thomas)*

- **Archive Status Query**: Perform a query to identify all distinct values for the archive status in the SBN UMD registry to determine the outlier causing the discrepancy. *(Assigned to Thomas)*

- **File Path Update Design**: Compile the feedback on file path updates and propose a design for the next steps. Share it with the team for validation. *(Assigned to Thomas)*

- **File Path Update Configuration**: Extend the harvest configuration to support multiple file paths and ensure it can replace and add new paths as needed. *(Assigned to Thomas)*

- **File Path Update Verification**: Consider implementing a verification step to ensure that updates to file paths do not introduce errors or duplicates. *(Assigned to Thomas)*


# Detailed Notes from AI

# Meeting Notes

## Workshop Entry Creation
Thomas discussed the need to create a new entry for the workshop in the registry's wiki, highlighting the importance of maintaining updated records for each workshop.

## Meeting Agenda
Thomas outlined the meeting agenda, which included discussing the requirement to enable updates to the registry or product metadata after harvesting and addressing any questions or concerns from the participants.

## Agenda Overview
Thomas outlined the meeting agenda, which included discussing the requirement to enable updates to the registry or product metadata after harvesting and addressing any questions or concerns from the participants.

## High-Level Proposal
Dan Scholes inquired if the agenda included the high-level proposal from the engineering node mentioned in an email. Thomas confirmed it was included but phrased differently.

## File Path Updates
Thomas presented a series of requirements for updating file paths in the registry, including the need to register alternate data file paths, change file paths after harvesting, specify alternate file paths for archive products, and manually update product file locations.

### Alternate File Paths
Thomas discussed the need to register alternate data file paths, such as direct S3 links or links to compressed data files, to provide more flexibility in accessing data.

### Change File Paths
Thomas explained the requirement to change file paths of data products in the registry after they have been harvested, to correct any mistakes or updates needed.

### Specify Alternate Paths
Thomas highlighted the need for node operators to specify alternate file paths for one or more archive products, such as compressed data files, to improve data management.

### Manual Updates
Thomas mentioned the requirement for users to manually update product file locations in the registry, providing more control over data management.

## Multiple File Paths
Dan Scholes and Thomas discussed the possibility of having multiple file paths for a product, including S3 file paths and other types, to accommodate different use cases and improve flexibility.

### Multiple Paths Concept
Dan Scholes proposed the idea of having multiple file paths for a product, such as S3 file paths, to accommodate different use cases and improve flexibility.

## Implementation Details
Thomas and Dan discussed the implementation details, including the need to tag each file path with a descriptor type to identify its purpose and ensure proper usage.

## Use Case Examples
Dan provided examples of use cases, such as the Orbital Data Explorer, where multiple file paths are maintained with a one-to-many relationship between the product and file paths.

## Registry Properties
Thomas reviewed the properties in the registry, including those defined in PDS4 labels, custom properties for product tracking, and metadata created by various tools, to understand what needs to be updated and how to approach the updates.

### Property Review
Thomas reviewed the properties in the registry, including those defined in PDS4 labels, custom properties for product tracking, and metadata created by various tools, to understand what needs to be updated.

### Custom Properties
Thomas explained the custom properties introduced for product tracking, such as creation date, file size, and file reference, which need to be considered for updates.

### Update Approach
Thomas discussed the approach to updating registry properties, including the need to reharvest data or update configurations to ensure accurate and up-to-date information.

## Harvesting Challenges
Pat shared their experience with the challenges of reharvesting large datasets due to typos in file paths and the need for a more efficient way to update file paths without reharvesting everything.

### Reharvesting Issues
Pat shared their experience with the challenges of reharvesting large datasets due to typos in file paths, which required deleting and reharvesting everything to correct the paths.

### Efficiency Concerns
Pat emphasized the need for a more efficient way to update file paths without reharvesting everything, as reharvesting large datasets is time-consuming and resource-intensive.

### Cost Implications
Pat highlighted the cost implications of reharvesting large datasets, including CPU cycles and cloud processing costs, and the need to minimize these expenses.

## File Path Use Cases
Thomas and the team discussed various use cases for file paths, including native on-prem paths, S3 URLs, HTTP links, and compressed links, to ensure the registry can accommodate different needs and improve data access and analysis.

### Native On-Prem Paths
Thomas discussed the use of native on-prem paths for data access, although it was noted that exposing these paths publicly could pose security risks.

### S3 URLs
Thomas and the team discussed the use of S3 URLs for data access, highlighting the benefits of reduced egress costs and improved performance for cloud-based analysis.

### HTTP Links
Thomas explained the use of HTTP links for providing external users with access to data, ensuring convenient and user-friendly data downloads.

### Compressed Links
Thomas mentioned the use of compressed links to provide users with access to compressed versions of data files, improving download efficiency and reducing data transfer times.

## Updating File Paths
The team explored different methods for updating file paths, such as using tables, API queries, or a combination of both, to provide flexibility and control over the updates while avoiding potential issues like duplicate entries.

### Table Method
The team discussed using tables to update file paths, where a table of lidvids and new metadata could be provided to update the registry accordingly.

### API Queries
The team explored the use of API queries to update file paths, allowing for more dynamic and flexible updates based on specific criteria or conditions.

### Combination Approach
The team considered a combination approach, using both tables and API queries to provide comprehensive and controlled updates to file paths while avoiding potential issues like duplicate entries.

## Harvest Configuration
Jose suggested extending the harvest configuration to support multiple file paths and ensure that updates are applied correctly without causing issues, such as duplicate entries or incorrect paths.

### Configuration Extension
Jose suggested extending the harvest configuration to support multiple file paths, allowing for more flexible and accurate updates to the registry.

### Duplicate Entry Prevention
Jose emphasized the importance of preventing duplicate entries when updating file paths, suggesting mechanisms to ensure updates are applied correctly without causing issues.

## Archive Status Query
Pat raised a concern about discrepancies in archive status counts and sought guidance on how to query the registry to identify the missing archive status value and resolve the issue.

### Discrepancy Issue
Pat raised a concern about discrepancies in archive status counts, noting a mismatch between the total product count and the sum of products with known archive statuses.

### Query Guidance
Pat sought guidance on how to query the registry to identify the missing archive status value and resolve the issue, aiming to ensure accurate and consistent data.

## User Statistics
Dan Scholes inquired about user statistics and feedback from external users, highlighting the importance of tracking errors and user experiences to improve the registry's performance and reputation.

### User Feedback
Dan Scholes inquired about user statistics and feedback from external users, emphasizing the importance of tracking errors and user experiences to improve the registry's performance and reputation.

### Error Tracking
Thomas acknowledged the need for tracking errors generated by the API to identify and address issues that may affect user experiences and prevent negative impacts on the registry's reputation.

# Follow-up Tasks

- **File Path Update Issue**: Investigate why the override function did not update the file path correctly in the single tenant registry and ensure it works in the multi-tenant registry. (Thomas)
- **Archive Status Query**: Perform a query to identify all distinct values for the archive status in the SBN UMD registry to determine the outlier causing the discrepancy. (Thomas)
- **File Path Update Design**: Compile the feedback on file path updates and propose a design for the next steps, then share it with the team for validation. (Thomas)
- **File Path Update Configuration**: Extend the harvest configuration to support multiple file paths and ensure it can replace and add new paths as needed. (Thomas)
- **File Path Update Verification**: Consider implementing a verification step to ensure that updates to file paths do not introduce errors or duplicates. (Thomas)
