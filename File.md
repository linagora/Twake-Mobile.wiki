## Models: File
This model contains the information about uploaded files

**List of fields in File model:**

| Field name | Field type | Field description                               | Nullable? |
|------------|------------|-------------------------------------------------|-----------|
| id         | String     | Unique identifier of the file in Twake storage  | false     |
| name       | String     | Name of the file, as it stored in Twake storage | false     |
| preview    | String     | Relative link to preview image of the file      | true      |
| download   | String     | Relative link to download the file              | false     |
| size       | int        | The size of the file in bytes                   | false     |
