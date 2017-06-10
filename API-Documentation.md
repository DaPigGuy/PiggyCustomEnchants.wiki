To add a custom enchantment (Porkified III and Grappling I) to the item player is holding: 
```php
$item = $player->getInventory->getItemInHand(); //$player is the player
$ce = $this->getServer()->getPluginManager()->getPlugin("PiggyCustomEnchants");
$ce->addEnchantment($item, ["Porkified", "Grappling"], [3, 1], $check) //Enchants and level can be arrays or one specific value. Check arguments is not needed unless you would like to override checks (set to true). Enchant names, ids, or classes can be used.
$player->getInventory()->setItemInHand($item);
```

To add a (Porkified III and Grappling I) to an item in a certain slot (slot 50:
```php
$item = $player->getInventory->getItem(0); //$player is the player
$ce = $this->getServer()->getPluginManager()->getPlugin("PiggyCustomEnchants");
$ce->addEnchantment($item, ["Porkified", "Grappling"], [3, 1], $check) //Enchants and level can be arrays or one specific value. Check arguments is not needed unless you would like to override checks (set to true). Enchant names, ids, or classes can be used.
$player->getInventory()->setItem(0, $item);
```

To add an item with custom enchants (Porkified III and Grappling I):
```php
$item = Item::get(Item::BOW);
$ce = $this->getServer()->getPluginManager()->getPlugin("PiggyCustomEnchants");
$ce->addEnchantment($item, ["Porkified", "Grappling"], [3, 1], $check) //Enchants and level can be arrays or one specific value. Check arguments is not needed unless you would like to override checks (set to true). Enchant names, ids, or classes can be used.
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