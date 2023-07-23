# Technical Details of the Datapack

### About the Superflat Dimensions Versions:
* Mansions, Monuments, Strongholds, Mineshafts, End Cities and Nether Fossils (Nether Fossils are for some reason are considered a structure in the code), all have hard-coded heights of generation, so they cannot be moved with a Datapack.  
  * This is why the Superflat world generates at the height that it does. If were much lower, Mansions wouldn't generate.
  * This is also why Monuments cut through the bedrock, Strongholds and Mineshafts are under the bedrock. This presents an interesting challenge to the player, and is kind of funny.
    * Don't worry though! The true bottom of the world is at y =-64, so you can safely live, place blocks, and mine under the bedrock!
* On a similar note, Buried Treasures are hard-coded to generate a certain distance down (kind of? it's confusing) and won't generate naturally. I've solved this by recreating it as a custom structure, which has customizable heights. 
  * Because of a quirk with custom structures, Buried Treasures won't generate at the (9,9) chunk coordinate (like they normally do, if you didn't know) and instead will generate at the (0,0) chunk coordinate. 
  * Unfortunately it is very difficult to do this for the other structures mentioned above or I would do this.
* Technically, two types of foliage do generate in the "Classic Flat" preset, which are Kelp and Chorus Fruit (technically there are other End Features kept as well).
  * The significance of this is that the Advancement "A Balanced Diet" requires eating all food items. There is no other source of Chorus Fruit, and the only other source of Kelp is the Wandering Trader, which would be cumbersome.
  * With that, All Advancements are possible given the limitations. I've put the challenge up to you to figure out how ;). Some Advancements are straight-forward, and some convoluted.
* The main reason I made the Nether generate at y = 32 was to avoid the ugly void fog at the bottom of the Nether, and also to make it in-line with the overworld/end (as they generate at y = 64, felt right to go half that).
  * Additionally, that meant that Nether Ruined Portals wouldn't float (Again, unable to change height of generation).
* All of the structures that generate with a "beardifier" (function that adds generates terrain below a structure) made a big mess under the bedrock, so I removed that from all of those structures.
* One of the structures that can have it's height of generation changed is the Bastion, which I moved up slightly for the Nether.
* For some reason, stopping flowers from generating also stops them from being generated with bonemeal, even though this isn't true in the nether...

### About the Flat Dimensions Versions:
* Due to the strange world-height flattening, I've partially edited the Biome Parameters to make some of the underground biomes (specifically the deep dark) generate close to how it normally would.
* It seems that Desert Temple's and Jungle Temple's generation is linked to sea-level. I had to make identical custom structures in order for them to generate.
* Nether Fossils are the same way, which is strange. I tried the custom structure approach with them, but it didn't work properly because they would generate in lava and stick out.

# FAQ
| Question       | Answer         |
| ------------- |:-------------:|
| "Why does X structure spawn in bedrock/below bedrock?"     | **It is unchangable using a Datapack** |
| "Will I die/can I build under the bedrock?"     | **You won't die, and you can build! The true bottom is still at y=-64.** |
|   "Why is the world at y=64?"   | **Some structures won't spawn below that y-level, like Mansions.**      |
| "Why don't geodes/spawners spawn in the Classic Superflat?" | **There is sadly not enough terrain for them to generate.**    |
| "Why does the End not generate as a perfect flat plane?"     | **End cities generate at y=64, the End Spawn Platform generates at y=50. Datapacks can't change this, so either no End Cities or spawn below the bedrock.**         |
|   "Are All Advancements possible on these?"   | **Yes! You should try to get them all ;). It can be quite the challenge on Superflat Classic, but the other versions are easier.**      |