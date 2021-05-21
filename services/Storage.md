## Services: Storage
Storage service provides very thin abstraction layer above sqflite package.
Basically it only provides persistence mechanism only.

It's implemented as a class with a few static methods:
- insert - create a new entry in given table (replace if exists)
- multiInsert - create multiple entries in a given table (replace those which exist)
- select - query entries from given table, which satisfy given criteria
- first - light wrapper around select method, which returns the first element from result set
- rawSelect - last resort method, if you need to make complex query (with joins for ex.)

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

**Example usage of methods:**
1. insert
    ```dart
    final company = Company(id: "id", name: "name", logo: "http://logo.com");
    await Storage.insert(Table.company, company);
    ```
2. multiInsert
    ```dart
    final companies = [
        Company(id: "id1", name: "name1", logo: "http://logo.com");
        Company(id: "id2", name: "name2", logo: "http://logo.com");
    ];
    await Storage.multiInsert(Table.company, companies);
    ```
3. select
    ```dart
    await Storage.select(Table.company, where: "id = ?", whereArgs: ["id1"]);
    await Storage.select(Table.company, where: "name LIKE ?", whereArgs: ["Coca-Cola"]);
    ```
4. first
    ```dart
    await Storage.first(Table.company, where: "id = ?", whereArgs: ["id1"]);
    await Storage.first(Table.company, where: "name LIKE ?", whereArgs: ["Coca-Cola"]);
    ```
5. rawSelect
    ```dart
    await Storage.first(Table.company, where: "id = ?", whereArgs: ["id1"]);
    await Storage.first(Table.company, where: "name LIKE ?", whereArgs: ["Coca-Cola"]);
    ```
