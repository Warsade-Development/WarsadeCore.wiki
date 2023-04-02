## What's an ExpirableMap
ExpirableMaps extends from ConcurrentHashMap and is used to auto-remove keys after a set time.
It uses generic values for the key and value (ExpirableMap<Key, Value>)

## Implementation
```java
        ExpirableMap<String, String> expirableMap = new ExpirableMap<>(TimeUnit.SECONDS.toMillis(10), (key, value) -> {
            System.out.println("key " + key + " has been auto-removed from the map due to time expire."); // output: key a ...
            System.out.println("Value: " + value); //output: Value: b
        });

        expirableMap.put("a", "b");
```
in the above example, the map will expire keys after 10 seconds based on `TimeUnit.SECONDS.toMillis(10)`.