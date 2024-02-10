The Add-Content task allows the upload of a content (binary media file).

This task provides two options to add a content into the MMS:
* [Pull option](https://github.com/giulianoc/CatraMMS/wiki/Add-a-new-content-Pull) where the binary of the content is downloaded by the MMS by a URL
* [Push option](https://github.com/giulianoc/CatraMMS/wiki/Add-a-new-content-Push) where the binary of the content is uploaded by the Client through HTTP calls. Within this modality there are two options:
  * upload the binary of the content with just one call
  * split the binary of the content in several chunks and upload each chunk separately using several calls. This option is very useful specially when the Internet connection/bandwidth is not good and/or the size of the content is huge. In this scenario, even if a call fails, it is possible to continue the loading of the binary without loosing all the previous chunks already loaded
