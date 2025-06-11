<!--Images of models have been made by opening the model in Blockbench, selecting the "Isometric Left (2:1)" angle, and unzooming the camera until what is displayed fit the required size, which is the biggest possible image of 64 or less pixels in height for the images of models in the secitons of fish, and 32 or less pixels of height in the image of Mangrove Chopping Block.

Images of texture have been made by upscaling the texture to be of 32 by 32 pixels for items in line and 64 by 64 pixels for fish textures in the section of each fish and selecting a zone in the texture that includes all non empty pixels.-->

Fathoms contains fish, that can be catched in different conditions, and have different properties.<br>
Most fish species have an Aberration, a distorted variation that is generally rarer than the ordinary fish.<br>

When loot is caught via fishing, Fathoms first define the type of loot, that can be either ordinary fish, Aberrations, junks, or treasures.<br>
To define what loot is caught, Fathoms use Weight, the more Weight an entry has, the more chance it have to be selected if it's conditions to be available are fullfilled.<br>
To define what loot is caught, Fathoms use Quality, that is affected by [Luck](https://minecraft.wiki/w/Luck).

By default, ordinary fish have 50 Weight and -1 Quality, Aberrations have 2 Weight and 1 Quality during daytime and 4 Weight and 2 Quality during nighttime, Junk have 30 Weight and -2 Quality, and Treasures have 5 Weight and 2 Quality. This can be affected by Baits.

When an ordinary fish is selected, the caught fish depends on the conditions to catch the fish, like the biomes the fish is in, and on it's specific Weight property.<br>
Aberrations do not use Weight, and so when an Aberration is selected, all of the Aberrations generally have the same chance to be caught.

<details>
<summary>This text can be expended to show the list of Treasure fishing loot.</summary>

Without specific conditions, in all biomes:
- <img src="assets/nautilus_shell.png" align="absmiddle"> Nautilus Shell, with 10 Weight.
- <img src="assets/name_tag.png" align="absmiddle"> Name Tag, with 4 Weight.
- <img src="assets/enchanted_book.png" align="absmiddle"> Enchanted Book enchanted with a level from 1 to 20 with the enchantments that generated loot can commonly have, with 2 Weight.

In the biomes Deep Frozen Ocean, Deep Cold Ocean, Deep Ocean, Deep Lukewarm Ocean, Frozen Ocean, Ocean, Cold Ocean, Lukewarm Ocean, and Warm Ocean:
- <img src="assets/message_in_a_bottle.png" align="absmiddle"> Message in a Bottle of Ocean, with 10 Weight.

In the biome Rocky Waters:
- <img src="assets/message_in_a_bottle.png" align="absmiddle"> Message in a Bottle of Rocky Waters, with 10 Weight.

In the biomes Lukewarm Ocean, Deep Lukewarm Ocean, Warm Ocean, Beach, and Rocky Waters:
- <img src="assets/conch_shell.png" align="absmiddle"> Love Conch Shell, with 2 Weight.
- <img src="assets/conch_shell.png" align="absmiddle"> Predict Conch Shell, with 2 Weight.
- <img src="assets/conch_shell.png" align="absmiddle"> Return Conch Shell, with 2 Weight.
- <img src="assets/thorned_shell.png" align="absmiddle"> Cower Thorned Shell, with 1 Weight.
- <img src="assets/thorned_shell.png" align="absmiddle"> Freight Thorned Shell, with 1 Weight.
- <img src="assets/thorned_shell.png" align="absmiddle"> Rig Thorned Shell, with 1 Weight.

</details><br>

<details>
<summary>This text can be expended to show the list of Junk fishing loot.</summary>

Without specific conditions, in all biomes:
- <img src="assets/leather.png" align="absmiddle"> Leather, with 2 Weight.
- <img src="assets/bone.png" align="absmiddle"> Bone, with 2 Weight.
- <img src="assets/water_bottle.png" align="absmiddle"> Water Bottle, with 2 Weight.
- <img src="assets/string.png" align="absmiddle"> String, with 2 Weight.
- <img src="assets/bowl.png" align="absmiddle"> Bowl, with 2 Weight.
- <img src="assets/stick.png" align="absmiddle"> Stick, with 2 Weight.
- <img src="assets/ink_sac.png" align="absmiddle"> Ink Sac, with 2 Weight.
- <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, with 2 Weight.   

In the biomes Deep Frozen Ocean, Deep Cold Ocean, Deep Ocean, Deep Lukewarm Ocean, Frozen Ocean, Ocean, Cold Ocean, Lukewarm Ocean, Warm Ocean, Beach, Snowy Beach, Stony Shores, and Rocky Waters:

- <img src="assets/kelp.png" align="absmiddle"> Kelp, with 2 Weight.
- <img src="assets/seagrass.png" align="absmiddle"> Seagrass, with 2 Weight.

In the biomes Swamp and Mangrove Swamp:

- <img src="assets/lily_pad.png" align="absmiddle"> Lily Pad, with 2 Weight.

In the biomes Jungle, Sparse Jungle, and Bamboo Jungle:

- <img src="assets/bamboo.png" align="absmiddle"> Bamboo, with 2 Weight.

</details>


***

Fish can have a Family, that is either <img src="assets/solstice.png" align="absmiddle"> Solstice or <img src="assets/eclipse.png" align="absmiddle"> Eclipse, all fish that have a Family have a counterpart species that have the same conditions to be catched and the counterpart Family.

During the first half of the Moon cycle, as Full Moon, Waning Gibbous, Third Quarter, and Waning Crescent:<br>
<img src="assets/solstice.png" align="absmiddle"> Solstice fish are catchable at the **West** of the coordinate X: 0,<br>
<img src="assets/eclipse.png" align="absmiddle"> Eclipse fish are catchable at the **East** of the coordinate X: 0.

During the second half of the Moon cycle as New Moon, Waxing Crescent, First Quarter, and Waxing Gibbous:<br>
<img src="assets/solstice.png" align="absmiddle"> Solstice fish are catchable at the **East** of the coordinate X: 0,<br>
<img src="assets/eclipse.png" align="absmiddle"> Eclipse fish are catchable at the **West** of the coordinate X: 0.<br>

Fish that have no families are defined as Global and can be catched indenpently from the moon cycle and the coordinates.


***

Fish can have an Essence, that can be <img src="assets/felicity.png" align="absmiddle"> Felicity, <img src="assets/mass.png" align="absmiddle"> Mass, <img src="assets/cunning.png" align="absmiddle"> Cunning, <img src="assets/stamina.png" align="absmiddle"> Stamina, or <img src="assets/vibrance.png" align="absmiddle"> Vibrance. Essences have uses in [Rituals](https://github.com/leadasintheelement/Fathoms/wiki/Rituals), and can affect the drops of chopping of Fish, this is described in the next section of this page.

***

Some fish can be chopped by being placed on a <img src="assets/mangrove_chopping_block.png" align="absmiddle"> Chopping Block and cut using a Sword or an Axe, this drops loot.<br>
Some mechanics, like Ornate Cleavers and the ritual Charm of Butchery, can modify the drops of chopping fish, the drops mentionned in this page are the base drops of chopping.

<details>
<summary>Fathoms have loot that all fish drop when chopped. This text can be expended to show the content of the generic chop loot.</summary>
The generic chop loot have 5% chance to drop:

- 1 to 3 <img src="assets/iron_nugget.png" align="absmiddle"> Iron Nuggets, with 50 Weight.
- 1 to 3 <img src="assets/gold_nugget.png" align="absmiddle"> Gold Nuggets, with 50 Weight.
- 1 <img src="assets/emerald.png" align="absmiddle"> Emerald, with 50 Weight.
- 1 <img src="assets/prismarine_crystals.png" align="absmiddle"> Prismarine Cristals, with 50 Weight.
- 1 <img src="assets/diamond.png" align="absmiddle"> Diamond, with 2 Weight.

The generic chop loot separately have 5% chance to drop 1 <img src="assets/ornate_key.png" align="absmiddle"> Ornate Key.
</details><br>

Fish with the <img src="assets/mass.png" align="absmiddle"> Mass essence have 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe.<br>
Fish with the <img src="assets/felicity.png" align="absmiddle"> Felicity essence have double chances to drop items in the generic chop loot, and so have 10% chance to drop content of the first pool and 10% chance to drop a <img src="assets/ornate_key.png" align="absmiddle"> Ornate Key.

***

Vanilla fish and their Aberrations have no Families and no Essences, and cannot be chopped, they are edible.

**********

<span style="font-size:25">List of Fish:</span>


### Carp <img src="assets/carp_texture.png" align="absmiddle"> <img src="assets/carp_model.png" align="absmiddle">
The Carp is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence.

<details>
<summary>Carp are generally catchable in biomes that have few or no other fishes, and have a Weight of 40.</summary>
Carp are catchable in the following biomes:

- Birch Forest
- Cherry Grove
- Dark Forest
- Flower Forest
- Forest
- Frozen Peaks
- Frozen River
- Grove
- Ice Spikes
- Jagged Peaks
- Mangrove Swamp
- Meadow
- Old Growth Birch Forest
- Old Growth Pine Taiga
- Old Growth Spruce Taiga
- Plains
- Sunflower Plains
- Snowy Beach
- Snowy Plains
- Snowy Taiga
- Stony Peaks
- Swamp
- Taiga
- Windswept Forest
- Windswept Gravelly Hills
- Windswept Hills

</details><br>

When chopped, Carp drop 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 3 experience points.

The counterpart of the Carp is the Bass.

#### <img src="assets/aberration.png" align="absmiddle"> Man-Faced Carp <img src="assets/man_faced_carp_texture.png" align="absmiddle"> <img src="assets/man_faced_carp_model.png" align="absmiddle">
The Man-Faced Carp is the Aberration of the Carp, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Man-Faced Carp drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 15 experience points.
***

### Bass <img src="assets/bass_texture.png" align="absmiddle"> <img src="assets/bass_model.png" align="absmiddle">
The Bass is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/mass.png" align="absmiddle"> Mass essence.

<details>
<summary>Bass are generally catchable in biomes that have few or no other fishes, and have a Weight of 40.</summary>
Bass are catchable in the following biomes:

- Birch Forest
- Cherry Grove
- Dark Forest
- Flower Forest
- Forest
- Frozen Peaks
- Frozen River
- Grove
- Ice Spikes
- Jagged Peaks
- Mangrove Swamp
- Meadow
- Old Growth Birch Forest
- Old Growth Pine Taiga
- Old Growth Spruce Taiga
- Plains
- Sunflower Plains
- Snowy Beach
- Snowy Plains
- Snowy Taiga
- Stony Peaks
- Swamp
- Taiga
- Windswept Forest
- Windswept Gravelly Hills
- Windswept Hills

</details><br>

When chopped, Bass drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe, and drop 3 experience points.

The counterpart of the Bass is the Carp.

#### <img src="assets/aberration.png" align="absmiddle"> Bottomless Bass <img src="assets/bottomless_bass_texture.png" align="absmiddle"> <img src="assets/bottomless_bass_model.png" align="absmiddle">
The Bottomless Bass is the Aberration of the Bass, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Bottomless Bass drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 15 experience points.

*****

### Catfish <img src="assets/catfish_texture.png" align="absmiddle"> <img src="assets/catfish_model.png" align="absmiddle">
The Catfish is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/stamina.png" align="absmiddle"> Stamina essence.

Catfish are catchable in the biomes River, Frozen River, Swamp, and Mangrove Swamp. Catfish have a Weight of 20.

When chopped, Catfish drop 1 generic chop loot, 2 <img src="assets/large_fish_fillet.png" align="absmiddle"> Large Fish Fillets, and 3 experience points.

The counterpart of the Catfish is the Trout.

#### <img src="assets/aberration.png" align="absmiddle"> Obsidian Catfish <img src="assets/obsidian_catfish_texture.png" align="absmiddle"> <img src="assets/obsidian_catfish_model.png" align="absmiddle">
The Obsidian Catfish is the Aberration of the Catfish, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Obsidian Catfish drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, and 15 experience points.

***

### Trout <img src="assets/trout_texture.png" align="absmiddle"> <img src="assets/trout_model.png" align="absmiddle">
The Trout is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence.

Trout are catchable in the biomes River, Frozen River, Swamp, and Mangrove Swamp. Trout have a Weight of 20.

When Chopped, Trout drop 1 generic chop loot boosted by the Felicity essence, 2 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillets, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and drop 3 experience points.

The counterpart of the Trout is the Catfish.

#### <img src="assets/aberration.png" align="absmiddle"> Mouthful Trout <img src="assets/mouthful_trout_texture.png" align="absmiddle"> <img src="assets/mouthful_trout_model.png" align="absmiddle">
The Mouthful Trout is the Aberration of the Trout, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When Chopped, Mouthful Trout drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot boosted by the Felicity essence, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 15 experience points.

*****

### Bream <img src="assets/bream_texture.png" align="absmiddle"> <img src="assets/bream_model.png" align="absmiddle">
The Bream is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence.

Bream are catchable in the biomes River and Frozen River during night, and have a Weight of 30.

When chopped, Bream drop 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and drop 5 experience points.

The counterpart of the Bream is the Walleye.

#### <img src="assets/aberration.png" align="absmiddle"> Gleaming Bream <img src="assets/gleaming_bream_texture.png" align="absmiddle"> <img src="assets/gleaming_bream_model.png" align="absmiddle">
The Gleaming Bream is the Aberration of the Bream, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Gleaming Bream drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 15 experience points.

***

### Walleye <img src="assets/walleye_texture.png" align="absmiddle"> <img src="assets/walleye_model.png" align="absmiddle">
The Walleye is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/cunning.png" align="absmiddle"> Cunning essence.

Walleyes are catchable in the biomes River and Frozen River during night, and have a Weight of 30.

When chopped, Walleyes drop 1 generic chop loot, 1 <img src="assets/tough_fish_fillet.png" align="absmiddle"> Tough Fish Fillet, and 3 experience points.

The counterpart of the Walleye is the Bream.

#### <img src="assets/aberration.png" align="absmiddle"> Lobotom-Eye <img src="assets/lobotom_eye_texture.png" align="absmiddle"> <img src="assets/lobotom_eye_model.png" align="absmiddle">
The Lobotom-Eye is the Aberration of the Walleye, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Lobotom-Eyes drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 15 experience points.

Lobotom-Eyes are inspired by [lobotomy](https://en.wikipedia.org/wiki/Lobotomy).

*****

### Perch <img src="assets/perch_texture.png" align="absmiddle"> <img src="assets/perch_model.png" align="absmiddle">
The Perch is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/mass.png" align="absmiddle"> Mass essence.

<details>
<summary>Perch are generally catchable in cold biomes that are not oceans, and have a Weight of 20.</summary>
Perch are catchable in the following biomes:

- Frozen Peaks
- Frozen River
- Grove
- Ice Spikes
- Jagged Peaks
- Meadow
- Old Growth Pine Taiga
- Old Growth Spruce Taiga
- Snowy Beach
- Snowy Plains
- Snowy Taiga
- Stony Peaks
- Taiga
- Windswept Forest
- Windswept Gravelly Hills
- Windswept Hills

</details><br>

When chopped, Perch drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe, and drop 3 experience points.

The counterpart of the Perch is the Pike.

#### <img src="assets/aberration.png" align="absmiddle"> Feathered Perch <img src="assets/feathered_perch_texture.png" align="absmiddle"> <img src="assets/feathered_perch_model.png" align="absmiddle">
The Feathered Perch is the Aberration of the Perch, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Feathered Perch drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 15 experience points.

***

### Pike <img src="assets/pike_texture.png" align="absmiddle"> <img src="assets/pike_model.png" align="absmiddle">
The Pike is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/cunning.png" align="absmiddle"> Cunning essence.


<details>
<summary>Pike are generally catchable in cold biomes that are not oceans, and have a Weight of 20.</summary>
Pike are catchable in the following biomes:

- Frozen Peaks
- Frozen River
- Grove
- Ice Spikes
- Jagged Peaks
- Meadow
- Old Growth Pine Taiga
- Old Growth Spruce Taiga
- Snowy Beach
- Snowy Plains
- Snowy Taiga
- Stony Peaks
- Taiga
- Windswept Forest
- Windswept Gravelly Hills
- Windswept Hills

</details><br>

When chopped, Pike drop 1 generic chop loot, 2 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillets, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and drop 5 experience points.

The counterpart of the Pike is the Perch.

#### <img src="assets/aberration.png" align="absmiddle"> Gnashing Pike <img src="assets/gnashing_pike_texture.png" align="absmiddle"> <img src="assets/gnashing_pike_model.png" align="absmiddle">
The Gnashing Pike is the Aberration of the Pike, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Gnashing Pike drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 15 experience points.


*****

### Tuna <img src="assets/tuna_texture.png" align="absmiddle"> <img src="assets/tuna_model.png" align="absmiddle">
The Tuna is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/mass.png" align="absmiddle"> Mass essence.

<details>
<summary>Tuna are generally catchable in oceans, and have a Weight of 30.</summary>
Tuna are catchable in the following biomes:

- Deep Frozen Ocean
- Deep Cold Ocean
- Deep Ocean
- Deep Lukewarm Ocean
- Frozen Ocean
- Ocean
- Cold Ocean
- Lukewarm Ocean
- Warm Ocean
- Beach
- Snowy Beach
- Stony Shore
- Rocky Waters

</details><br>

When chopped, Tuna drop 1 generic chop loot, 2 <img src="assets/large_fish_fillet.png" align="absmiddle"> Large Fish Fillets, have 10% chance to drop 1 additional <img src="assets/large_fish_fillet.png" align="absmiddle"> Large Fish Fillet, have 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe, and drop 3 experience points.

The counterpart of the Tuna is the Red Snapper.

#### <img src="assets/aberration.png" align="absmiddle"> Sporing Tuna <img src="assets/sporing_tuna_texture.png" align="absmiddle"> <img src="assets/sporing_tuna_model.png" align="absmiddle">
The Sporing Tuna is the Aberration of the Tuna, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Sporing Tuna drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, and 15 experience points.

***

### Red Snapper <img src="assets/red_snapper_texture.png" align="absmiddle"> <img src="assets/red_snapper_model.png" align="absmiddle">
The Red Snapper is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/stamina.png" align="absmiddle"> Stamina essence.

<details>
<summary>Red Snappers are generally catchable in oceans, and have a Weight of 30.</summary>
Red Snappers are catchable in the following biomes:

- Deep Frozen Ocean
- Deep Cold Ocean
- Deep Ocean
- Deep Lukewarm Ocean
- Frozen Ocean
- Ocean
- Cold Ocean
- Lukewarm Ocean
- Warm Ocean
- Beach
- Snowy Beach
- Stony Shore
- Rocky Waters

</details><br>

When chopped, Red Snappers drop 1 generic chop loot, 2 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillets, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and drop 3 experience points.

The counterpart of the Red Snapper is the Tuna.

#### <img src="assets/aberration.png" align="absmiddle"> Eyeballer Jones <img src="assets/eyeballer_jones_texture.png" align="absmiddle"> <img src="assets/eyeballer_jones_model.png" align="absmiddle">
The Eyeballer Jones is the Aberration of the Red Snapper, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Eyeballer Joneses drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 13 experience points.

*****

### Anglerfish <img src="assets/anglerfish_texture.png" align="absmiddle"> <img src="assets/anglerfish_model.png" align="absmiddle">
The Anglerfish is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/cunning.png" align="absmiddle"> Cunning essence, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Anglerfish are catchable in the biome Rocky Waters, and have a Weight of 10. During daytime, Anglerfish are 4 times rarer than their base chances to be caught.

When chopped, Anglerfish drop 1 generic chop loot, 1 <img src="assets/tough_fish_fillet.png" align="absmiddle"> Tough Fish Fillet, 1 <img src="assets/anglure.png" align="absmiddle"> Anglure, and 3 experience points.

The counterpart of the Anglerfish is the Eel.

#### <img src="assets/aberration.png" align="absmiddle"> Tanglerfish <img src="assets/tanglerfish_texture.png" align="absmiddle"> <img src="assets/tanglerfish_model.png" align="absmiddle">
The Tanglerfish is the Aberration of the Anglerfish, its rarity is <span style="color: #55FFFF;">Rare</span>.

During daytime, Tanglerfish are 10 times rarer than other Aberrations.

When chopped, Tanglerfish drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, 2 <img src="assets/anglure.png" align="absmiddle"> Anglures, and 20 experience points.

***

### Eel <img src="assets/eel_texture.png" align="absmiddle"> <img src="assets/eel_model.png" align="absmiddle">
The Eel is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/stamina.png" align="absmiddle"> Stamina essence, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Eels are catchable in the biome Rocky Waters, and have a Weight of 10. During daytime, Eels are 4 times rarer than their base chances to be caught.

When chopped, Eels drop 1 generic chop loot, 1 <img src="assets/pungent_fish_fillet.png" align="absmiddle"> Pungent Fish Fillet, 1 <img src="assets/slime_ball.png" align="absmiddle"> Slimeball, have 50% chance to drop 1 additional <img src="assets/slime_ball.png" align="absmiddle"> Slimeball, and drop 10 experience points.

The counterpart of the Eel is the Anglerfish.


#### <img src="assets/aberration.png" align="absmiddle"> Volt Eel <img src="assets/volt_eel_texture.png" align="absmiddle"> <img src="assets/volt_eel_model.png" align="absmiddle">
The Volt Eel is the Aberration of the Eel, its rarity is <span style="color: #55FFFF;">Rare</span>.

During daytime, Volt Eel are 10 times rarer than other Aberrations.

When chopped, Volt Eels summon a lightning on their chopping block, and drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, and 20 experience points. The drops of the generic chopping loot and the experience are commonly destroyed by the lightning.

*****

### Koi <img src="assets/koi_texture.png" align="absmiddle"> <img src="assets/koi_model.png" align="absmiddle">
The Koi is a global fish that have the <img src="assets/felicity.png" align="absmiddle"> Felicity essence, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Koi are catchable in the biome Cherry Grove, and have a Weight of 5.

When chopped, Koi drop 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 10 experience points.

#### <img src="assets/aberration.png" align="absmiddle"> Decomposing Koi <img src="assets/decomposing_koi_texture.png" align="absmiddle"> <img src="assets/decomposing_koi_model.png" align="absmiddle">
The Decomposing Koi is the Aberration of the Koi, its rarity is <span style="color: #55FFFF;">Rare</span>.

When chopped, Decomposing Koi drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 15 experience points.

*****
### Angelfish <img src="assets/angelfish_texture.png" align="absmiddle"><img src="assets/angelfish_model.png" align="absmiddle">
The Angelfish is a global fish that have the <img src="assets/cunning.png" align="absmiddle"> Cunning essence, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Angelfish are catchable in the biomes Lukewarm Ocean, Deep Lukewarm Ocean, and Warm Ocean, and have a Weight of 5.

When chopped, Angelfish drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 10 experience points.

#### <img src="assets/aberration.png" align="absmiddle"> Ichthys <img src="assets/ichthys_texture.png" align="absmiddle"> <img src="assets/ichthys_model.png" align="absmiddle">
The Ichthys is the Aberration of the Angelfish, its rarity is <span style="color: #55FFFF;">Rare</span>.

When chopped, Ichthyses drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 15 experience points.

Ichthyses are inspired by the [ichthys](https://en.wikipedia.org/wiki/Ichthys).

*****
 
### Pupfish <img src="assets/pupfish_texture.png" align="absmiddle"> <img src="assets/pupfish_model.png" align="absmiddle">
The Pupfish is a global fish that have the <img src="assets/vibrance.png" align="absmiddle"> Vibrance essence, its rarity is <span style="color: #55FFFF;">Rare</span>.

Pupfish are catchable in the biome Mushroom Fields, and have a Weight of 30.

When chopped, Pupfish drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 5 experience points.

Pupfish have no Aberration.

Pupfish are inspired by the [Devils Hole pupfish, *Cyprinodon diabolis*](https://en.wikipedia.org/wiki/Devils_Hole_pupfish).

*****

### Cod <img src="assets/cod_texture.png" align="absmiddle">
The Cod is a global [vanilla](https://minecraft.wiki/w/Raw_Cod) fish.

<details>
<summary>Cod are generally catchable in oceans, and have a Weight of 30.</summary>
Cod are catchable in the following biomes:

- Deep Frozen Ocean
- Deep Cold Ocean
- Deep Ocean
- Deep Lukewarm Ocean
- Frozen Ocean
- Ocean
- Cold Ocean
- Lukewarm Ocean
- Warm Ocean
- Beach
- Snowy Beach
- Stony Shore
- Rocky Waters

</details><br>

Cod have no essences and are non-choppable.

Cod can be used to craft <img src="assets/chum.png" align="absmiddle"> Chum.

#### <img src="assets/aberration.png" align="absmiddle"> Wispy Cod <img src="assets/wispy_cod_texture.png" align="absmiddle">
The Wispy Cod is the Aberration of the Cod, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Wispy Cod have no essences and are non choppable, they can be eaten to generate a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, and give the effect Slowness for 5 seconds.

*****

### Salmon <img src="assets/salmon_texture.png" align="absmiddle">
The Salmon is a global [vanilla](https://minecraft.wiki/w/Raw_Salmon) fish.

<details>
<summary>Salmon are generally catchable in rivers, cold oceans, and swamps, and have a Weight of 30.</summary>
Salmon are catchable in the following biomes:

- River
- Frozen River
- Cold Ocean
- Deep Cold Ocean
- Frozen Ocean
- Deep Frozen Ocean
- Swamp
- Mangrove Swamp

</details><br>

Salmon have no essences and are non-choppable.

Salmon can be used to craft <img src="assets/chum.png" align="absmiddle"> Chum.

#### <img src="assets/aberration.png" align="absmiddle"> Torn Salmon <img src="assets/torn_salmon_texture.png" align="absmiddle">
The Torn Salmon is the Aberration of the Salmon, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Torn Salmon have no essences and are non choppable, they can be eaten to generate a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, and give the effect Instant Damage.

*****

### Tropical Fish <img src="assets/tropical_fish_texture.png" align="absmiddle">
The Tropical Fish is a global [vanilla](https://minecraft.wiki/w/Tropical_Fish_(item)) fish.

Tropical Fish are catchable in the biomes Lukewarm Ocean, Deep Lukewarm Ocean, Warm Ocean, Mangrove Swamp, and Lush Caves. Tropical Fish have a Weight of 2.

Tropical Fish have no essences and are non choppable.

Tropical Fish can be used to craft <img src="assets/chum.png" align="absmiddle"> Chum.

#### <img src="assets/aberration.png" align="absmiddle"> Jesterfish <img src="assets/jesterfish_texture.png" align="absmiddle">
The Jesterfish is the Aberration of the Tropical Fish, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Jesterfish have no essences and are non choppable, they can be eaten to generate a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart.

Jesterfish can be used to brew potions and have the same effect as Fermented Spider Eyes.

*****

### Pufferfish <img src="assets/pufferfish_texture.png" align="absmiddle">
The Pufferfish is a global [vanilla](https://minecraft.wiki/w/Pufferfish_(item)) fish.

Pufferfish are catchable in the biomes Lukewarm Ocean, Deep Lukewarm Ocean, and Warm Ocean. Tropical Fish have a Weight of 10.

Pufferfish have no essences and are non choppable.

#### <img src="assets/aberration.png" align="absmiddle"> Shimmerspine Pufferfish <img src="assets/shimmerspine_pufferfish_texture.png" align="absmiddle">
The Shimmerspine Pufferfish is the Aberration of the Pufferfish, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Shimmerspine Pufferfish have no essences and are non choppable, they can be eaten to generate a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, and give the effect Wither II for 30 seconds, Blindless for 30 seconds, and Bad Luck II for 60 seconds.

*****

### Shrimp <img src="assets/shrimp_texture.png" align="absmiddle">
The Shrimp is a global fish.

<details>
<summary>Shrimp are generally catchable in oceans, and have a Weight of 10. Shrimp are catched by groups from 2 to 4 Shrimp.</summary>
Shrimp are catchable in the following biomes:

- Deep Frozen Ocean
- Deep Cold Ocean
- Deep Ocean
- Deep Lukewarm Ocean
- Frozen Ocean
- Ocean
- Cold Ocean
- Lukewarm Ocean
- Warm Ocean
- Beach
- Snowy Beach
- Stony Shore
- Rocky Waters

</details><br>

Shrimp have no essences and are non choppable.

Shrimp are baits that have 75% Bait Consumption Chance, give +3 Fish Reel Chance, and swap the Eclipse/Solstice counterparts of caught fish.

Shrimp are edible, they restore 4 Nutrition and 10 Saturation and can be eaten in 0.8 seconds, so half the time that food commonly takes to be consummed.

#### <img src="assets/aberration.png" align="absmiddle"> Ghost Shrimp <img src="assets/ghost_shrimp_texture.png" align="absmiddle">
The Ghost Shrimp is the Aberration of the Pufferfish, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Ghost Shrimp are catched by groups from 2 to 3 Ghost Shrimp.

Shrimp have no essences and are non choppable.

Ghost Shrimp are baits that have 50% Bait Consumption Chance, give +0.5 Aberration Reel Chance, and swap the Eclipse/Solstice counterparts of caught fish.

Ghost Shrimp are edible, they give the effect Wither V for 5 seconds and can be eaten in 0.8 seconds, so half the time that food commonly takes to be consummed. Eating Ghost Shrimp do not provide Tell-Tale Hearts.

*****
### Swordfish <img src="assets/swordfish_texture.png" align="absmiddle">
The Swordfish is a global fish that originates from the datapack *[The Creeper's Code](https://thecreeperscode.com)* and have compatibility features in Fathoms.

<details>
<summary>Swordfish are generally catchable in cold oceans when <i>The Creeper's Code</i> is installed.</summary>
Swordfish are catchable in the following biomes:

- Cold Ocean
- Deep Cold Ocean
- Frozen Ocean
- Deep Frozen Ocean

</details><br>

Swordfish have no essences and are non choppable.

Swordfish have properties of sword and have similar combat attributes to Stone Swords, they are unbreakable.

Swordfish are edible, they damage entities that eat them, the damages are increased by the Sharpness enchantment.

#### <img src="assets/aberration.png" align="absmiddle"> Bronzejaw Swordfish <img src="assets/bronzejaw_swordfish_texture.png" align="absmiddle">
The Bronzejaw Swordfish is the Aberration of the Swordfish, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Bronzejaw Swordfish have no essences and are non choppable, they can be eaten to generate a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, and damage the entity that eats them similarly to ordinary Swordfish.

Bronzejaw Swordfish have properties of sword and have similar combat attributes to Iron Swords, they are unbreakable.

Bronzejaw Swordfish items are resistant to damages of fire, explosion, lightning, and catctus.

*******

<img src="assets/fish_list_image.png" align="absmiddle">

**********

*Updated for Fathoms 1.0 - "Dredge the Depths".*