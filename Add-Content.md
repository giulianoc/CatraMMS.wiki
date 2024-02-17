The Add-Content task allows the upload of a content (binary media file).

This task provides two options to add a content into the MMS:
* [Pull option](https://github.com/giulianoc/CatraMMS/wiki/Add-a-new-content-Pull) where the binary of the content is downloaded by the MMS by a URL
* [Push option](https://github.com/giulianoc/CatraMMS/wiki/Add-a-new-content-Push) where the binary of the content is uploaded by the Client through HTTP calls. Within this modality there are two options:
  * upload the entire binary of the content with just one HTTP call
  * split the binary of the content in several chunks and upload each chunk separately. This option is very useful specially when the Internet connection or the bandwidth is not good and/or the size of the content is huge. In fact, in this scenario, even if a single call relative to one chunk fails, it is possible to continue the loading of the binary without loosing the loading of all the previous chunks
