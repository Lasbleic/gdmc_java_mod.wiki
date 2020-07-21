The function setBlock place a block at given coordinates.

### Parameters

**world:**   The Minecraft world, where the block will be set. Can be found as an argument of the `buildSettlement` method.

**block:**   The block that will be placed. For a list of all blocks in Minecraft, you can inspect the `Blocks` class, which contains static variables corresponding to every block.

**x, y, z:** The coordinates where the block will be placed

**Pair<IProperty<T>, T>:** Optionnal arg : you can specify from 0 to infinite number of Pair Property-Value, to modify the state of the block. To declare a Pair, just use `new Pair<>(Property, Value)`. For a list of all properties, you can inspect the `BlockStateProperties` class, which contains static variables for every property.

### Return

Return 1 if it is a success, else 0.

### Example

To set an acacia slab, which is on the top half of the block, at 0, 0, at height 128, you can call:
```Java
UtilityFunctions.setBlock(
    world, 
    Blocks.ACACIA_SLAB, 
    0, 
    128, 
    0, 
    new Pair<>(BlockStateProperties.SLAB_TYPE, SlabType.TOP));
```
