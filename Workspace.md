## Models: Workspace
The model contains all the information about a particular workspace, there could be many workspaces in single company.

**List of fields in Workspace model:**
| Field name     | Field type | Field description                                                                         | Nullable? |
|----------------|------------|-------------------------------------------------------------------------------------------|-----------|
| id             | String     | UUID like workspace's unique identifier                                                   | false     |
| name           | String     | Human readable name given to workspace                                                    | false     |
| logo           | String     | Link to network resource which points to logo image                                       | true      |
| companyId      | String     | Identifier of the parent company, to which workspace belongs                              | false     |
| totalMembers   | int        | Number of collaborators invited to this workspace                                         | false     |
| userLastAccess | int        | Timestamp value (in milliseconds), when the user last accessed the given workspace        | false     |
| permissions    | <String>[] | Permissions granted to app user to make changes in given workspace                        | false     |



