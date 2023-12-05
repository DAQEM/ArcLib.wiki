# What are Actions?

TLDR: An action is equivalent to an event.

Actions are fired every time something happens. Take the arc:on_break_block for example. The action name says if already. Every time a block gets broken, this action will be fired for the player who breaks the block.

Actions can have multiple Conditions and Rewards.

# All Actions

## Movement
#### Swim
- Type: `arc:on_swim`
- Description: This action is triggered when the player is swimming.

- Type: `arc:on_swim_start`
- Description: This action is triggered when the player starts swimming.

- Type: `arc:on_swim_stop`
- Description: This action is triggered when the player stops swimming.

#### Walk
- Type: `arc:on_walk`
- Description: This action is triggered when the player is walking.

- Type: `arc:on_walk_start`
- Description: This action is triggered when the player starts walking.

- Type: `arc:on_walk_stop`
- Description: This action is triggered when the player stops walking.

#### Sprint
- Type: `arc:on_sprint`
- Description: This action is triggered when the player is sprinting.

- Type: `arc:on_sprint_start`
- Description: This action is triggered when the player starts sprinting.

- Type: `arc:on_sprint_stop`
- Description: This action is triggered when the player stops sprinting.

#### Crouch
- Type: `arc:on_crouch`
- Description: This action is triggered when the player is crouching.

- Type: `arc:on_crouch_start`
- Description: This action is triggered when a crouch action begins.

- Type: `arc:on_crouch_stop`
- Description: This action is triggered when a crouch action is stopped.

#### Elytra Fly
- Type: `arc:on_elytra_fly`
- Description: This action is triggered during elytra flight.

- Type: `arc:on_elytra_fly_start`
- Description: This action is triggered when the elytra flight begins.

- Type: `arc:on_elytra_fly_stop`
- Description: This action is triggered when the elytra flight stops.

## Block
#### Place Block
- Type: `arc:on_place_block`
- Description: This action is triggered when a block is placed.

#### Break Block
- Type: `arc:on_break_block`
- Description: This action is triggered when a block is broken.

#### Interact Block
- Type: `arc:on_interact_block`
- Description: This action is triggered when interacting with a block.

#### Strip Log
- Type: `arc:on_strip_log`
- Description: This action is triggered when stripping a log.

#### Plant Crop
- Type: `arc:on_plant_crop`
- Description: This action is triggered when planting a crop.

#### Harvest Crop
- Type: `arc:on_harvest_crop`
- Description: This action is triggered when harvesting a crop.

## Entity
#### Death
- Type: `arc:on_death`
- Description: This action is triggered upon the player's death.

#### Get Hurt
- Type: `arc:on_get_hurt`
- Description: This action is triggered when the player gets hurt.

#### Kill Entity
- Type: `arc:on_kill_entity`
- Description: This action is triggered when an entity is killed.

#### Hurt Entity
- Type: `arc:on_hurt_entity`
- Description: This action is triggered when an entity is hurt.

#### Shoot Projectile
- Type: `arc:on_shoot_projectile`
- Description: This action is triggered when shooting a projectile.

#### Effect Added
- Type: `arc:on_effect_added`
- Description: This action is triggered when an effect is added.

#### Tame Animal
- Type: `arc:on_tame_animal`
- Description: This action is triggered when taming an animal.

#### Interact Entity
- Type: `arc:on_interact_entity`
- Description: This action is triggered when interacting with an entity.

#### Breed Animal
- Type: `arc:on_breed_animal`
- Description: This action is triggered when breeding animals.

## Item
#### Craft Item
- Type: `arc:on_craft_item`
- Description: This action is triggered when an item is crafted.

#### Drop Item
- Type: `arc:on_drop_item`
- Description: This action is triggered when an item is dropped.

#### Use Item
- Type: `arc:on_use_item`
- Description: This action is triggered when an item is used.

#### Throw Item
- Type: `arc:on_throw_item`
- Description: This action is triggered when an item is thrown.

#### Smelt Item
- Type: `arc:on_smelt_item`
- Description: This action is triggered when an item is smelted.

#### Enchant Item
- Type: `arc:on_enchant_item`
- Description: This action is triggered when an item is enchanted.

#### Brew Potion
- Type: `arc:on_brew_potion`
- Description: This action is triggered when brewing a potion.

#### Fished Up Item
- Type: `arc:on_fished_up_item`
- Description: This action is triggered when an item is fished up.

#### Grind Item
- Type: `arc:on_grind_item`
- Description: This action is triggered when grinding an item.

#### Use Anvil
- Type: `arc:on_use_anvil`
- Description: This action is triggered when using an anvil.

#### Hurt Item
- Type: `arc:on_hurt_item`
- Description: This action is triggered when an item is hurt.

## Player
#### Advancement
- Type: `arc:on_advancement`
- Description: This action is triggered upon achieving an advancement.

#### Eat
- Type: `arc:on_eat`
- Description: This action is triggered when the player eats.

#### Drink
- Type: `arc:on_drink`
- Description: This action is triggered when the player drinks.

#### Rod Reel In
- Type: `arc:on_rod_reel_in`
- Description: This action is triggered when reeling in a fishing rod.

#### Get Destroy Speed
- Type: `arc:on_get_destroy_speed`
- Description: This action is triggered when obtaining the destroy speed.

#### Get Attack Speed
- Type: `arc:on_get_attack_speed`
- Description: This action is triggered when obtaining the attack speed.