*Note: This documentation is done in alphabetical ordering of the occurrence of files/folders in each separate Data Pack.*   
*It is recommended to use VSCode or some other IDE to follow along.*

# Superflat Dimensions

#### In the "flattened_dimensions" namespace.  
### structures
 - ```buried_treasure_replica.nbt```
   - A Replica of the Buried Treasure Structure made with the Jigsaw format. This allows for custom placement of this structure. By default, it would not spawn.
### tags/blocks
 - ```every_block_except_barrier_and_endstone.json```
   - A tag literally consisting of what the name implies. Used for the "cannot_replace" field for the ```barrier_remover.json``` configured_feature in this namespace.
### tags/worldgen/biome/has_structure
- ```ruined_portal_standard.json```
   - Removes "minecraft:dark_forest" from the possible locations where the generic overworld ruined portal can generate. This is due to how the data pack needed to adjust terrain for mansions to spawn in dark forest biomes.

### configured_feature
 - ```barrier_remover.json```
   - A feature that uses the geode preset (as demonstrated by Apollo in [this post](https://www.planetminecraft.com/data-pack/the-depths-tech-demo/)). It is set-up to only replace barriers and end_stone with air. 

# Superflat Dimensions II


# Flat Dimensions


# Flat Dimensions with Caves