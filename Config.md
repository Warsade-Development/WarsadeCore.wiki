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
Check [this](https://github.com/Warsade-Development/WarsadeCore/tree/master/src/main/java/com/warsade/core/config/providers) for more info.