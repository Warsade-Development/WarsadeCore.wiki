Welcome to the WarsadeCore wiki!

## Adding the core to your project
With maven:
```
<repositories>
   <repository>
     <id>core-repository</id>
     <url>https://maven.pkg.github.com/warsade-development/warsadecore</url>
   </repository>
</repositories>

<dependency>
  <groupId>com.warsade.core</groupId>
  <artifactId>core</artifactId>
  <version>VERSION</version>
</dependency>
```
With gradle:
```
repositories {
    maven { url = uri("https://maven.pkg.github.com/warsade-development/warsadecore") }
}

compileOnly("com.warsade.core:core:VERSION")
```
For the latest version, check [package info](https://github.com/Warsade-Development/WarsadeCore/packages/1828272)

## CorePlugin
After adding the core to your project, you'll need to use the "CorePlugin" class to be able to use the core features.
<br>
so, in your main class, instead of extending JavaPlugin you'll extend CorePlugin:
```java
public class Main extends CorePlugin {

    @Override
    public void onEnable() {
        super.onEnable(); // required, don't remove it.

        // your code

        getLogger().info("Plugin enabled");
    }

    @Override
    public void onDisable() {
        super.onDisable();

        // your code

        getLogger().info("Plugin disabled");
    }

}
```
and add the core plugin as a dependency in your plugin.yml:
```
name: Test
version: 1.0.0
main: Main
depend:
  - WarsadeCore
```

CorePlugin provide some methods:
```
loadConfigs() // will be called automatically
registerCommands(); // will be called automatically
registerListeners(); // will be called automatically
registerMenus(Menu<?>... menus);
```

## Full implementation
```java
public class Main extends CorePlugin {

    @Override
    public void onEnable() {
        super.onEnable();

        getLogger().info("Plugin enabled");
    }

    @Override
    public void onDisable() {
        super.onDisable();
        getLogger().info("Plugin disabled");
    }

    @Override
    public void loadConfigs() {
        super.loadConfigs();
        // load config files code
    }

    @Override
    public void registerListeners() {
        super.registerListeners();
        // code to register listeners
    }

    @Override
    public void registerCommands() {
        super.registerCommands();
        // code to register menus
    }
    
}
```

Now you are able to continue with wiki.
* [Command](https://github.com/Warsade-Development/WarsadeCore/wiki/Command)
* [Config](https://github.com/Warsade-Development/WarsadeCore/wiki/Config)
* [Menu](https://github.com/Warsade-Development/WarsadeCore/wiki/Menu)
* [MessageUtils](https://github.com/Warsade-Development/WarsadeCore/wiki/MessageUtils)
* [Pair](https://github.com/Warsade-Development/WarsadeCore/wiki/Pair)
* [ItemBuilder](https://github.com/Warsade-Development/WarsadeCore/wiki/ItemBuilder)
* [ExpirableMap](https://github.com/Warsade-Development/WarsadeCore/wiki/ExpirableMap)
* [Database and DatabaseManager](https://github.com/Warsade-Development/WarsadeCore/wiki/Database-and-DatabaseManager)
* [DataDao and DataRepository](https://github.com/Warsade-Development/WarsadeCore/wiki/DataDao-and-DataRepository)