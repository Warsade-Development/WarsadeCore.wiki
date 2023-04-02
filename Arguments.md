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

Check ArgumentValidator for the **#getValidators** method