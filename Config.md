## Usage
With this class, you can create Config in an easier way
```java
Config config = new Config(Plugin plugin, String fileName);
```

an example to create the settings and storage files:
```java
    Config storage = new Config(this, "storage");
    Config settings = new Config(this, "settings");

    // loading files
    storage.load();
    settings.load();
```

to use Config as a FileConfiguration, use the **#get()** method:
```java
FileConfiguration config = settings.get();
config.getString()...
config.getInt()...
config.set()...
```
and to save the file, use the **#save()** method:
`settings.save();`

## Versioning
The config version is set to 1.0.0 by default. Every time the load method is called, it'll check if the version specified in the file and the plugin version matches, if not, it'll update the file with new values (if there's one) automatically.

Example with storage.yml file:
```
version: 1.0.0

Database:
  hostname: "localhost"
  port: 3306
  database: "warsade"
  username: "root"
  password: ""
```

Imagine that the plugin version was 1.0.0 with this file ^. Now I've implemented an option to use mysql or sqlite in the plugin, this is how the storage looks like now:
```
Database:
  mysql: false
  hostname: "localhost"
  port: 3306
  database: "warsade"
  username: "root"
  password: ""
```

How it can be updated automatically? Just go to your plugin.yml and change the version.
<br>
Example:
<br>
change
```
name: WarsadeCore
version: 1.0.0
```
<br>
to
```
name: WarsadeCore
version: 1.1.0
```

and the plugin will update all existing files to the new plugin version.

## Providers
There are some already pre-made config implementations, check [this](https://github.com/Warsade-Development/WarsadeCore/tree/master/src/main/java/com/warsade/core/config/providers) for more info.

[DatabaseConfig](https://github.com/Warsade-Development/WarsadeCore/blob/master/src/main/java/com/warsade/core/config/providers/DatabaseConfig.java) is used to handle the configuration of the database.
the config file needs to have:
```
version: 1.0.0

Database:
  mysql: false
  hostname: "hostname"
  port: 3306
  database: "database"
  username: "username"
  password: "password"
```

[ItemSchemaConfig](https://github.com/Warsade-Development/WarsadeCore/blob/master/src/main/java/com/warsade/core/config/providers/ItemSchemaConfig.java) is used to create ItemStacks trought configs. Here's an example:
```java
        ItemSchemaConfig guildChestItemSchema = ItemSchemaConfig.buildItemSchemaByConfig(
                "GuildChest.item",
                "guildchest",
                getPlugin().getSettings().get()
                );
        ItemStack guildChestItemStack = guildChestItemSchema.toItemStack();
```
"GuildChest.item" is the path of the item configuration
<br>
"guildchest" is the key of the item that'll be used as an id by the ItemSchema
<br>
getPlugin().getSettings().get() is the configuration file where this item is located

Here's the configuration in the settings.yml file for the guild chest item:
```
GuildChest:
  item:
    name: "eGuild chest"
    lore:
      - ""
      - "&a* &fPlace this chest to"
      - "&a* &fclaim a &c32x32 &farea"
      - "&a* &ffor your guild"
      - ""
    id: "CHEST"
    data: 0
    glow: true
```
you can also include "slot: NUMBER" if you want to specify a slot for the ItemSchema.

[MenuConfig](https://github.com/Warsade-Development/WarsadeCore/blob/master/src/main/java/com/warsade/core/config/providers/MenuConfig.java) is likely the **ItemSchemaConfig** but instead of items, this one is used for menus.

**MenuConfig** has 2 constructors:
```java
MenuConfig(Config config, String key)
MenuConfig(FileConfiguration configuration, String path)
```
the first one will get the menu in the config file using only the key (the menu name), the final path will be: "Menus.key".
<br>
the last one will get the menu using the provided path.

here's an example about the menu configuration in the config file:
```
Menus:
  menu:
    name: "This is a menu"
    rows: 3
    items:
      item1:
       ... follow the ItemSchema item configuration
```

[MessagesConfig](https://github.com/Warsade-Development/WarsadeCore/blob/master/src/main/java/com/warsade/core/config/providers/MessagesConfig.java) is used to handle messages in your plugin in an easier way. Here's how you use it:
```java
MessagesConfig messagesConfig = new MessagesConfig(Config langConfig); // it's your lang config file. Can be something like: Config lang = new Config(this, "lang");
String message1 = messagesConfig.getMessage("message1");
List<String> message2 = messages.getMessageList("message2");
```
colors are replaced automatically.