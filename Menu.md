## Implementation
All menus implements the [Menu<T> interface](https://github.com/Warsade-Development/WarsadeCore/blob/master/src/main/java/com/warsade/core/menu/Menu.java), T is used to get the value that your menu works with.
For example, if I have a menu that needs a Guild to set items, T will be Guild. You can leave it as **Void** if you don't want to specify a value for this menu.

The Menu implementation uses [Inventory-Framework](https://github.com/DevNatan/inventory-framework) in the background, check it out if you want more details.

When creating menus, make sure you've implemented the 2 default constructors:
```java
    public MenuClass() {
    }

    public MenuClass(MenuConfig menuConfig) {
        super(menuConfig);
    }
```

## NormalMenu
```java
public class TestNormalMenu extends NormalMenu<Void> {

    public TestNormalMenu() {
    }

    public TestNormalMenu(MenuConfig menuConfig) {
        super(menuConfig);
    }

    @Override
    public Consumer<MenuContext> onOpen(Player player, Void data) {
        return menuContext -> {
        };
    }

    @Override
    public void onClose(Player player) {
    }

}
```
onOpen is called when the menu is opened to the player, here's where you will add items to the menu.

## PaginatedMenu
PaginatedMenu implementation is a little different from the NormalMenu but the base code is the same.

First of all, PaginatedMenus need to receive 2 values:
<br>
`<T, K>`
<br>
T = The pagination item type. In the below example, the pagination item will be a Player as the menu will show all online players.
<br>
K = the menu value from the Menu interface.

```java
public class TestPaginatedMenu extends PaginatedMenu<Player, Void> {

    public TestPaginatedMenu() {
    }

    public TestPaginatedMenu(MenuConfig menuConfig) {
        super(menuConfig);
    }

    @Override
    public List<Player> getItems(Player player, Void data) {
        return new ArrayList<>(Bukkit.getOnlinePlayers());
    }

    @Override
    public Consumer<MenuContext> onOpen(Player player, Void data) {
        return menuContext -> {
        };
    }

    @Override
    public void onClose(Player player) {
    }

    @Override
    public ItemStack getViewItemStack(Player value) {
        return new ItemBuilder(Material.STONE).setName(value.getName()).build();
    }

    @Override
    public void onItemClick(MenuSlotClick<Player> onClick) {
        // called when a paginated item is clicked
        // to get the current clicked player use onClick.getMenuSlot().getData()
    }

}
```

## Layout
layout is used to define where paginated/ornament items will be placed in the menu.

<br>
**X** = used for empty slots
<br>
**O** = the slot to place the paginated item
<br>
**<** = the slot to place the previous page item
<br>
**>** = the slot to place the item next page item
<br>
the layout should be exactly as a minecraft inventory and need to match the amount of rows from the MenuConfig class.

#### Ornament items
you can add an item placeholder throught the layout config:
```
    layout:
      value:
        - "XXXXTXXXX"
        - "XXXXXXXXX"
        - "XOOOXXXXX"
        - "XOOOXXXXX"
        - "X<X>XXXXX"
        - "XXXXXXXXX"
      placeholders:
        t:
          useCustomNameAndLore: false
          id: "CHEST"
          data: 0
          glow: false
```
with this configuration, the char T will be replaced with a chest item.

## MenuConfig
For the MenuConfig implementation, check [MenuConfig class](https://github.com/Warsade-Development/WarsadeCore/blob/master/src/main/java/com/warsade/core/config/providers/MenuConfig.java)
<br>
In the config file, follow this structure for the menu configuration:
```
Menus:
  testMenuConfig:
    name: "Menu name"
    rows: 3
    layout:
      value:
        - "XXXXTXXXX"
        - "XXXXXXXXX"
        - "XXXXXXXXX"
      placeholders:
        t:
          useCustomNameAndLore: false
          id: "CHEST"
          data: 0
          glow: false
    items: # this won't be added automatically to the menu, you'll need to get all items throught Menu#getMenuConfig().getItems() and attach them menually.
      default:
        name: "Item name"
        lore:
          - ""
          - "Item lore"
          - ""
        id: "STONE"
        data: 0
        glow: false
        slot: 3
```

## Menu methods
```java
    String getInventoryTitle();

    void openInventory(Player player);
    void openInventory(Player player, T data);
    void openInventory(Player player, Map<String, Object> initialData, T object);
    void closeInventory(Player player);

    MenuSlot getSlot(int slot);
    MenuSlot getSlotByItemStack(ItemStack itemStack);

    void attachSlot(MenuSlot menuSlot, MenuContext menuContext);
```

## Final menu implementation
```java
public class TestNormalMenu extends NormalMenu<Void> {

    public TestNormalMenu() {
    }

    public TestNormalMenu(MenuConfig menuConfig) {
        super(menuConfig);
    }

    @Override
    public Consumer<MenuContext> onOpen(Player player, Void data) {
        return menuContext -> {
            attachSlot(new MenuSlotImpl<Void>(1, new ItemBuilder(Material.STONE).build(), onSlotClick -> {
                // called when the player clicks on this slot
            }), menuContext);
            // ^ will add the desired item to the menu

            attachSlot(new MenuSlotImpl<Void>(1, new ItemBuilder(Material.STONE).build(), data, onSlotClick -> {
                // called when the player clicks on this slot
            }), menuContext);
            // ^ will add the desired item to the menu and will set current slot data to the passed one.
            // you can get the slot data by using menuSlot.getData()
        };
    }

    @Override
    public void onClose(Player player) {
    }

}
```
To open the menu you can use:
```java
new TestNormalMenu().openInventory(player);
// or with a menu value
new TestNormalMenu().openInventory(player, value);
```

## Registering menus
Menus need to be registered. [CorePlugin](https://github.com/Warsade-Development/WarsadeCore/blob/master/src/main/java/com/warsade/core/CorePlugin.java) class provides the method to register a new menu:
<br>
`registerMenus(Menu<?>... menus)`
<br>

In your main class, add the following:
```java
        registerMenus(
                new TestNormalMenu(new MenuConfig(Config config, "testMenuConfig")),
                new TestPaginatedMenu(new MenuConfig(Config config, "paginatedMenuConfig"))
        );
```