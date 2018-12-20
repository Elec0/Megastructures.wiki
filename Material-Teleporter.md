# Material Teleporter

This block is how you actually get materials up into space. I'm not going to be creating dimensions for visible construction or anything (at least I don't have any plans for that right now) which means we need a virtual way of moving materials, and this block is that way.

The teleporter takes all items currently in it's inventory and moves them into space. It converts everything in it's inventory once per tick, which is why there are only 9 internal slots, because if you can move more materials than 9 slots per tick you can just make another teleporter. Or maybe I'll increase the internal storage in the future, we'll see.

The block teleports whatever you stick in it into the network and applies them to the currently required materials for whatever structure currently needs any materials.  
It doesn't just accept anything, though, it actively checks if the in-construction structures require the items/blocks that are being transmitted, and if it doesn't it doesn't accept them.  
This does mean that it is possible to fill up the block's 9 internal storage slots with items the structure doesn't need anymore. Currently this means that you either have to have one teleporter per material, or babysit it when each material completes.