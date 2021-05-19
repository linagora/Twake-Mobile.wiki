## Models: Reaction
Complementary model to hold reaction to a particular message.

**List of fields in Reaction model:**
| Field name | Field type | Field description                                       | Nullable? |
|------------|------------|---------------------------------------------------------|-----------|
| name       | String     | Emoji unicode (renderable)                              | false     |
| users      | <String>[] | List of users' identifiers, who reacted with this emoji | false     |
| count      | int        | number of users reacted with this emoji                 | false     |
