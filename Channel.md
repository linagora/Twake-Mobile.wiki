## Models: Channel
The model contains all the information about a channel (public/private/direct), 
public and private channels belong to particular workspace, 
while direct channels belong to particular company

**List of fields in Workspace model:**
| Field name   | Field type      | Field description                                                                   | Nullable? |
|--------------|-----------------|-------------------------------------------------------------------------------------|-----------|
| id           | String          | Unique identifier of the given channel                                              | false     |
| name         | String          | Human readable name of the channel                                                  | false     |
| icon         | String          | Emoji short name like :emoji:, used as channel icon, direct channels don't have one | true      |
| description  | String          | Human readable description of channel's purpose                                     | true      |
| membersCount | int             | Number of members, that the channel contains                                        | false     |
| lastActivity | int             | Timestamp (in milliseconds), of when the last event occured in channel              | false     |
| lastMessage  | [[LastMessage]] |                                                                                     |           |

  @JsonKey(name: 'last_message', defaultValue: {})
  Map<String, dynamic> lastMessage;

  @JsonKey(name: 'user_last_access', defaultValue: 0)
  int lastAccess;

  @JsonKey(
    name: 'has_unread',
    // defaultValue: 0,
    fromJson: boolToInt,
    toJson: boolToInt,
  )
  int hasUnread;

  @JsonKey(name: 'messages_unread', defaultValue: 0)
  int messagesUnread;

  @JsonKey(name: 'is_selected', defaultValue: 0)
  int isSelected;

  @JsonKey(defaultValue: <String>[])
  List<String> permissions;

