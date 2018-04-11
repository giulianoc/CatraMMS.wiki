The Catra MMS (Media Management System) APIs are **REST Web Services** over Secure HTTP (SSL). 
The Client API is the only way a client application is able to interact with the MMS.

Any API, to be called, needs an **API Key** as Basic Authentication.

1. **Registration**. First of all a User has to be registered in the CatraMMS platform. Details on the API to be called for the registration can be found [here](https://github.com/giulianoc/CatraMMS/wiki/1.1-Registration-and-Login-API).
The registration provides the User an API Key that has to be used to interact with the platform.

2. **MMS API**. Once the User has his API Key, he will be able to call the MMS APIs. The main way to interact with the CatraMMS platform is doing an Ingestion of metadata to tell the platform what it has to do. For this reason it is defined a [simple language](https://github.com/giulianoc/CatraMMS/wiki/A.2-Language-used-by-the-ingestion-(workflow-implementation)) allowing the User to write a workflow of tasks that CatraMMS has to execute.
