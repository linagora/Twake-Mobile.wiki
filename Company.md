## Models: Company
The model contains all the information about a particular company, of which app user might have many.

**List of fields in Company model:**
| Field name        | Field type | Field description                                          | Nullable? |
|-------------------|------------|------------------------------------------------------------|-----------|
| id                | String     | UUID like company's unique identifier                      | false     |
| name              | String     | Human readable name given to company                       | false     |
| logo              | String     | Link to network resource which points to logo image        | true      |
| totalMembers      | int        | Number of collaborators invited to this company            | false     |
| selectedWorkspace | String     | Identifier of the last selected workspace in company       | true      |
| permissions       | <String>[] | Permissions granted to app user to make changes in company | false     |



