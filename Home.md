Welcome to the CatraMMS wiki!

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](giulianoc@catrasoftware.it)

aaa

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](giulianoc@catrasoftware.it)

## Media Management System

CatraMMS, Media Management System, is a platform from which it is possible to ingest, process, encode and deliver media contents.

Media content might be a video, an audio, an image, a playlist.

It is designed to be used as a Service where a Customer has to register first and then will be able to use all the features of the platform.

Actually CatraMMS is using FFMpeg to encode the contents. Anyway, CatraMMs is designed to easily be integrated with any other encoding platform.

CatraMMS provides a detailed **REST APIs** from which it is possible to do any kind of activity on the platform.
Even a GUI/APP can be built based on the APIs.

Here follows the **features** already implemented:
1. the platform is able to manage **multiple Customers**. Every Customer will manage his own repository and be able to work only with his contents.
2. **Ingestion**. A content can be ingested using two options: pull or push.
3. **Pull**: the platform will download the content through a URL provided by the Customer. The protocols supported are: http, https, ftp and ftps. The pull option supports the _Resume_ in case of a fault during the download of the content.
4. **Push**: the content is uploaded by the Customer through HTTP. Push supports two options: single request and multiple chunks.
5. **Push -> single request**: the Customer should use this option if the file is small enough to upload again in its entirety if the connection fails. This approach is usually best, since it requires fewer requests and thus has better performance.
6. **Push -> multiple chunks**: use this option for larger files or less reliable network connections. Use this approach even in case you need to reduce the amount of data transferred in any single request. You might need to do this when there is a fixed time limit for individual requests. A script is provided to take care of slicing the content in chunks and upload to the CatraMMS platform.
