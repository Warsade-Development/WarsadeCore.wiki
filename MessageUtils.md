## This class has some utilities for messages
`sendMessageList(CommandSender sender, List<String> message)` will send the provided list of messages to the CommandSender
<br>
```
replaceColor(String message)
replaceColor(List<String> message)
```
^ will add colors to the provided message
<br>
`replace(List<String> message, Object one, Object two)` works likely the String.replace() but this one is for lists.
`replace(List<String> message, Object[] one, Object[] two)` works likely the above one but this one supports multiples objects.
<br>
Example:
```java
        List<String> test = new ArrayList<>();
        test.add("{player}");
        test.add("{opponent}");
        replace(test, new String[]{"{player}", "{opponent}"}, new String[]{"Stanicc", "Gabileti"});
```
the output for the "test" list will be: ["Stanicc", "Gabileti"]