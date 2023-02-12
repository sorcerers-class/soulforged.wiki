(Technically they're tools because pickaxes and stuff are included in category... Or are pickaxes weapons?)

# Weapons
Weapons are a category of equipment that includes tools, and are all sorts of things, such as swords, spears, maces, and pickaxes. They are made from three components- the head, the handle, and the binding. These affects the weapons total damage, speed, durability, more more, similar to armor. This page will also cover some weapon-related mechanics. 
Each weapon has a number of attributes depending on what type of weapon it is, and the materials it is constructed from. Enchantments can further change these attributes, but those are not covered on this page. 

## Weapon Attributes
A weapon has some weapon attributes, which are always the same, regardless of the attack used. These are the following:

- Speed 
- Weight
- Durability
- Size
- XP Capacity/Absorption

### Speed
The speed of a weapon is affected by the type of weapon, and the total weight of it. In general, smaller, easier to handle weapons are faster, as are lighter one, while bigger and heavier weapons are slower.
The attack speed of a weapon is calculated with
((weight)÷800)÷(speed multiplier)=attack delay
"weight" refers to the combined weight of every weapon component, and the "speed multiplier" is an attribute innate to every weapon type.
This means that a lower total number is better, as it means there is a shorter delay between each fully charged attack.

### Weight
The weight of a weapon is simply the weight of all of its components added together. This is relevant for speed, and for blunt damage (though the handle counts for less for that), and has effect in and of itself in that the player needs higher strength to be able to effectively handle higher weapons. 
The weight of a weapon also affects its parries: Heavier weapons have a larger Parry Magnitude, and drain more stamina.
The parry magnitude of a weapon affects how heavily the opponents attack speed is slowed down, and is calculated as follows:
(1÷(weight))×500=slowdown
The slowdown is a percentage decrease in attack speed, so for example, a weight of 100 means the opponent will attack 50% (0.5) slower, and a weight of 2000 75% (0.25) slower.
The parry magnitude could be displayed as 1-(parry magnitude), leading to bigger numbers being better, which is more intuitive.

In addition to all of this, a higher weight means more stamina drained from both sides (though you only lose 1/6th as much stamina as the one being parried).
At 2000 weight, the stamina drained will be 60, increasing by 15 for every 500 more weight, and decreasing the same amount for every 500 less weight.

### Durability
The durability of a weapon is the result of the weapon type and the materials it is made from. The specifics are still a WIP.

### Size
The size of a weapon doesn't directly interact with other aspects of a weapon, but it affects parrying. The specifics of parrying are detailed further down, but for this attribute, the larger a weapon is, the less frequently it can be used to attempt a parry, but if a parry succeeds it is more devastating for the opponent.

- **Small** weapons have a Parry Cooldown of 1 second, but a Parry Force of 0.4 seconds.
- **Medium** weapons have a Parry Cooldown of 1.5 seconds, but a Parry Force of 1 second.
- **Large** weapons have a Parry Cooldown of 2.5 seconds, but a Parry Force of 3 seconds.
- **Very Large** weapons have a Parry Cooldown of 4 seconds, but a Parry Force of 7 seconds.

### XP Capacity/Absorption
XP Capacity (XPC) and XP Absorption (XPA) are integral to the enchantment system, and determine how many enchantments can be put onto a weapon, and how easy it is to do so. This page will not go over them in much more detail, but they are mainly determined by the materials the weapon components are made from.

## Attack Attributes
In addition to weapon attributes, all weapons have at least one attack, with some having two or three. These additional attacks can be triggered by either double clicking (DC) or holding and releasing the click (HC). These typically cost stamina, while the regular attack doesn't. The attributes an attack has are the following: 

- Piercing Damage
- Piercing Value
- Blunt Damage
- Blunt Effectiveness
- Finesse
- Brutality