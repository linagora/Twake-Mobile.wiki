## Models: Globals 
This class acts like big global variables storage, and keeps the following state:
1. 
2. Selected company
3. Selected workspace
4. Selected channel/direct
5. Selected thread
6. Current JWToken (to be used by other services)
7. Current Firebase Cloud Messaging Token
8. Current user's ID

**List of getters/setters in Globals model:**
| Field name   | Field type | Field description                            | Nullable? |
|--------------|------------|----------------------------------------------|-----------|
| host         | String     | Selected HOST (e.g. https://chat.twake.app)  | false     |
| companyId    | String     | Selected company id                          | true      |
| workspaceId  | String     | Selected workspace id                        | true      |
| channelsType | String     | direct or public/private (default)           | false     |
| tabs         | String     | channels (default) or profile                | false     |
| channelId    | String     | Selected channel id                          | true      |
| threadId     | String     | Selected thread id                           | true      |
| jwtoken      | String     | Current token to access the Twake API        | false     |
| fcmtoken     | String     | Token obtained from Firebase Cloud Messaging | false     |
| userId       | String     | Identifier of the logged in user             | false     |

The model should be a globally accessable singleton. 
The class instance should be initialized before everything else,
if the user has already logged into the app, in which case the previous state of the app should 
be available in local storage, otherwise the instance should be initialized right after successful login by user 

All the fields of the singleton instance should be kept up to date by other cubits, and the class itself is
responsible for backing up all the changes to local storage
