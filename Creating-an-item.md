# Create the item
```java
ItemFramework.init(this);
CustomItem item = ItemFramework.createCustomItem(100);
```
# Edit name and description, create a click action and build it
```java
ItemStack stack = item.setName("&aHello World")
  .setClickAction(e -> e.getPlayer.sendMessage("Hello"))
  .build();
```
# Give it to the player
```java
player.getInventory().addItem(stack);
```