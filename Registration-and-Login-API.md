The API described in this section are used for registration and login. 

Here follows the APIs:
1. **register a new User/Workspace**. When a new User is registered, a Workspace dedicated to the User is created as well. Once the User and Workspace are created, the API will send an email to the User providing a confirmation code that has to be used by the next API.
   1. [Register command details](https://github.com/giulianoc/CatraMMS/wiki/Register-a-new-User)
1. **confirm the registered User**. This API will send the confirmation code to the MMS system so that the User/Workspace will be enabled. It will return the API Key associated to the User and Workspace. The API Key has to be used to call any MMS API.
   1. [Confirm command details](https://github.com/giulianoc/CatraMMS/wiki/Confirm-the-User-registration)
1. **login validation**. This API will check user and password and, in case of success, will return the list of Workspaces the Users has ability to work with. This API can be used by a GUI application to be able to login.

Here follows a diagram describing the steps to be done by a Customer to start working with CatraMMS:

[[https://github.com/giulianoc/CatraMMS/blob/master/docs/UserRegistration.png|alt=UserRegistration]]
