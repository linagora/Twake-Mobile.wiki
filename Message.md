## Models: Message
The model contains all the information regarding a single message, 
message is agnostic of the fact where it was submitted: public, private, direct channel or in a thread. 
Thus the same model is used for messages everywhere. 

**List of fields in Message model:**
| Field name       | Field type         | Field description                                                                              | Nullable? |
|------------------|--------------------|------------------------------------------------------------------------------------------------|-----------|
| id               | String             | Unique identifier of the given message                                                         | false     |
| threadId         | String             | Identifier of the parent thread (if any)                                                       | true      |
| channelId        | String             | Identifier of the parent channel (public/private/direct)                                       | false     |
| responsesCount   | int                | Number of responses to the message (only for channel level)                                    | false     |
| userId           | String             | Identifier of user, who submitted the message, might be absent, if the message was sent by bot | true      |
| appId            | String             | Identifier of bot, who submitted the message, might be absent, if the message was sent by user | true      |
| creationDate     | String             | Timestamp (in milliseconds), when the message was first submitted                              | false     |
| modificationDate | String             | Timestamp (in milliseconds), when the message was edited, usually is the same as creationDate  | false     |
| content          | [[MessageContent]] | The content of the message                                                                     | false     |
| reactions        | List<[[Reaction]]> | Reactions received by the given message from users                                             | false     |
| username         | String             | Username of the the user, who submitted the message                                            | false     |
| firstName        | String             | First name of the the user, who submitted the message                                          | true      |
| lastName         | String             | Last name of the the user, who submitted the message                                           | true      |
| thumbnail        | String             | Link to user's avatar, who submitted the message                                               | true      |


_Note: either userId or appId should be present_

**List of getters in Channel model:**
| Getter | Type   | Description                                                                                    |
|--------|--------|------------------------------------------------------------------------------------------------|
| hash   | int    | Pseudo unique hashCode of the message. See the calculation formula below                       |
| sender | String | Human readable string, either user's firstname + lastname or username (if firstname is absent) |
  

TODO figure out how to remove appID
