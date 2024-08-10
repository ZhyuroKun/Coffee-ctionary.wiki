## Rewritten Mechanics:

These are the game mechanices that has been rewritten by the addon

<details>
<summary>[Expand]</summary>

### Unnatural Regeneration:

**Health bar points will no longer regenerate naturally**

Even if the hunger bar points are full, the health bar points won't regenerate

.

**How to properly regenerate the health bar points?**

Health bar points now requires [Healing Items](https://github.com/ZhyuroKun/Coffee-ctionary/wiki/Arduous/_edit#healing-items) to regenerate. Healing Items restores 1.5 health points per each uses

***

### Conditional Navigation:

**Coordinates will be hidden by default**

Even if it was enabled when creating the world, the coordinates will be hidden when entering the world. Enabling it on the world settings after entering the world won't help, the coordinates will be hidden when closing the world settings

.

**How to properly enable the coordinates?**

Obtain a Compass, then hold it. Once it held, the coordinates will appear

***

### Randomized Respawn Radius:

**The respawn distance is `128` blocks away from the world spawn point**

Bed's respawn point is not affected

</details>

***

## Healing Items:

### Healing Salve:

<img src="https://github.com/user-attachments/assets/15be8bc7-5660-48b7-a9d6-b56bf27658a8" width="350" height="71">

Durability: `8`

.

### Plaster:

<img src="https://github.com/user-attachments/assets/f01ff60f-172f-4b15-9f1d-35308371368e" width="125" height="77">

Durability: `16`

.

### Bandage:

<img src="https://github.com/user-attachments/assets/03cfaa02-df26-4ca1-bc4c-3f4c1a505807" width="215" height="100">

Durability: `32`

.

### Medkit:

<img src="https://github.com/user-attachments/assets/febddf28-c095-4979-beb6-dcd9108fb592" width="215" height="100">

Durability: `64`

.

### Enchanted Medkit:

<img src="https://github.com/user-attachments/assets/09739afa-92de-4119-a411-279b00caf1f3" width="125" height="77">

Durability: `128`

***

## Additional Health Bar:

### Heart Shard Ore:

<img src="https://github.com/user-attachments/assets/dca4e596-448e-4280-a326-1922ed73df09" width="350" height="174">

Rarely generates at `Y: 32 to Y:-32`. Drops `3-6` Heart Shards & `2-5` Experience Orbs when mined

.

### Heart Shard:

<img src="https://github.com/user-attachments/assets/e8c93dec-316e-4e15-bd40-04dbb10299be" width="160" height="69">

Used for crafting the Heart Crystal. Can be obtained by mining the Heart Shard Ore

.

### Heart Crystal:

<img src="https://github.com/user-attachments/assets/3e507265-de6e-478b-b07e-17413b148400" width="215" height="100">

Used for adding `2` additional hearts to the base hearts. Can only be used `10x` times

***

## Miscellaneous Features:

### Moprhine:

<img src="https://github.com/user-attachments/assets/67e315eb-ea38-4257-88b5-15bb0c8031ab" width="125" height="77">

Clears Mining Fatigue, Nausea, Poison, Slowness, Weakness & Wither on consume

.

### Heart Pad:

<img src="https://github.com/user-attachments/assets/50e2b946-9a34-4eab-a592-6084c715e457" width="215" height="100">

Regenerates the health bar points when stepped on

***

## In-Game Configuration Commands:

These commands can be executed to enable/disable the [Rewritten Mechanics](https://github.com/ZhyuroKun/Coffee-ctionary/wiki/Arduous/_edit#rewritten-mechanics)

.

### Unnatural Health -Configuration Commands:

**Enable:** `/tag @s remove natural_regeneration_true`

**Disable:** `/tag @s add natural_regeneration_true`

.

### Conditional Navigation -Configuration Commands:

**Enable:** `/tag @s remove coordinate`

**Disable:** `/tag @s add coordinate`

.

### Randomized Respawn Radius -Configuration Commands:

**Enable:** `/tag @s remove random_respawn_false`

**Disable:** `/tag @s add random_respawn_false`