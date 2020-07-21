The function setBlock place a block at given coordinates.

### Parameters

**world:**   The Minecraft world, where the block will be set. Can be found as an argument of the `buildSettlement` method.

**block:**   The block that will be placed. For a list of all blocks in Minecraft, you can inspect the `Blocks` class, which contains static variables corresponding to every block.

**x, y, z:** The coordinates where the block will be placed

**Pair<IProperty<T>, T>:** _(Optionnal/Multiple)_ you can specify from 0 to infinite number of Pair Property-Value, to modify the state of the block. To declare a Pair, just use `new Pair<>(Property, Value)`. If you run into an error in the declaration, Value is probably of a wrong type. For a list of all properties, you can inspect the `BlockStateProperties` class, which contains static variables for every property, and which define its appropriate type.

### Return

Return 1 if it is a success, else 0.

### Example

To set a block of stone, at 0, 0, at height 64, you can call:
`UtilityFunctions.setBlock(world, Blocks.STONE, 0, 64, 0);`

To set an acacia slab, which is on the top half of the block and contains water, at 0, 0, at height 128, you can call:
```Java
UtilityFunctions.setBlock(
    world, 
    Blocks.ACACIA_SLAB, 
    0, 
    128, 
    0, 
    new Pair<>(BlockStateProperties.SLAB_TYPE, SlabType.TOP),
    new Pair<>(BlockStateProperties.WATERLOGGED, true));
```
