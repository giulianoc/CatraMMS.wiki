Welcome to the CatraMMS wiki! 

## Media Management System

CatraMMS, Media Management System, is a platform by which it is possible to manage
* a workflow (i.e.: ingest two videos, concatenate them, cut the resulting video, overlay a logo on it, encode it using different profiles)
* custom metadata associated to each content
* an array of Encoders, manage the priority of each encoding and manage dedicated Encoders
* media functionalities (i.e.: encoding, cut, concatenate, overlay, slideShow, ...)
* delivery of contents
* post media on socials (facebook, youtube, ...)
* computer-vision functionalities (face recognition, ...)

The **platform is already available in the cloud** and all the URLs, examples and tutorial within the wiki pages refer the MMS cloud.

Here follow a screenshot of the Workflow Editor your can find at the [MMS Web APP](https://mms-gui.catrasoft.cloud)

![WorkflowEditor](https://github.com/giulianoc/CatraMMS/blob/master/docs/WorkflowEditor.png)

Media content might be a video, an audio, an image, a playlist.

It is designed to be used as a Service where a User has to register first and then will be able to use all the features of the platform.
Once a User is registered, a Workspace is created for him and all the created contents will be associated to the Workspace.

Actually CatraMMS is using FFMpeg to encode the contents. Anyway, CatraMMS is designed to easily be integrated with any other encoding platform.

CatraMMS provides a detailed **REST APIs** from which it is possible to do any kind of activity toward the platform.
Even a GUI/APP can be built based on the APIs.

Here follow the Physical Architecture of the CatraMMS:

![MMS Physical Architecture](https://github.com/giulianoc/CatraMMS/blob/master/docs/MMS_Physical_Architecture.png)
