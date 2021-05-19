New state management is proposed to be rewritten entirely using Cubits, thus eliminating the need for event sourcing, and removes some boilerplate.

**List of Cubits in proposed state management:**
| Cubit           | Dependends on                        | Description               |
|-----------------|--------------------------------------|---------------------------|
| Synchronization | _                                    | [[Synchronization Cubit]] |
| Authentication  | _                                    | [[Authentication Cubit]]  |
| Account         | _                                    | [[Account Cubit]]         |
| Companies       | Synchronization                      | [[Companies Cubit]]       |
| Workspaces      | Synchronization, Companies           | [[Workspaces Cubit]]      |
| Channels        | Synchronization, Workspaces          | [[Channels Cubit]]        |
| Messages        | Synchronization, Channels            | [[Messages Cubit]]        |
| Threads         | Synchronization, Messages            | [[Threads Cubit]]         |
| File Upload     | _                                    | [[File Upload Cubit]]     |
| Mentions        | _                                    | [[Mentions Cubit]]        |
| Navigator       | Synchronization                      | [[Navigator Cubit]]       |
| Badges          | _                                    | [[Badges Cubit]]          |

**List of proposed models to hold data:**
| Model              | Used by cubits                                                                      |
|--------------------|-------------------------------------------------------------------------------------|
| [[Authentication]] | [[Authentication Cubit]]                                                            |
| [[User Account]]   | [[Account Cubit]], [[Messages Cubit]], [[Threads Cubit]], [[Mentions Cubit]]        |
| [[Company]]        | [[Companies Cubit]]                                                                 |
| [[Workspace]]      | [[Workspaces Cubit]]                                                                |
| [[Channel]]        | [[Channels Cubit]]                                                                  |
| [[Message]]        | [[Messages Cubit]], [[Threads Cubit]]                                               |
| [[Globals]]        | Globally accessible                                                                 |
| [[File]]           | [[File Upload Cubit]]                                                               |

