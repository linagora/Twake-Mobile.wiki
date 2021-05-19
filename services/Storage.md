## Services: Storage
Storage service provides very thin abstraction layer above sqflite package.
Basically it only provides persistence mechanism only.

It's implemented as a class with a few static methods:
- insert - create a new entry in given table (replace if exists)
- multiInsert - create multiple entries in a given table (replace those which exist)
- select - query entries from given table, which satisfy given criteria

List of available tables:
- user_account
- company
- workspace
- channel
- message
- globals

Each of the above given table is in one to one correspondence with [[State management]] models.
In order to reduce errors, service provides a special **Table** enum, which holds all available table names.
If you decide to add another model, which requires persistency, then you have to also create another 
entry in **Table** enum.
