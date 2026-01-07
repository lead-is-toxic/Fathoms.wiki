<!--Images of models have been made by opening the model in Blockbench, selecting the "Isometric Left (2:1)" angle, and unzooming the camera until what is displayed is 64 (or less) pixels tall, 32 or less pixels for the Mangrove Chopping Block.

Images of texture have been made by upscaling the texture to be 32x32 pixels for inline items and 64x64 pixels for fish textures in the section of each fish.-->

Fathoms contains a collection of fish that can be caught in different conditions, and have different properties.<br>
Most fish species have an **Aberration**, a distorted variation that is generally rarer than the ordinary fish, and that have particular properties.<br>

<details>
<summary>Technical Information</summary>

When loot is caught via fishing, Fathoms first defines the type of loot, that can be either ordinary fish, Aberration, junk, or treasure.<br>
To define what loot is caught, Fathoms uses Weight, the more Weight an entry has, the more chance it has to be selected if its conditions to be available are fullfilled.<br>
To define what loot is caught, Fathoms uses Quality, that is affected by [Luck](https://minecraft.wiki/w/Luck).

By default:
- Ordinary Fish have 50 Weight and -1 Quality.
- Aberrations have 2 Weight and 1 Quality during daytime, and 4 Weight and 2 Quality during nighttime.
- Junk has 15 Weight and -2 Quality and is uncatchable in Ancient Reservoirs.
- Treasures have 2 Weight and 2 Quality.

These values can be affected by Baits.

When an ordinary fish is selected, the caught fish depends on the conditions to catch the fish, like the biomes that the fish is in, and on it's specific Weight and Quality property.<br>
Aberrations do not use Weight, and so when an Aberration is selected, all of the Aberrations of which the conditions to be available are fullfilled generally have the same chance to be caught.

</details><br>

<details>
<summary>Treasure Loot</summary>

All biomes:
- <img src="assets/nautilus_shell.png" align="absmiddle"> Nautilus Shell, with 12 Weight.
- <img src="assets/name_tag.png" align="absmiddle"> Name Tag, with 6 Weight.
- <img src="assets/enchanted_book.png" align="absmiddle"> Enchanted Book enchanted with a level from 10 to 20 with the enchantments that generated loot can commonly have, with 2 Weight.

Deep Frozen Ocean, Deep Cold Ocean, Deep Ocean, Deep Lukewarm Ocean, Frozen Ocean, Ocean, Cold Ocean, Lukewarm Ocean, and Warm Ocean:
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

All biomes:
- <img src="assets/leather.png" align="absmiddle"> Leather, with 3 Weight.
- <img src="assets/bone.png" align="absmiddle"> Bone, with 2 Weight.
- <img src="assets/string.png" align="absmiddle"> String, with 3 Weight.
- <img src="assets/ink_sac.png" align="absmiddle"> Ink Sac, with 2 Weight.
- <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, with 2 Weight.

Swamp and Mangrove Swamp:

- <img src="assets/lily_pad.png" align="absmiddle"> Lily Pad, with 3 Weight.

Jungle, Sparse Jungle, and Bamboo Jungle:

- <img src="assets/bamboo.png" align="absmiddle"> Bamboo, with 2 Weight.

</details>


***
### Family & Essence

Fish can have a **Family**, that is either <img src="assets/solstice.png" align="absmiddle"> Solstice or <img src="assets/eclipse.png" align="absmiddle"> Eclipse. All fish that have a Family have a counterpart species that is catchable in the same conditions and has the counterpart Family.

The Family of fish that is catchable is determined by the moon phase.

| <img src="assets/solstice.png" align="absmiddle"> Solstice Family | <img src="assets/eclipse.png" align="absmiddle"> Eclipse Family |
| -------- | -------- |
| <img src="assets/full_moon.png" align="absmiddle"> Full Moon | <img src="assets/new_moon.png" align="absmiddle"> New Moon |
| <img src="assets/waxing_gibbous.png" align="absmiddle"> Waxing Gibbous | <img src="assets/waning_crescent.png" align="absmiddle"> Waning Crescent |
| <img src="assets/first_quarter.png" align="absmiddle"> First Quarter | <img src="assets/third_quarter.png" align="absmiddle"> Third Quarter |
| <img src="assets/waxing_crescent.png" align="absmiddle"> Waxing Crescent | <img src="assets/waning_gibbous.png" align="absmiddle"> Waning Gibbous |

Fish can have an **Essence**. There are currently five essences:
- <img src="assets/felicity.png" align="absmiddle"> Felicity, which is associated with good luck
- <img src="assets/mass.png" align="absmiddle"> Mass, which is associated with largeness and high nutritional value
- <img src="assets/cunning.png" align="absmiddle"> Cunning, which is associated with irregular survival tactics
- <img src="assets/stamina.png" align="absmiddle"> Stamina, which is associated with strength
- <img src="https://github.com/user-attachments/assets/6869879e-0648-486a-8fe0-035e2aff295b" align="absmiddle"> Mystique, which is associated with strangeness and obscurity

There are two unused Essences:
- <img src="assets/vibrance.png" align="absmiddle"> Vibrance, which is associated with colorfulness
- <img src="assets/abyssal.png" align="absmiddle"> Abyssal, which is associated with extreme and unlikely locations

Essences are used when performing [Rituals](https://github.com/leadasintheelement/Fathoms/wiki/Rituals) and can affect loot from chopping fish, detailed below.

***
### Chopping

All fish can be chopped by being placed on a <img src="assets/mangrove_chopping_block.png" align="absmiddle"> Chopping Block and then being cut with a Sword, Axe, or Ornate Cleaver. This creates loot that varies based on random chance and the properties of the fish being chopped. Each fish also drops an amount of experience, usually tied to the fish's rarity.<br>

<details>
<summary>Generic Chopping Loot</summary>
All fish share a chopping loot pool that contains items with a small chance of dropping.

There is a 5% chance for any of the following to drop:
- 1 to 3 <img src="assets/iron_nugget.png" align="absmiddle"> Iron Nuggets
- 1 to 3 <img src="assets/gold_nugget.png" align="absmiddle"> Gold Nuggets
- 1 <img src="assets/emerald.png" align="absmiddle"> Emerald
- 1 <img src="assets/prismarine_crystals.png" align="absmiddle"> Prismarine Crystals
- 1 <img src="assets/diamond.png" align="absmiddle"> Diamond

There is an additional 2% chance for each fish to drop a <img src="assets/sunken_key.png" align="absmiddle"> Sunken Key.
</details><br>

<img src="assets/mass.png" align="absmiddle"> Mass Fish have 25% chance to drop <img src="assets/roe.png" align="absmiddle"> Roe (Aberrations with the Mass Essence cannot drop Roe).<br>
<img src="assets/felicity.png" align="absmiddle"> Felicity Fish have double the chance to drop generic chopping loot (10% chance for the content of the first pool and a 4% chance for a <img src="assets/sunken_key.png" align="absmiddle"> Sunken Key).<br>
<img src="assets/cunning.png" align="absmiddle"> Cunning Fish drop 50% more experience than other essence fish of the same rarity.
<img src="assets/stamina.png" align="absmiddle"> Stamina Fish have a 50% chance to drop Bone Meal.<br>
<img src="https://github.com/user-attachments/assets/6869879e-0648-486a-8fe0-035e2aff295b" align="absmiddle"> Mystique Fish have a 50% chance to drop an Abnormal Ink Sac.

***

### Other

All fish, including <img src="assets/fish_fillet.png" align="absmiddle">Raw Fish and <img src="https://github.com/user-attachments/assets/b6616215-8500-498e-bb91-ed3b83477815" align="absmiddle">Aberrated Raw Fish, can be used to craft <img src="assets/chum.png" align="absmiddle">[Chum](https://github.com/leadasintheelement/Fathoms/wiki/Bait#chum-), tame Cats, and can be cooked and eaten.

***

### Fish List

### Cod <img src="https://github.com/user-attachments/assets/5cc298a9-e9c4-4620-bee0-3c19c74b2616" align="absmiddle"> <img src="https://github.com/user-attachments/assets/c3f54375-e4ee-4f08-98af-8f2a37ac48e7" align="absmiddle">

Cod are a global fish with the <img src="assets/mass.png" align="absmiddle">Mass essence. They can be chopped for <img src="assets/fish_fillet.png" align="absmiddle">Raw Fish, <img src="assets/roe.png" align="absmiddle">Roe, and generic chopping loot.

<details>
<summary>Catchable Biomes</summary>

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

#### <img src="https://github.com/user-attachments/assets/95f268f1-ff20-4fe0-923b-22a4af02fea3" align="absmiddle"> Wispy Cod <img src="https://github.com/user-attachments/assets/53201790-4567-4c82-82a1-2604fc6c1fd0" align="absmiddle"> <img src="https://github.com/user-attachments/assets/3af81d05-8225-4c7c-9f5e-a1af96c07a43" align="absmiddle">

Wispy Cod are the aberration form of Cod. They can be chopped for 
<img src="https://github.com/user-attachments/assets/b6616215-8500-498e-bb91-ed3b83477815" align="absmiddle">
Raw Aberrated Fish, generic chopping loot, and a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart.

Cod and Wispy Cod were present in Version 1.0 - "Dredge the Depths", but weren't fully integrated until Version 1.2 - "Dredge Deeper"

*****

### Salmon <img src="https://github.com/user-attachments/assets/422ed545-139e-4bfc-afce-54233762e46f" align="absmiddle"> <img src="https://github.com/user-attachments/assets/c35e37ab-1136-4d60-9b60-6b8daa206f67" align="absmiddle">

Salmon are a global fish with the <img src="assets/stamina.png" align="absmiddle">Stamina essence. They can be chopped for <img src="assets/fish_fillet.png" align="absmiddle">Raw Fish, Bone Meal, and generic chopping loot.

<details>
<summary>Catchable Biomes</summary>

- River
- Frozen River
- Cold Ocean
- Deep Cold Ocean
- Frozen Ocean
- Deep Frozen Ocean
- Swamp
- Mangrove Swamp

</details><br>

#### <img src="https://github.com/user-attachments/assets/95f268f1-ff20-4fe0-923b-22a4af02fea3" align="absmiddle"> Torn Salmon <img src="https://github.com/user-attachments/assets/4feac797-522c-461a-9864-2d5be158ab92" align="absmiddle"> <img src="https://github.com/user-attachments/assets/e3750776-821e-42f9-a3b4-7a6bb0ad4e70" align="absmiddle">

Torn Salmon are the aberration form of Salmon. They can be chopped for 
<img src="https://github.com/user-attachments/assets/b6616215-8500-498e-bb91-ed3b83477815" align="absmiddle">
Raw Aberrated Fish, Bone Meal, generic chopping loot, and a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart.

Salmon and Torn Salmon were present in Version 1.0 - "Dredge the Depths", but weren't fully integrated until Version 1.2 - "Dredge Deeper"

*****

### Clownfish <img src="https://github.com/user-attachments/assets/b915cf23-39fd-4774-a84f-3e19edf01e66" align="absmiddle"> <img src="https://github.com/user-attachments/assets/4e687609-0e9f-4d5f-9c39-ed6ae0664e4d" align="absmiddle">

Clownfish are a global fish with the <img src="https://github.com/user-attachments/assets/6869879e-0648-486a-8fe0-035e2aff295b" align="absmiddle">Mystique essence. They can be chopped for <img src="assets/fish_fillet.png" align="absmiddle">Raw Fish, Abnormal Ink Sacs, and generic chopping loot.

<details>
<summary>Catchable Biomes</summary>

- Lukewarm Ocean
- Deep Lukewarm Ocean
- Warm Ocean
- Mangrove Swamp
- Lush Caves

</details><br>

#### <img src="https://github.com/user-attachments/assets/95f268f1-ff20-4fe0-923b-22a4af02fea3" align="absmiddle"> Jesterfish <img src="https://github.com/user-attachments/assets/c17b6fc5-ed67-41b7-9008-09c9c9b1e540" align="absmiddle"> <img src="https://github.com/user-attachments/assets/d9e7d0b1-97ff-492e-9052-2456c959ccff" align="absmiddle">

Jesterfish are the aberration form of Clownfish. They can be chopped for 
<img src="https://github.com/user-attachments/assets/b6616215-8500-498e-bb91-ed3b83477815" align="absmiddle">
Raw Aberrated Fish, Abnormal Ink Sacs, generic chopping loot, and a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart.

Clownfish and Jesterfish were present in Version 1.0 - "Dredge the Depths", but weren't fully integrated until Version 1.2 - "Dredge Deeper"

*****

### Pufferfish <img src="https://github.com/user-attachments/assets/3184a849-8f57-4a42-b40a-f7a9fc7282a5" align="absmiddle"> <img src="https://github.com/user-attachments/assets/664f0c28-1682-4c7f-9197-65edb1e9bc82" align="absmiddle">

Pufferfish are a global fish with the <img src="assets/cunning.png" align="absmiddle">Cunning essence. They can be chopped for <img src="assets/fish_fillet.png" align="absmiddle">Raw Fish, and generic chopping loot.

<details>
<summary>Catchable Biomes</summary>

- Lukewarm Ocean
- Deep Lukewarm Ocean
- Warm Ocean

</details><br>

#### <img src="https://github.com/user-attachments/assets/95f268f1-ff20-4fe0-923b-22a4af02fea3" align="absmiddle"> Shimmerspine Pufferfish <img src="https://github.com/user-attachments/assets/9a817d86-12de-4b1a-8542-45ba20ecb271" align="absmiddle"> <img src="https://github.com/user-attachments/assets/1809e712-feb6-4f4b-a844-1cc8f37efd3e" align="absmiddle">

Shimmerspine Pufferfish are the aberration form of Pufferfish. They can be chopped for 
<img src="https://github.com/user-attachments/assets/b6616215-8500-498e-bb91-ed3b83477815" align="absmiddle">
Raw Aberrated Fish, generic chopping loot, and a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart.

Pufferfish and Shimmerspine Pufferfish were present in Version 1.0 - "Dredge the Depths", but weren't fully integrated until Version 1.2 - "Dredge Deeper"

*****

### Carp <img src="assets/carp_texture.png" align="absmiddle"> <img src="assets/carp_model.png" align="absmiddle">
The Carp is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence.

<details>
<summary>Carp are generally catchable in biomes of freshwater, are catchable in any biomes that have no other fish specifically assigned, and have a Weight of 30.</summary>
Carp are catchable in the following biomes:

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

Carp are also catchable in all biomes that have no other fish specifically assigned, such as the Plains biome.

</details><br>

When chopped, Carp drop 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 3 experience points.

The counterpart of the Carp is the Bass.

Carp were added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Man-Faced Carp <img src="assets/man_faced_carp_texture.png" align="absmiddle"> <img src="assets/man_faced_carp_model.png" align="absmiddle">
The Man-Faced Carp is the Aberration of the Carp, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Man-Faced Carp drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 15 experience points.
***

### Bass <img src="assets/bass_texture.png" align="absmiddle"> <img src="assets/bass_model.png" align="absmiddle">
The Bass is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/mass.png" align="absmiddle"> Mass essence.

<details>
<summary>Bass are generally catchable in biomes of freshwater, are catchable in any biomes that have no other fish specifically assigned, and have a Weight of 30.</summary>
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

Bass are also catchable in all biomes that have no other fish specifically assigned, such as the Plains biome.

</details><br>

When chopped, Bass drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 25% chance to drop 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe, and drop 3 experience points.

The counterpart of the Bass is the Carp.

Bass were added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Bottomless Bass <img src="assets/bottomless_bass_texture.png" align="absmiddle"> <img src="assets/bottomless_bass_model.png" align="absmiddle">
The Bottomless Bass is the Aberration of the Bass, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Bottomless Bass drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, and 15 experience points.

*****

### Catfish <img src="assets/catfish_texture.png" align="absmiddle"> <img src="assets/catfish_model.png" align="absmiddle">
The Catfish is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/stamina.png" align="absmiddle"> Stamina essence.

Catfish are catchable in the biomes River, Frozen River, Swamp, and Mangrove Swamp. Catfish have a Weight of 20.

When chopped, Catfish drop 1 generic chop loot, 2 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillets, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and drop 3 experience points.

The counterpart of the Catfish is the Trout.

Catfish were added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Obsidian Catfish <img src="assets/obsidian_catfish_texture.png" align="absmiddle"> <img src="assets/obsidian_catfish_model.png" align="absmiddle">
The Obsidian Catfish is the Aberration of the Catfish, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Obsidian Catfish drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, and 15 experience points.

***

### Trout <img src="assets/trout_texture.png" align="absmiddle"> <img src="assets/trout_model.png" align="absmiddle">
The Trout is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence.

Trout are catchable in the biomes River, Frozen River, Swamp, and Mangrove Swamp. Trout have a Weight of 20.

When Chopped, Trout drop 1 generic chop loot boosted by the Felicity essence, 2 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillets, have 25% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and drop 3 experience points.

The counterpart of the Trout is the Catfish.

Trout were added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Mouthful Trout <img src="assets/mouthful_trout_texture.png" align="absmiddle"> <img src="assets/mouthful_trout_model.png" align="absmiddle">
The Mouthful Trout is the Aberration of the Trout, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When Chopped, Mouthful Trout drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot boosted by the Felicity essence, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 15 experience points.

*****

### Bream <img src="assets/bream_texture.png" align="absmiddle"> <img src="assets/bream_model.png" align="absmiddle">
The Bream is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence.

Bream are catchable in the biomes River and Frozen River during night, and have a Weight of 30.

When chopped, Bream drop 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 5 experience points.

The counterpart of the Bream is the Walleye.

Bream were added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Gleaming Bream <img src="assets/gleaming_bream_texture.png" align="absmiddle"> <img src="assets/gleaming_bream_model.png" align="absmiddle">
The Gleaming Bream is the Aberration of the Bream, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Gleaming Bream drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 15 experience points.

***

### Walleye <img src="assets/walleye_texture.png" align="absmiddle"> <img src="assets/walleye_model.png" align="absmiddle">
The Walleye is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/cunning.png" align="absmiddle"> Cunning essence.

Walleyes are catchable in the biomes River and Frozen River during night, and have a Weight of 30.

When chopped, Walleyes drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 3 experience points.

The counterpart of the Walleye is the Bream.

Walleyes were added to Fathoms in version 1.0 - "Dredge the Depths".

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

Minnows were added to Fathoms in version 1.1 - "World Tour".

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

Tuna were added to Fathoms in version 1.0 - "Dredge the Depths".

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

Red Snappers were added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Eyeballer Jones <img src="assets/eyeballer_jones_texture.png" align="absmiddle"> <img src="assets/eyeballer_jones_model.png" align="absmiddle">
The Eyeballer Jones is the Aberration of the Red Snapper, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Eyeballer Joneses drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, have 50% chance to drop 1 additional <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and drop 13 experience points.

*****

### Halibut <img src="assets/halibut_texture.png" align="absmiddle"> <img src="assets/halibut_model.png" align="absmiddle">
The Tuna is a fish of the <img src="assets/solstice.png" align="absmiddle"> Solstice family that has the <img src="assets/stamina.png" align="absmiddle"> Mass essence.

<details>
<summary>Halibut are generally catchable in oceans, and have a Weight of 20.</summary>
Halibut are catchable in the following biomes:

- Cold Ocean
- Deep Cold Ocean
- Frozen Ocean
- Deep Frozen Ocean

</details><br>

When chopped, Halibut drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and drop 7 experience points.

The counterpart of the Halibut is the Tilapia.

Halibut were added to Fathoms in version 1.1 - "World Tour".

#### <img src="assets/aberration.png" align="absmiddle"> Crystal Halibut <img src="assets/crystal_halibut_texture.png" align="absmiddle"> <img src="assets/crystal_halibut_model.png" align="absmiddle">
The Crystal Halibut is the Aberration of the Halibut, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Crystal Halibut drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, and 15 experience points.

***

### Tilapia <img src="assets/tilapia_texture.png" align="absmiddle"> <img src="assets/tilapia_model.png" align="absmiddle">
The Tilapia is a fish of the <img src="assets/eclipse.png" align="absmiddle"> Eclipse family that has the <img src="assets/mass.png" align="absmiddle"> Mass essence.

<details>
<summary>Tilapia are generally catchable in oceans, and have a Weight of 20.</summary>
Tilapia are catchable in the following biomes:

- Cold Ocean
- Deep Cold Ocean
- Frozen Ocean
- Deep Frozen Ocean

</details><br>

When chopped, Tilapia drop 1 generic chop loot, 2 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillets, have 50% chance to drop 1 additional <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, have 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe, and drop 7 experience points.

The counterpart of the Tilapia is the Halibut.

Tilapia were added to Fathoms in version 1.1 - "World Tour".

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

Shrimp were added to Fathoms in version 1.0 - "Dredge the Depths".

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

Anglerfish were added to Fathoms in version 1.0 - "Dredge the Depths".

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

Eels were added to Fathoms in version 1.0 - "Dredge the Depths".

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

Perch were added to Fathoms in version 1.0 - "Dredge the Depths".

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

Pike were added to Fathoms in version 1.0 - "Dredge the Depths".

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

Char were added to Fathoms in version 1.1 - "World Tour".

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

Flounders were added to Fathoms in version 1.1 - "World Tour".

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

Gars were added to Fathoms in version 1.1 - "World Tour".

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

Arapaima were added to Fathoms in version 1.1 - "World Tour".

#### <img src="assets/aberration.png" align="absmiddle"> Flayed Arapaima <img src="assets/flayed_arapaima_texture.png" align="absmiddle"> <img src="assets/flayed_arapaima_model.png" align="absmiddle">
The Flayed Arapaima is the Aberration of the Arapaima, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

When chopped, Scarred Gar drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 2 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Fleshes, and 15 experience points.

*****

### Koi <img src="assets/koi_texture.png" align="absmiddle"> <img src="assets/koi_model.png" align="absmiddle">
The Koi is a global fish that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Koi are catchable in the biome Cherry Grove, and have a Weight of 30.

When chopped, Koi drop 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 10 experience points.

Koi were added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Decomposing Koi <img src="assets/decomposing_koi_texture.png" align="absmiddle"> <img src="assets/decomposing_koi_model.png" align="absmiddle">
The Decomposing Koi is the Aberration of the Koi, its rarity is <span style="color: #55FFFF;">Rare</span>.

When chopped, Decomposing Koi drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot boosted by the Felicity essence, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 15 experience points.

*****

### Angelfish <img src="assets/angelfish_texture.png" align="absmiddle"><img src="assets/angelfish_model.png" align="absmiddle">
The Angelfish is a global fish that has the <img src="assets/cunning.png" align="absmiddle"> Cunning essence, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Angelfish are catchable in the biomes Lukewarm Ocean, Deep Lukewarm Ocean, and Warm Ocean, and have a Weight of 5.

When chopped, Angelfish drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 10 experience points.

Angelfish were added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Ichthys <img src="assets/ichthys_texture.png" align="absmiddle"> <img src="assets/ichthys_model.png" align="absmiddle">
The Ichthys is the Aberration of the Angelfish, its rarity is <span style="color: #55FFFF;">Rare</span>.

When chopped, Ichthyses drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 15 experience points.

Ichthyses are inspired by the [ichthys](https://en.wikipedia.org/wiki/Ichthys).

*****

### Amberjack <img src="assets/amberjack_texture.png" align="absmiddle"><img src="assets/amberjack_model.png" align="absmiddle">
The Amberjack is a global fish that has the <img src="assets/cunning.png" align="absmiddle"> Cunning essence, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Amberjacks are catchable in the biome Pale Garden, and have a Weight of 5.

When chopped, Amberjacks drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 10 experience points.

Amberjacks were added to Fathoms in version 1.1 - "World Tour".

#### <img src="assets/aberration.png" align="absmiddle"> Entombed Amberjack <img src="assets/entombed_amberjack_texture.png" align="absmiddle"> <img src="assets/entombed_amberjack_model.png" align="absmiddle">
The Entombed Amberjack is the Aberration of the Amberjack, its rarity is <span style="color: #55FFFF;">Rare</span>.

When chopped, Entombed Amberjack drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, 2 <img src="assets/resin_clump.png" align="absmiddle"> Resin Clump, have 50% chance to drop 1 additional <img src="assets/resin_clump.png" align="absmiddle"> Resin Clump, and drop 15 experience points.

*****

### Lobster <img src="assets/lobster_texture.png" align="absmiddle"><img src="assets/lobster_model.png" align="absmiddle">
The Lobster is a global fish that has the <img src="assets/mass.png" align="absmiddle"> Mass essence.

Lobsters are catchable in the biomes Oasis and Ancient Resrvoir, and have a Weight of 15.

Lobsters have a tough shell that prevents them to be chopped by certain tools, their shell can only be pierced using a Ornate Cleaver or a Sacrificial Knife.

When chopped, Lobsters drop 1 generic chop loot, 1 <img src="assets/lobster_tail.png" align="absmiddle"> Lobster Tail, have 25% chance to drop 1 <img src="assets/roe.png" align="absmiddle"> Roe, and drop 10 experience points.

Lobsters were added to Fathoms in version 1.1 - "World Tour".

#### Blue Lobster <img src="assets/blue_lobster_texture.png" align="absmiddle"><img src="assets/blue_lobster_model.png" align="absmiddle">
The Blue Lobster is a variant of the Lobster, its rarity is <span style="color: #FF55FF;">Epic</span>.

Blue Lobsters have a Weight of 15 and a Quality of 3.<br> When a fish is reeled, before a specific fish is selected to be catched, a probability is tested and Blue Lobsters have 0.75% chance to be catchable, and 99.25% chance to be uncatchable.

Blue Lobsters have a tough shell and drop the same loot when chopped as Lobsters.

Blue Lobsters are not considered as classic Lobsters to the Ol' Mariner advancement and the Gastronomicon.<br>
Blue Lobsters are not part of the Ol' Mariner advancement and do not speicfically appear in the Gastronomicon. 

Blue Lobster items are named "Lobster?!", this is a reference to the datapack [Valiance](https://modrinth.com/datapack/valiance) and the name of heads of Shiny Bedazzles that is "Bedazzle Head?!".

#### <img src="assets/aberration.png" align="absmiddle"> Unsightly Mass <img src="assets/unsightly_mass_texture.png" align="absmiddle"> <img src="assets/unsightly_mass_model.png" align="absmiddle">
The Unsightly Mass is the Aberration of the Lobster, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Unsightly Masses have a tough shell that prevents them to be chopped by certain tools, their shell can only be pierced using a Ornate Cleaver or a Sacrificial Knife.

When chopped, Unsightly Masses drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 generic chop loot, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 20 experience points.

*****

### Nautilurk <img src="assets/nautilurk_texture.png" align="absmiddle"><img src="assets/nautilurk_model.png" align="absmiddle">
The Nautilurk is a global Aberration that has the <img src="assets/cunning.png" align="absmiddle"> Cunning essence, its rarity is <span style="color: #55FFFF;">Rare</span>.

Nautilurks are catchable in the biome Ancient Reservoir.

When chopped, Nautilurks drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, 1 <img src="assets/nautilus_shell.png" align="absmiddle"> Nautilus Shell, and 25 experience points.

Nautilurks have no ordinary equivalents.

Nautilurks were added to Fathoms in version 1.1 - "World Tour".

*****

### Carcinomalocaris <img src="assets/carcinomalocaris_texture.png" align="absmiddle"><img src="assets/carcinomalocaris_model.png" align="absmiddle">
The Carcinomalocaris is a global Aberration that has the <img src="assets/felicity.png" align="absmiddle"> Felicity essence, its rarity is <span style="color: #55FFFF;">Rare</span>.

Carcinomalocari are catchable in the biome Ancient Reservoir.

When chopped, Carcinomalocari drop 1 <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, 1 <img src="assets/rotten_flesh.png" align="absmiddle"> Rotten Flesh, and 25 experience points.

Carcinomalocari have no ordinary equivalents.

Carcinomalocari were added to Fathoms in version 1.1 - "World Tour".

*****

### Pupfish <img src="assets/pupfish_texture.png" align="absmiddle"> <img src="assets/pupfish_model.png" align="absmiddle">
The Pupfish is a global fish that has the <img src="assets/vibrance.png" align="absmiddle"> Vibrance essence, its rarity is <span style="color: #55FFFF;">Rare</span>.

Pupfish are catchable in the biome Mushroom Fields, and have a Weight of 30.

When chopped, Pupfish drop 1 generic chop loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 5 experience points.

Pupfish have no Aberration.

Pupfish are inspired by the [Devils Hole pupfish, *Cyprinodon diabolis*](https://en.wikipedia.org/wiki/Devils_Hole_pupfish).

Pupfish were added to Fathoms in version 1.0 - "Dredge the Depths".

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

The compatibility with Swordfish and the addition of Bronzejaw Swordfish were added to Fathoms in version 1.0 - "Dredge the Depths".

#### <img src="assets/aberration.png" align="absmiddle"> Bronzejaw Swordfish <img src="assets/bronzejaw_swordfish_texture.png" align="absmiddle">
The Bronzejaw Swordfish is the Aberration of the Swordfish, its rarity is <span style="color: #FFFF55;">Uncommon</span>.

Bronzejaw Swordfish have no essences and are non choppable, they can be eaten to generate a <img src="assets/tell_tale_heart.png" align="absmiddle"> Tell-Tale Heart, and damage the entity that eats them similarly to ordinary Swordfish.

Bronzejaw Swordfish have properties of sword and have similar combat attributes to Iron Swords, they are unbreakable.

Bronzejaw Swordfish items are resistant to damages of fire, explosion, lightning, and catctus.

*******

## Fish Guide

<img src="https://github.com/user-attachments/assets/a7253aa3-5819-47b6-a0ed-c7e9b76f2a36" align="absmiddle">

## Removed Fish:

### Tripodfish <img src="assets/tripodfish_texture.png" align="absmiddle"> <img src="assets/tripodfish_model.png" align="absmiddle">
The Tripodfish is a global fish that has the <img src="assets/Abyssal.png" align="absmiddle"> Abyssal essence, its rarity is <span style="color: #55FFFF;">Rare</span>.

Tripodfish are catchable in the Deep Dark with a Weight of 30.

When chopped, Tripodfish drop 1 generic chopping loot, 1 <img src="assets/fish_fillet.png" align="absmiddle"> Fish Fillet, and 5 experience points.

Tripodfish have no Aberration.

Tripodfish were added Version 1.1 - "World Tour", and removed in Version 1.2 - "Dredge Deeper". When updating a world to 1.2 from an earlier version, Tripodfish will be converted into Sculk Veins.

***


### Version History

**1.0** - "Dredge the Depths"

- Added the following rituals:
- Added 35 Fish:
    - **Wispy Cod**
    - **Torn Salmon**
    - **Shimmerspine Pufferfish**
    - **Jesterfish**
    - **Carp & Man-Faced Carp**
    - **Bass & Bottomless Bass**
    - **Catfish & Obsidian Catfish**
    - **Bream & Gleaming Bream**
    - **Trout & Mouthful Trout**
    - **Walleye & Lobotom-eye**
    - **Perch & Feathered Perch**
    - **Pike & Gnashing Pike**
    - **Red Snapper & Eyeballer Jones**
    - **Tuna & Sporing Tuna**
    - **Angelfish & Ichthys**
    - **Shrimp & Ghost Shrimp**
    - **Anglerfish & Tanglerfish**
    - **Eel & Volt Eel**
    - **Koi & Decomposing Koi**
    - **Pupfish**

**1.1** - "World Tour"
- Added 22 Fish:
    - **Minnow & Spider Minnow**
    - **Halibut & Crystal Halibut**
    - **Tilapia & Radiant Tilapia**
    - **Char & Charred Char**
    - **Gar & Scarred Gar**
    - **Flounder & Floundry**
    - **Arapima & Flayed Arapima**
    - **Lobster, Unsightly Mass, & Blue Lobster**
    - **Nautilurk**
    - **Carcinomalocaris**
    - **Amberjack & Entombed Amberjack**
    - **Tripodfish**

**1.2** - "Dredge Deeper"
- Removed Tripodfish
- Vanilla Fish have been replaced with custom items, meaning they can now be chopped and used in rituals. Every other fish now uses Cod, Salmon, and other base items so they can be used for crafting Chum and taming Cats.
- Added the Mystique Essence
- Added 10 Fish:
    - **Grouper & Consumed Grouper**
    - **Haddock & Anguished Haddock**
    - **Wreckfish & Moby Wreck**
    - **Gildgill**
    - **Coelacanth & Bedazzling Coelacanth**
    - **Caesarmaw**
- Added 4 Fish in 1.2.2:
    - **Corrupt Carp & Crazed Carp**
    - **Blind Bass & Benthic Bass**

***

*Currently updating for Fathoms 1.2 - "Dredge Deeper"*