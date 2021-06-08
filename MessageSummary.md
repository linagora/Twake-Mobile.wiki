## Models: Message Summary
This a complementary model which is used to hold information about last message in a given channel.
Also used to hold push notification data.

**List of fields in Message Summary model:**
| Field name | Field type | Field description                                                            | Nullable? |
|------------|------------|------------------------------------------------------------------------------|-----------|
| date       | int        | Timestamp (in milliseconds), when the last message was submitted             | false     |
| sender     | String     | Unique identifier of the user who submitted the message                      | false     |
| senderName | String     | Human readable name of the sender, usually first name + last name            | false     |
| title      | String     | Description of where the message was submitted (company, workspace, channel) | false     |
| text       | String     | Text content of the message                                                  | true      |

Example JSON:
```json
{
    "date": 1621233242000,
    "sender": "46a68a02-1dcc-11eb-95bd-0242ac120004",
    "sender_name": "Firstname Lastname",
    "title": "General in TestCompany • Analytics",
    "text": "some text"
}
```
