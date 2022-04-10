# Gravel Mill block

![gravel_mill](https://github.com/gniftygnome/basalt-crusher/blob/master/images/Gravel_Mill_small.png)

When it comes to getting the job done, if the job involves Sand, the Gravel Mill is your BFF.  The Gravel Mill is a rod mill designed to efficiently reduce gravel into sand.  While the Grizzly can separate a bit of sand from your Basalt Crusher's output, the slightly more expensive (yet priced to sell!) Gravel Mill can make 100% Sand out of Gravel from any source.

See also [facts about rod mills](http://www.mine-engineer.com/mining/rodmill.htm).

## Input and Output

Modern rod mills accept coarse material at one end and produce fine material at the other.  Replacement rods may be input at either end depending on the design of the mill.  The system thus described is a bit complex for Minecraft item movement, so we have simplified it a bit.

Rods for our Gravel Mill, in the form of a complete set called a Mill Rod Charge, are (somehow, magically) inserted from above the mill.  Gravel is inserted at the front face of the mill (the one with a door which prevents sand from spilling out during milling).  Sand produced by the mill can be removed from the back face of the mill.

For convenience (and because it is essentially how real rod mills work), the mill will automatically "spill" its Sand output into any inventory placed directly behind the mill.  This includes [Ducts](https://github.com/gniftygnome/ductwork), of course.

## What about the Water?

Most such mills outside of Minecraft require a steady supply of water for milling and washing.  This is challenging to implement in Vanilla, and doesn't really fit the aesthetic anyway.  I may consider implementing an optional water requirement for tech mods eventually.
