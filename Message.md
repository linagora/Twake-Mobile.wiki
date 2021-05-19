## Models: Message
The model contains all the information regarding a single message, 
message is agnostic of the fact where it was submitted: public, private, direct channel or in a thread. 
Thus the same model is used for messages everywhere. 

**List of fields in Message model:**
| Field name       | Field type         | Field description                                                                               | Nullable? |
|------------------|--------------------|-------------------------------------------------------------------------------------------------|-----------|
| id               | String             | Unique identifier of the given message                                                          | false     |
| threadId         | String             | Identifier of the parent thread (if any)                                                        | true      |
| channelId        | String             | Identifier of the parent channel (public/private/direct)                                        | false     |
| responsesCount   | int                | Number of responses to the message (only for channel level)                                     | false     |
| userId           | String             | Identifier of user, who submitted the message, might be absent, if the message was sent by bot  | false     |
| creationDate     | int                | Timestamp (in milliseconds), when the message was first submitted                               | false     |
| modificationDate | int                | Timestamp (in milliseconds), when the message was edited, usually is the same as creationDate   | false     |
| content          | [[MessageContent]] | The content of the message                                                                      | false     |
| reactions        | List<[[Reaction]]> | Reactions received by the given message from users                                              | false     |
| username         | String             | Username of the the user, who submitted the message                                             | false     |
| firstname        | String             | First name of the the user, who submitted the message                                           | true      |
| lastname         | String             | Last name of the the user, who submitted the message                                            | true      |
| thumbnail        | String             | Link to user's avatar, who submitted the message                                                | true      |
| draft            | String             | Unsent string by user, autosaved for further use (only exists in parent messages)               | true      |
| _isRead          | int                | binary value (int for easy storage in sqlite), indicates whether message is read by user or not, 1 by default | false      |


_Note: either userId or appId should be present_

**List of getters in Channel model:**
| Getter | Type   | Description                                                                                    |
|--------|--------|------------------------------------------------------------------------------------------------|
| hash   | int    | Pseudo unique hashCode of the message. See the calculation formula below                       |
| sender | String | Human readable string, either user's firstname + lastname or username (if firstname is absent) |
| isRead | String | wrapper around _isRead field, _isRead > 0 ? true : false                                       |
  
_Note:_
**hash** field is calulated as the sum of properties of the following fields:
- hashCode of id
- hashCode of content.originalStr
- sum of hashCodes of names of each reaction in reactions field
- sum of count of each reaction in reactions field

Example:
```dart
final hash = id.hashCode +
    content.originalStr.hashCode +
    reactions.fold(0, (acc, r) => acc + r.name.hashCode) +
    reactions.fold(0, (acc, r) => acc + r.name.hashCode) +
```
