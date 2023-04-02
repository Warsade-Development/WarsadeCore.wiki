## Command implementation
The command class uses org.bukkit.command.Command and CommandExecutor in background.

Creating a help command:

```java
public class HelpCommand extends Command {

    protected HelpCommand(Plugin plugin) {
        super(plugin, "help");
    }

    @Override
    public List<CommandArgument> getArguments() {
        return null;
    }

    @Override
    public void onErrorResponse(CommandSender sender, String[] args, String errorMessage) {
    }

    @Override
    public boolean onExecute(CommandSender sender, String[] args) {
        sender.sendMessage("Help: .......");
        return true;
    }
}
```
Check [Arguments](https://github.com/Warsade-Development/WarsadeCore/wiki/Arguments) for **#getArguments()** and **#onErrorResponse()** methods.

## Registering a command:
```java
getCommand("test").setExecutor(new TestCommand(Plugin plugin));
```

in your plugin.yml:
```
name: WarsadeCore
version: 1.0.0
main: com.warsade.core.Core
commands:
  test:
```