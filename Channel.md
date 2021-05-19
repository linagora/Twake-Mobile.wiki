## Models: Channel
The model contains all the information about a channel (public/private/direct), 
public and private channels belong to particular workspace, 
while direct channels belong to particular company

**List of fields in Channel model:**
| Field name     | Field type            | Field description                                                                   | Nullable? |
|----------------|-----------------------|-------------------------------------------------------------------------------------|-----------|
| id             | String                | Unique identifier of the given channel                                              | false     |
| name           | String                | Human readable name of the channel                                                  | false     |
| icon           | String                | Emoji short name like :emoji:, used as channel icon, direct channels don't have one | true      |
| description    | String                | Human readable description of channel's purpose                                     | true      |
| companyId      | String                | Unique identifier of parent company                                                 | false     |
| workspaceId    | String                | Unique identifier of parent workspace, direct channels have it set to 'direct'      | false     |
| membersCount   | int                   | Number of members, that the channel contains                                        | false     |
| members        | <int>[]               | List of members' identifiers, only direct channels have it non empty                | false     |
| visibility     | [[ChannelVisibility]] | Visibility type of the channel                                                      | false     |
| lastActivity   | int                   | Timestamp (in milliseconds), of when the last event occured in channel              | false     |
| lastMessage    | [[MessageSummary]]    | The last message sent to channel                                                    | true      |
| userLastAccess | int                   | Timestamp value (in milliseconds), when the user last accessed the given channel    | false     |
| draft          | String                | Unsent string by user, autosaved for further use                                    | true      |
| permissions    | <String>[]            | Permissions granted to app user to make changes in a given channel                  | false     |

**List of getters in Channel model:**
| Getter    | Type | Description                                                |
|-----------|------|------------------------------------------------------------|
| hasUnread | bool | Whether userLastAccess is less than lastActivity field     |
