## ItemBuilder is used to create ItemStacks with a easier way
To start, you can create a new ItemBuilder based on a Material:
```java
new ItemBuilder(Material material)
```
or with an already existing ItemStack
```java
new ItemBuilder(ItemStack itemStack)
```

## Methods
```java
setDurability(int durability)
setName(String name)
setLore(List<String> lore)
setAmount(Integer amount)
addEnchantment(Enchantment enchantment, Integer level)
addUnsafeEnchantment(Enchantment enchantment, Integer level)
hideEnchantments()
```

## Implementation
After creating you item builder, you can the **#build** method to get the ItemStack.
```java
ItemStack itemStack = new ItemBuilder(Material.STONE)
                              .setName("This is a stone!")
                              .setLore(Arrays.asList("", "Item lore", ""))
                              .build();
```