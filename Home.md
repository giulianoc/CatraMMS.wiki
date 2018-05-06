Welcome to the CatraMMS wiki!

## Media Management System

CatraMMS, Media Management System, is a platform by which it is possible to ingest, process, encode and deliver media contents.

The platform is already available in the cloud and the API are available through the URL **https://mms-api.catrasoft.cloud/catramms/v1/...** (see details in the appropriate Wiki section).

Media content might be a video, an audio, an image, a playlist.

It is designed to be used as a Service where a User has to register first and then will be able to use all the features of the platform.
Once a User is registered, a Workspace is created for him and all the created contents will be associated to the Workspace.

Actually CatraMMS is using FFMpeg to encode the contents. Anyway, CatraMMS is designed to easily be integrated with any other encoding platform.

CatraMMS provides a detailed **REST APIs** from which it is possible to do any kind of activity toward the platform.
Even a GUI/APP can be built based on the APIs.

Here follow the Physical Architecture of the CatraMMS:

[[https://github.com/giulianoc/CatraMMS/blob/master/docs/MMS Physical Architecture.png|alt=MMS Physical Architecture]]
