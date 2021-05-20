## Models: User Account
The model contains all the information about user (any user, not just the app user).

**List of fields in User Account model:**
| Field name | Field type | Field description                                                 | Nullable? |
|------------|------------|-------------------------------------------------------------------|-----------|
| id         | String     | User's unique identifier                                          | false     |
| email      | String     | User's registered email                                           | false     |
| firstname  | String     | User's first name                                                 | true      |
| lastname   | String     | User's last name                                                  | true      |
| username   | String     | Username used in mentions                                         | false     |
| thumbnail  | String     | Link to network resource from which user's avatar can be obtained | true      |
| consoleId  | String     | User's identifier in Twake Console management system              | true      |
| statusIcon | String     | Emoji code used as user's status icon                             | true      |
| status     | String     | Text describing user's current status                             | true      |
| language   | String     | User's preferred locale                                           | true      |

