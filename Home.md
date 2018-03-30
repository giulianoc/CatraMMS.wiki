Welcome to the CatraMMS wiki!

## Media Management System

CatraMMS, Media Management System, is a platform by which it is possible to ingest, process, encode and deliver media contents.

Media content might be a video, an audio, an image, a playlist.

It is designed to be used as a Service where a Customer has to register first and then will be able to use all the features of the platform.

Actually CatraMMS is using FFMpeg to encode the contents. Anyway, CatraMMS is designed to easily be integrated with any other encoding platform.

CatraMMS provides a detailed **REST APIs** from which it is possible to do any kind of activity on the platform.
Even a GUI/APP can be built based on the APIs.

A [simple language](https://github.com/giulianoc/CatraMMS/wiki/A.2-Language-used-by-the-ingestion-(workflow-implementation)) is defined to detail a workflow of tasks that CatraMMS has to be execute.

Here follows the **features** already implemented (click on the [User API](https://github.com/giulianoc/CatraMMS/wiki/1.2-User-API) link for more details):
1. the platform is able to manage **multiple Customers**. Every Customer will manage his own repository and be able to work only with his contents.
2. **Ingestion of a content**. Two options are available: pull or push.
   1. **Pull**: the platform will download the content through a URL provided by the Customer. The protocols supported are: http, https, ftp and ftps. The pull option supports the _Resume_ in case of a fault during the download of the content.
   2. **Push**: the content is uploaded by the Customer through HTTP. Push supports two options: single request and multiple chunks.
      1. **Push -> single request**: the Customer should use this option if the file is small enough to upload again in its entirety if the connection fails. This approach is usually best, since it requires fewer requests and thus has better performance.
      2. **Push -> multiple chunks**: use this option for larger files or less reliable network connections. Use this approach even in case you need to reduce the amount of data transferred in any single request. You might need to do this when there is a fixed time limit for individual requests. A script is provided to take care of slicing the content in chunks and upload to the CatraMMS platform.
3. **Command a screenshot**. It is possible to ask the platform to create a screenshot of a video.
