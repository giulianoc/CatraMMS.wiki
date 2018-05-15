First activity to be done is the registration ([API details](https://github.com/giulianoc/CatraMMS/wiki/User-Registration)).

## Creation
The following HTTP POST will create a userKey and associate to him a Workspace
* curl -k -v -X POST -d '{"Name": "XXXXXX", "EMail": "xxx@yyy.zzz", "Password": "yyyyy", "Country": "ZZZZZ", "WorkspaceName": "XXXXXX" }' https://mms-api.catrasoft.cloud/catramms/v1/user

The above POST will return the key of the Workspace and User:
{ "workspaceKey": 123, "userKey": **654** }
and an email is sent to xxx@yyy.zzz providing the confirmation code (**868943763298**)

## Confirmation
The following HTTP PUT will confirm the registration of the User. It needs as input the userKey and the confirmation code
* curl -k -v -X PUT https://mms-api.catrasoft.cloud/catramms/v1/user/**654**/**868943763298**


