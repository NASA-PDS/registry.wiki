- Updated registry documentation https://nasa-pds.github.io/registry/
- updated index scheme, with aliases:
   
<img width="1213" alt="image" src="https://github.com/user-attachments/assets/696660ad-0f10-4bf0-b686-b294821dffc6" />



- Questions and Answers

Discussion on supplementer:
- deprecated
- might be resurrected for updates of the registry, us file urls, will be re-engineered
- question should we have ancillary database in the registry or as other registry. A wider discussion will be needed.


Have a specific section on advanced filtering in harvest configuration.

Commonly used filters:
- GEO: bundle and dir
- SBNUMD: dir, manifest, with filter exclude product class
- SBNPSI bundle with specific version filter because superseded are in the same directory.

Discussion on the superseded data management, we cannot migrate PDS3 superseded versions.
Next build, a data storage strategy is going developed so to keep storage costs under control.

Question on restricted status: that would be a status for data which are not released yet. That could be interesting to have reviews being done. We will need to provide access to these status on the API through credentials.



