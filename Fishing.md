<!--Images of models have been made by opening the model in Blockbench, selecting the "Isometric Left (2:1)" angle, and unzooming the camera until what is displayed fits the required size, which is the biggest possible image of 64 or less pixels in height for the images of models in the secitons of fish, and 32 or less pixels of height in the image of Mangrove Chopping Block.

Images of texture have been made by upscaling the texture to be of 32 by 32 pixels for items in line and 64 by 64 pixels for fish textures in the section of each fish and selecting a zone in the texture that includes all non empty pixels.-->

Fathoms contains a variety of fish with different properties that can be caught under many different conditions..<br>
Most fish have an _**Aberration**_, a distorted, rarer variant of the fish with additional properties.<br>

When loot is caught via fishing, the datapack first defines the type of loot: fish, junk, or treasure.<br>
To select which type is chosen, Fathoms uses "weight". The more "weight" an entry has, the more chance it has to be selected (if its conditions to be available are fullfilled).<br>
To define what loot item is caught, Fathoms uses quality, which is affected by [Luck](https://minecraft.wiki/w/Luck).

By default:
* Fish have 50 weight and -1 quality.
* Junk has 15 weight and -2 quality and is uncatchable in Ancient Reservoirs.
* Aberrations have 2 weight and 1 quality at daytime, and 4 weight and 2 quality during nighttime
* Treasure has 2 weight and 2 quality. 
These values can be affected by Baits.

When an ordinary fish is selected, the caught fish depends on the biome, moon phase, and the weight and quality properties.<br>
Aberrations do not have weight, so when an Aberration is selected, all of the Aberrations in a given area generally have the same chance to be caught.

<details>
<summary>Treasure Loot</summary>

All Biomes:
- <img src="assets/nautilus_shell.png" align="absmiddle"> Nautilus Shell, with 12 Weight.
- <img src="assets/name_tag.png" align="absmiddle"> Name Tag, with 6 Weight.
- <img src="assets/enchanted_book.png" align="absmiddle"> Enchanted Book enchanted with a level from 10 to 20 with the enchantments that generated loot can commonly have, with 2 Weight.

All Ocean Biomes:
- <img src="assets/message_in_a_bottle.png" align="absmiddle"> Message in a Bottle of Ocean, with 7 Weight.

Rocky Waters:
- <img src="assets/message_in_a_bottle.png" align="absmiddle"> Message in a Bottle of Rocky Waters, with 7 Weight.

Lukewarm Ocean, Deep Lukewarm Ocean, Warm Ocean, Beach, and Rocky Waters:
- <img src="assets/conch_shell.png" align="absmiddle"> Love Conch Shell, with 2 Weight.
- <img src="assets/conch_shell.png" align="absmiddle"> Predict Conch Shell, with 2 Weight.  
- <img src="assets/conch_shell.png" align="absmiddle"> Return Conch Shell, with 2 Weight.
- <img src="assets/thorned_shell.png" align="absmiddle"> Cower Thorned Shell, with 1 Weight.
- <img src="assets/thorned_shell.png" align="absmiddle"> Freight Thorned Shell, with 1 Weight.
- <img src="assets/thorned_shell.png" align="absmiddle"> Rig Thorned Shell, with 1 Weight.

</details><br>

<details>
<summary>Junk Loot</summary>

All Biomes:
- <img src="assets/leather.png" align="absmiddle"> Leather, with 3 Weight.
- <img src="assets/bone.png" align="absmiddle"> Bone, with 2 Weight.
- <img src="assets/string.png" align="absmiddle"> String, with 3 Weight.
- <img src="assets/ink_sac.png" align="absmiddle"> Ink Sac, with 2 Weight.
- <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, with 2 Weight.

Swamp Biomes:

- <img src="assets/lily_pad.png" align="absmiddle"> Lily Pad, with 3 Weight.

Jungle Biomes:

- <img src="assets/bamboo.png" align="absmiddle"> Bamboo, with 2 Weight.

</details>


***

Fish can have a **Family** that is either <img src="assets/solstice.png" align="absmiddle"> Solstice or <img src="assets/eclipse.png" align="absmiddle"> Eclipse. All fish that have a Family have a counterpart species that is caught under same conditions and has the other Family. Which Family of fish you catch is determined by the current moon phase.

| <img src="assets/solstice.png" align="absmiddle"> Solstice Family | <img src="assets/eclipse.png" align="absmiddle"> Eclipse Family |
| -------- | -------- |
| <img src="assets/full_moon.png" align="absmiddle"> Full Moon | <img src="assets/new_moon.png" align="absmiddle"> New Moon |
| <img src="assets/waxing_gibbous.png" align="absmiddle"> Waxing Gibbous | <img src="assets/waning_crescent.png" align="absmiddle"> Waning Crescent |
| <img src="assets/first_quarter.png" align="absmiddle"> First Quarter | <img src="assets/third_quarter.png" align="absmiddle"> Third Quarter |
| <img src="assets/waxing_crescent.png" align="absmiddle"> Waxing Crescent | <img src="assets/waning_gibbous.png" align="absmiddle"> Waning Gibbous |

***

Fish can also have an **Essence**. There are currently 6 Essences: <img src="assets/felicity.png" align="absmiddle"> Felicity, associated with prosperity and luck; <img src="assets/mass.png" align="absmiddle"> Mass, associated with size and nutritional value; <img src="assets/cunning.png" align="absmiddle"> Cunning, associated with unique survival tactics; <img src="assets/stamina.png" align="absmiddle"> Stamina, associated with strength; <img src="assets/vibrance.png" align="absmiddle"> Vibrance, associated with colorfulness; and <img src="assets/abyssal.png" align="absmiddle"> Abyssal, associated with extreme and unlikely locations. Essences are used when performing [Rituals](https://github.com/leadasintheelement/Fathoms/wiki/Rituals) and can affect the loot from chopping fish.


***

Most fish can be chopped by placing them on a <img src="assets/mangrove_chopping_block.png" align="absmiddle"> Chopping Block and using a Sword or an Axe. This leaves behind loot.<br>
While chopping loot can be modified through the use of Ornate Cleavers and the 'Charm of Butchery' Ritual, the drops listed on this page are the base values.

<details>
<summary>Generic Chopping Loot</summary>
There is a 5% chance for a generic loot item to drop. Which specific item will drop is determined by its weight.

- 1 to 3 <img src="assets/iron_nugget.png" align="absmiddle"> Iron Nuggets, with 50 Weight.
- 1 to 3 <img src="assets/gold_nugget.png" align="absmiddle"> Gold Nuggets, with 50 Weight.
- 1 <img src="assets/emerald.png" align="absmiddle"> Emerald, with 50 Weight.
- 1 <img src="assets/prismarine_crystals.png" align="absmiddle"> Prismarine Cristals, with 50 Weight.
- 1 <img src="assets/diamond.png" align="absmiddle"> Diamond, with 2 Weight.

There is a seperate, 2% chance to drop a 1 <img src="assets/sunken_key.png" align="absmiddle"> Sunken Key from any fish.
</details><br>

Fish with the <img src="assets/mass.png" align="absmiddle"> Mass essence have a 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe.<br>
Fish with the <img src="assets/felicity.png" align="absmiddle"> Felicity essence have double the chance to drop generic loot, so they have a 10% chance to drop items from the generic loot list and a 4% chance to drop a <img src="assets/sunken_key.png" align="absmiddle"> Sunken Key.

***

Vanilla fish and their Aberrations have no Families, no Essences, cannot be chopped, and can be eaten.

A small summary of where fish are generally found is provided in each entry. If you would like more specific information on the exact biomes they can be found in and their loot table weight, there is a dropdown menu alongsside the summary.

**********

<span style="font-size:25">List of Fish:</span>



### Cod <img src="assets/cod_texture.png" align="absmiddle">
The Cod is a global [vanilla](https://minecraft.wiki/w/Raw_Cod) fish.

<details>
<summary>Cod are found in oceans.</summary>
Catchable Biomes:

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

Weight: 30

</details><br>

Cod have no essences and are non-choppable.

Cod can be used to craft <img src="assets/chum.png" align="absmiddle"> Chum.

#### <img src="assets/aberration.png" align="absmiddle"> Wispy Cod <img src="assets/wispy_cod_texture.png" align="absmiddle">
The Wispy Cod is the Aberration of the Cod, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Wispy Cod have no essences and are non-choppable, but they can be eaten to create a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart and give Slowness I for 5 seconds.

*****

### Salmon <img src="assets/salmon_texture.png" align="absmiddle">
The Salmon is a global [vanilla](https://minecraft.wiki/w/Raw_Salmon) fish.

<details>
<summary>Salmon are found in rivers, cold oceans, and swamps.</summary>
Catchable Biomes:

- River
- Frozen River
- Cold Ocean
- Deep Cold Ocean
- Frozen Ocean
- Deep Frozen Ocean
- Swamp
- Mangrove Swamp

Weight: 30

</details><br>

Salmon have no essences and are non-choppable.

Salmon can be used to craft <img src="assets/chum.png" align="absmiddle"> Chum.

#### <img src="assets/aberration.png" align="absmiddle"> Torn Salmon <img src="assets/torn_salmon_texture.png" align="absmiddle">
The Torn Salmon is the Aberration of the Salmon, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Torn Salmon have no essences and are non-choppable, but they can be eaten to create a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart and give Instant Damage I.

*****

### Tropical Fish <img src="assets/tropical_fish_texture.png" align="absmiddle">
The Tropical Fish is a global [vanilla](https://minecraft.wiki/w/Tropical_Fish_(item)) fish.

Tropical Fish are catchable in Lukewarm Oceans, Deep Lukewarm Oceans, Warm Oceans, Mangrove Swamps, and Lush Caves with a weight of 2.

Tropical Fish have no essences and are non-choppable.

Tropical Fish can be used to craft <img src="assets/chum.png" align="absmiddle"> Chum.

#### <img src="assets/aberration.png" align="absmiddle"> Jesterfish <img src="assets/jesterfish_texture.png" align="absmiddle">
The Jesterfish is the Aberration of the Tropical Fish, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Jesterfish have no essences and are non-choppable, but they can be eaten to generate a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart. They can also be used in brewing to have the same effect as a Fermented Spider Eye.

*****

### Pufferfish <img src="assets/pufferfish_texture.png" align="absmiddle">
The Pufferfish is a global [vanilla](https://minecraft.wiki/w/Pufferfish_(item)) fish.

Pufferfish are catchable in Lukewarm Oceans, Deep Lukewarm Oceans, and Warm Oceans. Tropical Fish with a weight of 10.

Pufferfish have no essences and are non-choppable.

#### <img src="assets/aberration.png" align="absmiddle"> Shimmerspine Pufferfish <img src="assets/shimmerspine_pufferfish_texture.png" align="absmiddle">
The Shimmerspine Pufferfish is the Aberration of the Pufferfish, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Shimmerspine Pufferfish have no essences and are non choppable, but they can be eaten to generate a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart and give Wither II for 30 seconds, Blindness for 30 seconds, and Bad Luck II for 60 seconds.

*****

### Carp <img src="assets/carp_texture.png" align="absmiddle"> <img src="assets/carp_model.png" align="absmiddle">
The Carp is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence.

<details>
<summary>Carp are found in a variety of biomes and biomes with no other specified fish.</summary>
Catchable Biomes:

- Dark Forest
- Grove
- Mangrove Swamp
- Old Growth Pine Taiga
- Old Growth Spruce Taiga
- Swamp
- Taiga
- Windswept Forest
- Windswept Gravelly Hills
- Windswept Hills
- Cherry Grove
- Oasis

Weight: 30

Carp are also catchable in all biomes that have no other fish specifically assigned, such as the Plains biome.

</details><br>

When chopped, Carp will drop generic chopping loot (10% chance), 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 3 experience points.

The counterpart of the Carp is the Bass.

#### <img src="assets/aberration.png" align="absmiddle"> Man-Faced Carp <img src="assets/man_faced_carp_texture.png" align="absmiddle"> <img src="assets/man_faced_carp_model.png" align="absmiddle">
The Man-Faced Carp is the Aberration of the Carp, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Man-Faced Carp drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chopping loot (10%), 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 15 experience points.

Carp and Man-Faced Carp were added in Version 1.0 - "Dredge the Depths".
***

### Bass <img src="assets/bass_texture.png" align="absmiddle"> <img src="assets/bass_model.png" align="absmiddle">
The Bass is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/mass.png" align="absmiddle"> Mass essence.

<details>
<summary>Bass are found in a variety of biomes and biomes with no other specified fish.</summary>
Bass are catchable in the following biomes:

- Dark Forest
- Grove
- Mangrove Swamp
- Old Growth Pine Taiga
- Old Growth Spruce Taiga
- Swamp
- Taiga
- Windswept Forest
- Windswept Gravelly Hills
- Windswept Hills
- Cherry Grove
- Oasis

Weight: 30

Bass are also catchable in all biomes that have no other fish specifically assigned.

</details><br>

When chopped, Bass drop 1 generic chopping loot (5%), 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have a 25% chance to drop 1 <img src="assets/fish_fillet.png" align="absmiddle"> additional Fish Fillet, have a 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe, and drop 3 experience points.

The counterpart of the Bass is the Carp.

#### <img src="assets/aberration.png" align="absmiddle"> Bottomless Bass <img src="assets/bottomless_bass_texture.png" align="absmiddle"> <img src="assets/bottomless_bass_model.png" align="absmiddle">
The Bottomless Bass is the Aberration of the Bass, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Bottomless Bass drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chopping loot (5%), 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 15 experience points.

Bass and Bottomless Bass were added in Version 1.0 - "Dredge the Depths".
*****

### Catfish <img src="assets/catfish_texture.png" align="absmiddle"> <img src="assets/catfish_model.png" align="absmiddle">
The Catfish is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/stamina.png" align="absmiddle"> Stamina essence.

Catfish are catchable in the biomes River, Frozen River, Swamp, and Mangrove Swamp. Catfish have a Weight of 20.

When chopped, Catfish drop 1 generic chop loot, 2 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillets, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and drop 3 experience points.

The counterpart of the Catfish is the Trout.

Catfish have been added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Obsidian Catfish <img src="assets/obsidian_catfish_texture.png" align="absmiddle"> <img src="assets/obsidian_catfish_model.png" align="absmiddle">
The Obsidian Catfish is the Aberration of the Catfish, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Obsidian Catfish drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, and 15 experience points.

***

### Trout <img src="assets/trout_texture.png" align="absmiddle"> <img src="assets/trout_model.png" align="absmiddle">
The Trout is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence.

Trout are catchable in the biomes River, Frozen River, Swamp, and Mangrove Swamp. Trout have a Weight of 20.

When Chopped, Trout drop 1 generic chop loot boosted by the Felicity essence, 2 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillets, have 25% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and drop 3 experience points.

The counterpart of the Trout is the Catfish.

Trout have been added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Mouthful Trout <img src="assets/mouthful_trout_texture.png" align="absmiddle"> <img src="assets/mouthful_trout_model.png" align="absmiddle">
The Mouthful Trout is the Aberration of the Trout, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When Chopped, Mouthful Trout drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot boosted by the Felicity essence, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 15 experience points.

*****

### Bream <img src="assets/bream_texture.png" align="absmiddle"> <img src="assets/bream_model.png" align="absmiddle">
The Bream is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence.

Bream are catchable in the biomes River and Frozen River during night, and have a Weight of 30.

When chopped, Bream drop 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 5 experience points.

The counterpart of the Bream is the Walleye.

Bream have been added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Gleaming Bream <img src="assets/gleaming_bream_texture.png" align="absmiddle"> <img src="assets/gleaming_bream_model.png" align="absmiddle">
The Gleaming Bream is the Aberration of the Bream, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Gleaming Bream drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 15 experience points.

***

### Walleye <img src="assets/walleye_texture.png" align="absmiddle"> <img src="assets/walleye_model.png" align="absmiddle">
The Walleye is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/cunning.png" align="absmiddle"> Cunning essence.

Walleyes are catchable in the biomes River and Frozen River during night, and have a Weight of 30.

When chopped, Walleyes drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 3 experience points.

The counterpart of the Walleye is the Bream.

Walleyes have been added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Lobotom-Eye <img src="assets/lobotom_eye_texture.png" align="absmiddle"> <img src="assets/lobotom_eye_model.png" align="absmiddle">
The Lobotom-Eye is the Aberration of the Walleye, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Lobotom-Eyes drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 15 experience points.

Lobotom-Eyes are inspired by [lobotomy](https://en.wikipedia.org/wiki/Lobotomy).

*****

### Minnow <img src="assets/minnow_texture.png" align="absmiddle">
The Minnow is a global fish.

Minnows are catchable in the biomes River and Frozen River during night, and have a Weight of 10. Minnows are catched by groups from 2 to 4 Minnow.

Minnows have no essences and are non choppable.

Minnows are baits that have 50% Bait Consumption Chance, give +1 Fish Reel Chance, and allow to reel fish that are commonly catchable exclusively during night during day.

Minnow are edible, they restore 2 Nutrition and 4 Saturation and can be eaten in 0.8 seconds, so half the time that food commonly takes to be consummed.

Minnows have been added to Fathoms in version 1.1 - "World Tour".

#### <img src="assets/aberration.png" align="absmiddle"> Spider Minnow <img src="assets/spider_minnow_texture.png" align="absmiddle">
The Spider Minnow is the Aberration of the Minnow, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Spider Minnows are catched by groups from 2 to 3 Spider Minnows.

Spider Minnows have no essences and are non choppable.

Spider Minnows are baits that have 35% Bait Consumption Chance, give +0.5 Aberration Reel Chance, and allow to reel fish that are commonly catchable exclusively during night during day.

Spider Minnows are edible, they give the effect Poison V for 5 seconds and can be eaten in 0.8 seconds, so half the time that food commonly takes to be consummed. Eating Spider Minnows do not provide Tell-Tale Hearts.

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

When chopped, Tuna drop 1 generic chop loot, 2 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillets, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe, and drop 3 experience points.

The counterpart of the Tuna is the Red Snapper.

Tuna have been added to Fathoms in version 1.0 - "Dredge the Depths".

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

When chopped, Red Snappers drop 1 generic chop loot, 2 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillets, have 25% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and drop 3 experience points.

The counterpart of the Red Snapper is the Tuna.

Red Snappers have been added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Eyeballer Jones <img src="assets/eyeballer_jones_texture.png" align="absmiddle"> <img src="assets/eyeballer_jones_model.png" align="absmiddle">
The Eyeballer Jones is the Aberration of the Red Snapper, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Eyeballer Joneses drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 13 experience points.

*****

### Halibut <img src="assets/halibut_texture.png" align="absmiddle"> <img src="assets/halibut_model.png" align="absmiddle">
The Halibut is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/stamina.png" align="absmiddle"> Stamina essence.

<details>
<summary>Halibut are generally catchable in cold oceans, and have a Weight of 20.</summary>
Halibut are catchable in the following biomes:

- Cold Ocean
- Deep Cold Ocean
- Frozen Ocean
- Deep Frozen Ocean

</details><br>

When chopped, Halibut drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and drop 7 experience points.

The counterpart of the Halibut is the Tilapia.

Halibut have been added to Fathoms in version 1.1 - "World Tour".

#### <img src="assets/aberration.png" align="absmiddle"> Crystal Halibut <img src="assets/crystal_halibut_texture.png" align="absmiddle"> <img src="assets/crystal_halibut_model.png" align="absmiddle">
The Crystal Halibut is the Aberration of the Halibut, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Crystal Halibut drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, and 15 experience points.

***

### Tilapia <img src="assets/tilapia_texture.png" align="absmiddle"> <img src="assets/tilapia_model.png" align="absmiddle">
The Tilapia is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/mass.png" align="absmiddle"> Mass essence.

<details>
<summary>Tilapia are generally catchable in cold oceans, and have a Weight of 20.</summary>
Tilapia are catchable in the following biomes:

- Cold Ocean
- Deep Cold Ocean
- Frozen Ocean
- Deep Frozen Ocean

</details><br>

When chopped, Tilapia drop 1 generic chop loot, 2 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillets, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe, and drop 7 experience points.

The counterpart of the Tilapia is the Halibut.

Tilapia have been added to Fathoms in version 1.1 - "World Tour".

#### <img src="assets/aberration.png" align="absmiddle"> Radiant Tilapia <img src="assets/radiant_tilapia_texture.png" align="absmiddle"> <img src="assets/radiant_tilapia_model.png" align="absmiddle">
The Radiant Tilapia is the Aberration of the Tilapia, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Radiant Tilapia drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, and 15 experience points.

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

Shrimp have been added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Ghost Shrimp <img src="assets/ghost_shrimp_texture.png" align="absmiddle">
The Ghost Shrimp is the Aberration of the Shrimp, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Ghost Shrimp are catched by groups from 2 to 3 Ghost Shrimp.

Ghost Shrimp have no essences and are non choppable.

Ghost Shrimp are baits that have 50% Bait Consumption Chance, give +0.5 Aberration Reel Chance, and swap the Eclipse/Solstice counterparts of caught fish.

Ghost Shrimp are edible, they give the effect Wither V for 5 seconds and can be eaten in 0.8 seconds, so half the time that food commonly takes to be consummed. Eating Ghost Shrimp do not provide Tell-Tale Hearts.

*****

### Anglerfish <img src="assets/anglerfish_texture.png" align="absmiddle"> <img src="assets/anglerfish_model.png" align="absmiddle">
The Anglerfish is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/cunning.png" align="absmiddle"> Cunning essence, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Anglerfish are catchable in the biome Rocky Waters, and have a Weight of 10. During daytime, Anglerfish are 4 times rarer than their base chances to be caught.

When chopped, Anglerfish drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, 1 <img src="assets/anglure.png" align="absmiddle"> Anglure, and 10 experience points.

The counterpart of the Anglerfish is the Eel.

Anglerfish have been added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Tanglerfish <img src="assets/tanglerfish_texture.png" align="absmiddle"> <img src="assets/tanglerfish_model.png" align="absmiddle">
The Tanglerfish is the Aberration of the Anglerfish, its rarity is <span style="color: #55FFFF;">Rare</span>.

During daytime, Tanglerfish are 10 times rarer than other Aberrations.

When chopped, Tanglerfish drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, 2 <img src="assets/anglure.png" align="absmiddle"> Anglures, and 20 experience points.

***

### Eel <img src="assets/eel_texture.png" align="absmiddle"> <img src="assets/eel_model.png" align="absmiddle">
The Eel is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/stamina.png" align="absmiddle"> Stamina essence, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Eels are catchable in the biome Rocky Waters, and have a Weight of 10. During daytime, Eels are 4 times rarer than their base chances to be caught.

When chopped, Eels drop 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, 1 <img src="assets/slime_ball.png" align="absmiddle"> Slimeball, have 50% chance to drop 1 additional <img src="assets/slime_ball.png" align="absmiddle"> Slimeball, and drop 10 experience points.

The counterpart of the Eel is the Anglerfish.

Eels have been added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Volt Eel <img src="assets/volt_eel_texture.png" align="absmiddle"> <img src="assets/volt_eel_model.png" align="absmiddle">
The Volt Eel is the Aberration of the Eel, its rarity is <span style="color: #55FFFF;">Rare</span>.

During daytime, Volt Eel are 10 times rarer than other Aberrations.

When chopped, Volt Eels summon a lightning on their chopping block, and drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, and 20 experience points. The drops of the generic chopping loot and the experience are commonly destroyed by the lightning.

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

When chopped, Perch drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 25% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe, and drop 3 experience points.

The counterpart of the Perch is the Pike.

Perch have been added to Fathoms in version 1.0 - "Dredge the Depths".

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

Pike have been added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Gnashing Pike <img src="assets/gnashing_pike_texture.png" align="absmiddle"> <img src="assets/gnashing_pike_model.png" align="absmiddle">
The Gnashing Pike is the Aberration of the Pike, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Gnashing Pike drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 15 experience points.

*****

### Char <img src="assets/char_texture.png" align="absmiddle"> <img src="assets/char_model.png" align="absmiddle">
The Char is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/stamina.png" align="absmiddle"> Stamina essence.

<details>
<summary>Char are generally catchable in warm biomes that are not oceans, and have a Weight of 20.</summary>
Char are catchable in the following biomes:

- Badlands
- Eroded Badlands
- Wooded Badlands
- Savanna
- Savanna Plateau
- Windswept Savanna
- Desert
- Bamboo Jungle
- Jungle
- Sparse Jungle
- Oasis
- Ancient Reservoir

</details><br>

When chopped, Char drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and drop 5 experience points.

The counterpart of the Char is the Flounder.

Char have been added to Fathoms in version 1.1 - "World Tour".

#### <img src="assets/aberration.png" align="absmiddle"> Charred Char <img src="assets/charred_char_texture.png" align="absmiddle"> <img src="assets/charred_char_model.png" align="absmiddle">
The Charred Char is the Aberration of the Char, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Charred Char drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, drop 1 <img src="assets/charcoal.png" align="absmiddle"> Charcoal, have 50% chance to drop 1 additional <img src="assets/charcoal.png" align="absmiddle"> Charcoal, and drop 15 experience points.

***

### Flounder <img src="assets/flounder_texture.png" align="absmiddle"> <img src="assets/flounder_model.png" align="absmiddle">
The Flounder is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence.

<details>
<summary>Flounders are generally catchable in warm biomes that are not oceans, and have a Weight of 20.</summary>
Flounders are catchable in the following biomes:

- Badlands
- Eroded Badlands
- Wooded Badlands
- Savanna
- Savanna Plateau
- Windswept Savanna
- Desert
- Bamboo Jungle
- Jungle
- Sparse Jungle
- Oasis
- Ancient Reservoir

</details><br>

When chopped, Flounders drop 1 generic chop loot boosted by the Felicity essence, 2 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillets, and drop 7 experience points.

The counterpart of the Flounder is the Char.

Flounders have been added to Fathoms in version 1.1 - "World Tour".

#### <img src="assets/aberration.png" align="absmiddle"> Floundry <img src="assets/floundry_texture.png" align="absmiddle"> <img src="assets/floundry_model.png" align="absmiddle">
The Floundry is the Aberration of the Flounder, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Flounderies drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot boosted by the Felicity essence, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, drop 1 <img src="assets/coal.png" align="absmiddle"> Coal, have 50% chance to drop 1 additional <img src="assets/coal.png" align="absmiddle"> Coal, and drop 15 experience points.

Flounderies are references to The Foundry, a collective of datapack developers and community that Lead, the developer of Fathoms, is part of.

*****

### Gar <img src="assets/gar_texture.png" align="absmiddle"> <img src="assets/gar_model.png" align="absmiddle">
The Gar is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/cunning.png" align="absmiddle"> Cunning essence.

<details>
<summary>Gars are generally catchable in swamps and jungles, and have a Weight of 10.</summary>
Gars are catchable in the following biomes:

- Swamp
- Mangrove Swamp
- Bamboo Jungle
- Jungle
- Sparse Jungle

</details><br>

When chopped, Gars drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and drop 7 experience points.

The counterpart of the Gar is the Arapaima.

Gars have been added to Fathoms in version 1.1 - "World Tour".

#### <img src="assets/aberration.png" align="absmiddle"> Scarred Gar <img src="assets/scarred_gar_texture.png" align="absmiddle"> <img src="assets/scarred_gar_model.png" align="absmiddle">
The Scarred Gar is the Aberration of the Gar, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Scarred Gar drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 15 experience points.

***

### Arapaima <img src="assets/arapaima_texture.png" align="absmiddle"> <img src="assets/arapaima_model.png" align="absmiddle">
The Arapaima is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/mass.png" align="absmiddle"> Mass essence.

<details>
<summary>Arapaima are generally catchable in swamps and jungles, and have a Weight of 10.</summary>
Arapaima are catchable in the following biomes:

- Swamp
- Mangrove Swamp
- Bamboo Jungle
- Jungle
- Sparse Jungle

</details><br>

When chopped, Arapaima drop 1 generic chop loot, 2 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe, and drop 7 experience points.

The counterpart of the Arapaima is the Gar.

Arapaima have been added to Fathoms in version 1.1 - "World Tour".

#### <img src="assets/aberration.png" align="absmiddle"> Flayed Arapaima <img src="assets/flayed_arapaima_texture.png" align="absmiddle"> <img src="assets/flayed_arapaima_model.png" align="absmiddle">
The Flayed Arapaima is the Aberration of the Arapaima, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Scarred Gar drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, and 15 experience points.

*****

### Koi <img src="assets/koi_texture.png" align="absmiddle"> <img src="assets/koi_model.png" align="absmiddle">
The Koi is a global fish that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Koi are catchable in the biome Cherry Grove, and have a Weight of 30.

When chopped, Koi drop 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 10 experience points.

Koi have been added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Decomposing Koi <img src="assets/decomposing_koi_texture.png" align="absmiddle"> <img src="assets/decomposing_koi_model.png" align="absmiddle">
The Decomposing Koi is the Aberration of the Koi, its rarity is <span style="color: #55FFFF;">Rare</span>.

When chopped, Decomposing Koi drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 15 experience points.

*****

### Angelfish <img src="assets/angelfish_texture.png" align="absmiddle"><img src="assets/angelfish_model.png" align="absmiddle">
The Angelfish is a global fish that has the <img src="assets/cunning.png" align="absmiddle"> Cunning essence, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Angelfish are catchable in the biomes Lukewarm Ocean, Deep Lukewarm Ocean, and Warm Ocean, and have a Weight of 5.

When chopped, Angelfish drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 10 experience points.

Angelfish have been added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Ichthys <img src="assets/ichthys_texture.png" align="absmiddle"> <img src="assets/ichthys_model.png" align="absmiddle">
The Ichthys is the Aberration of the Angelfish, its rarity is <span style="color: #55FFFF;">Rare</span>.

When chopped, Ichthyses drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 15 experience points.

Ichthyses are inspired by the [ichthys](https://en.wikipedia.org/wiki/Ichthys).

*****

### Amberjack <img src="assets/amberjack_texture.png" align="absmiddle"><img src="assets/amberjack_model.png" align="absmiddle">
The Amberjack is a global fish that has the <img src="assets/cunning.png" align="absmiddle"> Cunning essence, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Amberjacks are catchable in the biome Pale Garden, and have a Weight of 5.

When chopped, Amberjacks drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 10 experience points.

Amberjacks have been added to Fathoms in version 1.1 - "World Tour".

#### <img src="assets/aberration.png" align="absmiddle"> Entombed Amberjack <img src="assets/entombed_amberjack_texture.png" align="absmiddle"> <img src="assets/entombed_amberjack_model.png" align="absmiddle">
The Entombed Amberjack is the Aberration of the Amberjack, its rarity is <span style="color: #55FFFF;">Rare</span>.

When chopped, Entombed Amberjack drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, 2 <img src="assets/resin_clump.png" align="absmiddle"> Resin Clump, have 50% chance to drop 1 additional <img src="assets/resin_clump.png" align="absmiddle"> Resin Clump, and drop 15 experience points.

*****

### Lobster <img src="assets/lobster_texture.png" align="absmiddle"><img src="assets/lobster_model.png" align="absmiddle">
The Lobster is a global fish that has the <img src="assets/mass.png" align="absmiddle"> Mass essence.

Lobsters are catchable in the biomes Oasis and Ancient Resrvoir, and have a Weight of 15.

Lobsters have a tough shell that prevents them to be chopped by certain tools, their shell can only be pierced using a Ornate Cleaver or a Sacrificial Knife and they are unaffected by the chance to double loot of Ornate Cleavers.

When chopped, Lobsters drop 1 generic chop loot, 1 <img src="assets/lobster_tail.png" align="absmiddle"> Lobster Tail, have 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe, and drop 10 experience points.

Lobsters have been added to Fathoms in version 1.1 - "World Tour".

#### Blue Lobster <img src="assets/blue_lobster_texture.png" align="absmiddle"><img src="assets/blue_lobster_model.png" align="absmiddle">
The Blue Lobster is a variant of the Lobster, its rarity is <span style="color: #FF55FF;">Epic</span>.

Blue Lobsters have a Weight of 15 and a Quality of 3.<br> When a fish is reeled, before a specific fish is selected to be catched, a probability is tested and Blue Lobsters have 0.75% chance to be catchable, and 99.25% chance to be uncatchable.

Blue Lobsters have a tough shell and drop the same loot when chopped as Lobsters.

Blue Lobsters are not considered as classic Lobsters to the Ol' Mariner advancement and the Gastronomicon.<br>
Blue Lobsters are not part of the Ol' Mariner advancement and do not speicfically appear in the Gastronomicon. 

Blue Lobster items are named "Lobster?!", this is a reference to the datapack [Valiance](https://modrinth.com/datapack/valiance) and the name of heads of Shiny Bedazzles that is "Bedazzle Head?!".

#### <img src="assets/aberration.png" align="absmiddle"> Unsightly Mass <img src="assets/unsightly_mass_texture.png" align="absmiddle"> <img src="assets/unsightly_mass_model.png" align="absmiddle">
The Unsightly Mass is the Aberration of the Lobster, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Unsightly Masses have a tough shell that prevents them to be chopped by certain tools, their shell can only be pierced using a Ornate Cleaver or a Sacrificial Knife and they are unaffected by the chance to double loot of Ornate Cleavers.

When chopped, Unsightly Masses drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 20 experience points.

*****

### Nautilurk <img src="assets/nautilurk_texture.png" align="absmiddle"><img src="assets/nautilurk_model.png" align="absmiddle">
The Nautilurk is a global Aberration that has the <img src="assets/cunning.png" align="absmiddle"> Cunning essence, its rarity is <span style="color: #55FFFF;">Rare</span>.

Nautilurks are catchable in the biome Ancient Reservoir.

When chopped, Nautilurks drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, 1 <img src="assets/nautilus_shell.png" align="absmiddle"> Nautilus Shell, and 25 experience points.

Nautilurks have no ordinary equivalents.

Nautilurks have been added to Fathoms in version 1.1 - "World Tour".

*****

### Carcinomalocaris <img src="assets/carcinomalocaris_texture.png" align="absmiddle"><img src="assets/carcinomalocaris_model.png" align="absmiddle">
The Carcinomalocaris is a global Aberration that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence, its rarity is <span style="color: #55FFFF;">Rare</span>.

Carcinomalocari are catchable in the biome Ancient Reservoir.

When chopped, Carcinomalocari drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 25 experience points.

Carcinomalocari have no ordinary equivalents.

Carcinomalocari have been added to Fathoms in version 1.1 - "World Tour".

*****

### Pupfish <img src="assets/pupfish_texture.png" align="absmiddle"> <img src="assets/pupfish_model.png" align="absmiddle">
The Pupfish is a global fish that has the <img src="assets/vibrance.png" align="absmiddle"> Vibrance essence, its rarity is <span style="color: #55FFFF;">Rare</span>.

Pupfish are catchable in the biome Mushroom Fields, and have a Weight of 30.

When chopped, Pupfish drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 5 experience points.

Pupfish have no Aberration.

Pupfish are inspired by the [Devils Hole pupfish, *Cyprinodon diabolis*](https://en.wikipedia.org/wiki/Devils_Hole_pupfish).

Pupfish have been added to Fathoms in version 1.0 - "Dredge the Depths".

*****

### Tripodfish <img src="assets/tripodfish_texture.png" align="absmiddle"> <img src="assets/tripodfish_model.png" align="absmiddle">
The Tripodfish is a global fish that has the <img src="assets/abyssal.png" align="absmiddle"> Abyssal essence, its rarity is <span style="color: #55FFFF;">Rare</span>.

Tripodfish are catchable in the biome Deep Dark, and have a Weight of 30.

When chopped, Pupfish drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 5 experience points.

Tripodfish have no Aberration.

Tripodfish have been added to Fathoms in version 1.1 - "World Tour".

*****

### Swordfish <img src="assets/swordfish_texture.png" align="absmiddle">
The Swordfish is a global fish that originates from the datapack *[The Creeper's Code](https://thecreeperscode.com)* and have compatibility features in Fathoms.

<details>
<summary>Swordfish are generally catchable in cold oceans when <i>The Creeper's Code</i> is installed, and have a Weight of 2.</summary>
Swordfish are catchable in the following biomes:

- Cold Ocean
- Deep Cold Ocean
- Frozen Ocean
- Deep Frozen Ocean

</details><br>

Swordfish have no essences and are non choppable.

Swordfish have properties of sword and have similar combat attributes to Stone Swords, they are unbreakable.

Swordfish are edible, they damage entities that eat them, the damages are increased by the Sharpness enchantment.

The compatibility with Swordfish and the addition of Bronzejaw Swordfish have been added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Bronzejaw Swordfish <img src="assets/bronzejaw_swordfish_texture.png" align="absmiddle">
The Bronzejaw Swordfish is the Aberration of the Swordfish, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Bronzejaw Swordfish have no essences and are non choppable, they can be eaten to generate a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, and damage the entity that eats them similarly to ordinary Swordfish.

Bronzejaw Swordfish have properties of sword and have similar combat attributes to Iron Swords, they are unbreakable.

Bronzejaw Swordfish items are resistant to damages of fire, explosion, lightning, and catctus.

*******

<img src="assets/fish_list_image_3.png" align="absmiddle">

**********

*Updated for Fathoms 1.1 - "World Tour".*