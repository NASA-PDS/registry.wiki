# Agenda

* Engineering Node status
* [Node Status Report training](https://docs.google.com/presentation/d/1f_zQpMMY14PVZsILG87KE_3G-ee96WKH/edit?usp=drive_link&ouid=111291853515250351941&rtpof=true&sd=true)
* Q&A

#  Engineering Node status

## 3 main on going actions

* Automate deployment toward continuous deployment (this week or next one)
* Managed opensearch instead of serverless for cost efficiency
* Structured registry for better actionability, with exact/full property path instead of flattened


The 2 latter objectives might be released together in a couple of months.


## Other on going actions

* more controls on properties with latest harvest stable version:
    - there is a `--force` option to ignore the LDD controls blocking the product in harvest. Use it only if:
         - the product is **superseeded**
         - **OR** product is the latest and you **validated with Engineering Node** that there is not other work-around.


* 429 errors in the API
* Status reports —> Jordan’s training


# Status report

All bundles and collection must be loaded in both legacy registry (github ticket with Richard) and in the OpenSearch registry using harvest.

