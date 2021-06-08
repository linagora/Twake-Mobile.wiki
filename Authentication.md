## Models: Authentication
The model contains only JWToken pair and their expiration timestamps. 

**List of fields in Workspace model:**
| Field name        | Field type | Field description                                                 | Nullable? |
|-------------------|------------|-------------------------------------------------------------------|-----------|
| token             | String     | Main JWToken used to authenticate user with Twake backend         | false     |
| refreshToken      | String     | Token used to get a new JWToken after the current one has expired | false     |
| expiration        | int        | Timestamp, when main token expires                                | false     |
| refreshExpiration | int        | Timestamp, when refresh token expires                             | false     |



