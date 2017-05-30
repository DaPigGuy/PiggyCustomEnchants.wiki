To add a custom enchantment to the item player is holding:
```php
$item = $player->getInventory->getItemInHand(); //$player as in the player
$ce = $this->getServer()->getPluginManager()->getPlugin("PiggyCustomEnchants");
$ce->addEnchantment($item, $enchants, 3, $player, $sender, $slot, $check) //Enchants can be an array of enchantment names or just a string. You don't need to add $sender, $slot, or $check, but if you want to override checks, you can set it to false and you can set $slot and $sender to null.
```

To add a custom enchantment to an item in a certain slot:
```php
$item = $player->getInventory->getItem($slot); //$player as in the player and $slot as in the slot
$ce = $this->getServer()->getPluginManager()->getPlugin("PiggyCustomEnchants");
$ce->addEnchantment($item, $enchants, 3, $player, $sender, $slot, $check) //Enchants can be an array of enchantment names or just a string. If you don't have a sender, you can replace it with null. You don't need to add $check but if you want to override checks, you can set it to false.
```

To add a an item with custom enchants
```php
$item = Item::get(Item::BOW);
$ce = $this->getServer()->getPluginManager()->getPlugin("PiggyCustomEnchants");
$item = $ce->addEnchantment($item, $enchants, 3, $player, $sender, null, $check, false) //Enchants can be an array of enchantment names or just a string. If you don't have a sender, you can replace it with null. You don't need to add $check but if you want to override checks, you can set it to false.
$player->getInventory()->addItem($item);
```

To remove a custom enchant for an item in a certain slot:
```php
$ce = $this->getServer()->getPluginManager()->getPlugin("PiggyCustomEnchants");
$ce->removeEnchantment($item, CustomEnchants::PORKIFIED, $player, $slot);
```

To get an item with a custom enchant removed:
```php
$ce = $this->getServer()->getPluginManager()->getPlugin("PiggyCustomEnchants");
$item = $ce->removeEnchantment($item, CustomEnchants::PORKIFIED, $player, $slot, false);
```

To check if a item has an enchant:
```php
$ce = $this->getServer()->getPluginManager()->getPlugin("PiggyCustomEnchants");
$enchantment = $ce->getEnchantment($item, CustomEnchants::PORKIFIED); //$item is the item
if($enchantment !== null){
    //Item has enchantment
}
```

To check if you can enchant the item:
```php
$ce = $this->getServer()->getPluginManager()->getPlugin("PiggyCustomEnchants");
if($ce->canBeEnchanted($item, CustomEnchants::PORKIFIED, 3)){
    //Can be enchanted
}
```