# Armor
Armor consists of 4 different pieces which can be created using various components, from different materials. This page goes through the attributes armor has, and the options one has aside from materials when creating armor.

## Attributes
### Armor Pieces
Armor consists of four different pieces, which cover varying portions of the body. Every piece has a percentage it protects, with a full matching set giving the full value. The amount each armor piece can cover (this is separate from coverage, and the naming doesn't really matter since its not a variable attribute or anything) is as follows:

- Helmet: 20%
- Chestplate: 40%
- Leggings: 30%
- Boots: 10%

What this means is that, for example, since a Heavy set of armor provides 80% coverage, a Heavy Chestplate will give coverage equal to 40% of that, or 32% coverage, and a full set of Heavy armor will provide 80% coverage.

### Coverage
Coverage is the attribute which determines how much damage, in a vacuum, the armor piece will protect against. It depends on the type of armor, with Full armor offering the most coverage, while being the heaviest, while Light armor offers the least, while, well, being the lightest. Armor comes in four main categories, where each one gives a certain amount of coverage (when a complete set of pieces of the same type is worn). Below is the coverage gained.

- Full: 85%
- Heavy: 80%
- Medium: 75%
- Light: 70%

This means that a complete set of Full armor will provide an 85% reduction to incoming physical damage, disregarding armor piercing effects. Note that the basic damage reducing effect is not dependent on the material the armor is made out of.

### Toughness
The toughness of armor is essentially there to make sure the coverage actually functions- great to cover your entire body in armor, but it doesn't matter if the armor is made out of paper (not possible in this mod (maybe it should be)) and attacks just go right through it. Toughness is compared to the piercing value of any attacks made against it, and if it lower than the piercing value, the effectiveness of the armor is decreased.
The formula used is rather simple- for every point of piercing value above the toughness value, the damage reduction provided by the armor decreases by 10%. So if the piercing value is 10 higher than the toughness of the armor, the armor is effectively nullified (disregarding enchantments). In addition to this, every two point of more piercing value than the toughness of the armor adds one more durability damage taken to a piece.
The toughness granted by a given piece is determined by what piece it is, as listed in the Armor Pieces section, the material it is mainly made out of, and the type of piece, as listed below.

- Thin Plate: 0.8x toughness
- Moderate Plate: 1x toughness
- Thick Plate: 1.25x toughness

There is also the idea of chainmail, but I'm not sure of an interesting way to implement that. Different toughness against blunt and piercing damage wouldn't be very good, in my opinion.

### Padding
Padding is a simpler value that's simply a flat damage reduction. For example, a padding value of 20 on a certain material, if used for an armor piece, will give the armor piece a padding of 20, meaning it reduces all incoming damage by 2, or 1 heart.

### Weight
The weight of each armor piece is determined by the components its made out of, determined by the material they're made out of and the types of components they.
Different types of armor have different weight modifiers, as they require more material to make.

Coverage: 
- Full: 1.5x
- Heavy: 1.2x
- Medium: 1x
- Light: 0.75x

Toughness:
- Thin: 0.7x
- Moderate: 1x
- Thick: 1.35x