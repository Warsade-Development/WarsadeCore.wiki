## What's an argument validator?
Argument validators is used to check all requirements for your argument and to set all required variables in your command.

## Implementation
You'll need to extend the RequirementValidator class

Example to validate if the current command sender is a Player:
```java
public class IsPlayerValidatorImpl extends RequirementValidator<Player> {

    @Override
    public void setupArgumentVariable(CommandArgument argument, Object result) {
        argument.setPlayer((Player) result);
    }

    @Override
    public RequirementValidatorResponse<Player> validate(Plugin plugin, CommandSender sender, String[] args) {
        if (sender instanceof Player) {
            getResponse().setResult((Player) sender);
        } else {
            getResponse().setErrorMessage("onlyInGame");
        }

        return getResponse();
    }

}
```
`RequirementValidator<Player>` means that the response object will be a player

**#setupArgumentVariable** is used to set the command variable according to the validation response. In the example above, if the command sender is a player the variable "player" in the command class will be set to "(Player) sender".

That's how it works in the background:
```java
public abstract class CommandArgument {

    Player player = null;

    public Player getPlayer() {
        return player;
    }

    public void setPlayer(Player player) {
        this.player = player;
    }

}
```
You can create an abstract class that extends CommandArgument to define your own variables setup if you want.
<br>
Check my implementation in the [WarsadeGuild plugin](https://github.com/Warsade-Development/WarsadeGuild/blob/master/src/main/java/com/warsade/guild/bukkit/commands/GuildCommandArgument.java)

## Registering validators
You'll need to add the validator on the **#getValidators** method of your argument class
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
        return Collections.singletonList(new IsPlayerValidatorImpl()); // or Arrays.asList() is there's more than 1 validator
    }

    @Override
    public void invoke(CommandSender sender, String[] args) {
        Player player = getPlayer();
        player.sendMessage("help: 2");
    }

}
```