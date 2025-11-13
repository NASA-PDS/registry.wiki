## Agenda:
1. Review feedback on new API beta deployment https://pds.nasa.gov/api/search-en-gamma/1/
2. Review current status and plans
3. Review new requirement for tracking unlabeled compressed observational products. https://github.com/NASA-PDS/harvest/issues/123
4. Q&A

Meeting Recording: To Be Added

## Review feedback on new API beta deployment

Presentation through the swagger UI.

Anne says we should add `ancillaries` and `contexts` to the product classes in /classes endpoint.

Anne also says we should register the mime type which are specific to PDS.

## Review current status and plans

For robustness, an and Ann say we should track the time the first time a product has been made public.


## Review new requirement for tracking unlabeled compressed observational products.

Discussion on why Discipline Node compress data.

Matt is adding that this is a common use case not only for compressed data, but any type of file which is sitting next to the official archive (PDS3 index for example).

Jordan presents how EN could handle them.

## Q&A


Matt is telling that they use PDS3 index files for OPUS and if Engineering Node is working on it, they will be happ to be informed.

Pat is asking for updates on ticket https://github.com/NASA-PDS/registry-dashboards/issues/30 . Jordan will answer, it is a bit complicated so this ticket is in our backlog.
