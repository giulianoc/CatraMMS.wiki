The same repository where all the contents are saved can be shared with other users.

The User requesting the sharing needs to have the 'ShareWorkspace' permission to do this activity.
Moreover, the User requesting the sharing will decide the permissions that will have the new User on the Shared Workspace.

The sharing of a Workspace is done in two steps:
1. share a Workspace: [command details](https://github.com/giulianoc/CatraMMS/wiki/Command.13-Share-Workspace) (HTTP PUT)
1. **confirm the sharing of the Workspace**. This API will send the confirmation code to the MMS system so that the User/Workspace will be enabled. It will return the API Key associated to the User and Workspace. The API Key has to be used to call any MMS API.
   1. [Confirm command details](https://github.com/giulianoc/CatraMMS/wiki/COMMAND.2-Confirm-the-User-registration) (HTTP PUT)

The API Key has to be 'saved' because it has to be used in any MMS API.
