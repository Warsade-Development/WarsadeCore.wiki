## Arguments implementation
```java
public class TwoArgument extends CommandArgument {

    public TwoArgument(Plugin plugin) {
        super(plugin, "2");
    }

    @Override
    public int getArgsSize() {
        return 1;
    }

    @Override
    public List<RequirementValidator<?>> getValidators() {
        return null;
    }

    @Override
    public void invoke(CommandSender sender, String[] args) {
        sender.sendMessage("help: 2");
    }
    
}
```

**#getArgsSize** is used to check if the required args size for this argument match the passed **String[] args**.
<br>
For example:
<br>
**/guild invite (player)**
<br>
<br>
^ this argument will require an args size of 2 as it'll check the args like that:
<br>
`["invite", "player"]`

Check [ArgumentValidator](https://github.com/Warsade-Development/WarsadeCore/wiki/Argument-validators) for the **#getValidators** method

## Registering arguments
Add the argument on the **#getArguments** method of your command class.

```java
public class HelpCommand extends Command {

    protected HelpCommand(Plugin plugin) {
        super(plugin, "help");
    }

    @Override
    public List<CommandArgument> getArguments() {
        return Collections.singletonList(new TwoArgument(getPlugin())); // or Arrays.asList() if there's more than 1 argument.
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