## Agenda:
* Development status
* Q&A
 

Meeting Recording: https://jpl.webex.com/jpl/ldr.php?RCID=943ccb353e7b35afe3f40176c601094a

## Development status

We are preparing the next stable release for build 13.1 to be release next June.

No remaining development except:
- Consider all property values in XML label as String by default: https://github.com/NASA-PDS/registry-common/pull/33
- To compare Bundles/Collections in Legacy Registry vs. New Registry (To Be Done)

Otherwise consolidations related to operations and documentation, CICD related issues:

- Indexing issue on SBN-PSI node
- Minor documentation updates
- Specific effort on having our Integration & Testing effort done at the end of each build (now for Build 13.1) being integrated in the Development workflow, by automating tests. 
     - See jenkins (JPL internal): https://pds-jenkins.jpl.nasa.gov/ 
     - and staging server: https://pds-dev-registry.jpl.nasa.gov/



## Q&A

Mark is asking for an update on a LDD ticket

Mark email on unexpected search result in the API, especially with the `like` operator. This needs to be tested by Engineering Node.

Ann is asking about the management of aliases of target names. Some names have collisions (e.g. Shoemaker) can be craters, comet/asteroid or spacecraft.





