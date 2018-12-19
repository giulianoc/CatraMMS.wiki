Registration APIs:
1. **register a new User (and his Workspace)**. When a new User is registered, a Workspace dedicated to the User is created as well. Once the User and Workspace are created, the API will send an email to the User providing a confirmation code that has to be used by the next API.
   1. [Register command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.5-Register-a-new-User) (HTTP POST)
1. **confirm the registered User**. This API will send the confirmation code to the MMS system so that the User/Workspace will be enabled. It will return the API Key associated to the User and Workspace. The API Key has to be used to call any MMS API.
   1. [Confirm command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.2-Confirm-the-User-registration) (HTTP GET)

The API Key has to be 'saved' because it has to be used in any MMS API.

Here follows a diagram describing the steps to be done by a Client to start working with CatraMMS:

![User Registration flow](https://github.com/giulianoc/CatraMMS/blob/master/docs/UserRegistrationFlow.png)

Below find also the underlying entity relation diagram:

![User Registration Entity Relation](https://github.com/giulianoc/CatraMMS/blob/master/docs/UserRegistrationEntityRelation.png)
