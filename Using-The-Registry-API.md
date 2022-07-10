## Blocks
Some of the most common things you need to register are blocks. To register a block you call `Scribe.registerBlock(identifier, block instance)`. This returns the block instance in case you would like to create a static variable to reference the block. However you may also call `Scribe.getBlock(identifier)` if you registered the block with Scribe.

You can register a block with an item by calling `registerBlockWithItem`. This sets the item's identifier to the same identifier of the block. If you would like a different identifier for the item you can run the `registerBlockWithItem` function but use 2 identifiers in the parameters instead of 1.

Block entities may be registered with `registerBlockEntity`.

## Particles
Registering a particle is very similar to a block. Just call `registerParticle`. However one difference is you will need to run `registerClientParticle` in the `onInitializeClient` entrypoint. This also returns the particle however you may call `Scribe.getParticle(identifier)` to get the particle.

## Entities
Registering entities is similar to registering particles. There is a method for the client `registerClientEntity` and a method for the server `registerEntity`. There is is also `registerSpawnEgg` for easily creating a spawn egg. **Make sure to register the spawn egg AFTER registering the entity.**