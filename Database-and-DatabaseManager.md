## Database
This is an abstract class that provides all the current storage type implementation.
Check [MySQLDatabaseImpl](https://github.com/Warsade-Development/WarsadeCore/blob/master/src/main/java/com/warsade/core/database/impl/MySQLDatabaseImpl.java) for more info

You can create new storage types by extending the Database class. Not needed if you just want to use MySQL or SQLite.

Database connection is handled automatically, you'll just need to use the default sql methods:
```java
boolean execute(String sql)
int executeUpdate(String sql)
ResultSet executeQuery(String sql, Consumer<ResultSet> -> {
// do whatever you want with the result set
});
```

## DatabaseManager
This is used to open the database connection and handle it.
<br>
DatabaseManager provides 1 abstract method
`createDefaultTables()` that will be used to create the default tables after the connection is opened.

Check [the implementation in the guild plugin](https://github.com/Warsade-Development/WarsadeGuild/blob/master/src/main/java/com/warsade/guild/database/GuildDatabaseManager.java) to see how it works exactly.

## Setting DatabaseManager
For this example, I'll use the implementation in the guild plugin:
```java
GuildDatabaseManager databaseManager = new GuildDatabaseManager(this).initDatabase(new DatabaseConfig(FileConfiguration storageFile));
// do whatever you want with your database manager implementation
Database database = databaseManager.getDatabase();
// use database to do sql things, shuch as saving, deleting and loading data
```

Check [DatabaseConfig](https://github.com/Warsade-Development/WarsadeCore/blob/master/src/main/java/com/warsade/core/config/providers/DatabaseConfig.java) and [storage.yml](https://github.com/Warsade-Development/WarsadeGuild/blob/master/src/main/resources/storage.yml) to see how to create one.