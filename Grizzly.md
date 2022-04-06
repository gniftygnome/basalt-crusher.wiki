# Grizzly block

![grizzly](https://github.com/gniftygnome/basalt-crusher/blob/master/images/Grizzly_small.png)

The Grizzly is a mainstay of many types of mining operations.  It is a cheap and efficient way to separate material by size in the mine and at the quarry.  GRIZ brand grizzlies are the quick and dirty option to get a little sand out of your crushed gravel or to get back the gravel you accidentally mixed with your dirt (resulting in ~~Grassless~~ Coarse Dirt).

See also [industrial grizzlies](https://pitbullscreeners.com/pitbull-pb148-static-grizzly/).  Ours is smaller, with just one cubic meter required footprint!

## Operating the Grizzly

There are currently two ways to use your Grizzly:
1.  Place it directly below a Basalt Crusher.  The Grizzly will automatically extract and separate the gravel into 3/4 gravel and 1/4 sand.
2.  Feed the Grizzly with Coarse Dirt (via an Item Hopper, [Duct](https://github.com/gniftygnome/ductwork), or by hand) and it will undo the crafting of the Coarse Dirt, returning 1/2 Gravel and 1/2 Dirt.

## Why Can't I Just Put Gravel In?

The short answer is because then you could just re-feed the gravel until it was all sand and I don't want that.  The medium answer is because I have plans to provide a Gravel Mill which works a lot like the Basalt Crusher and actually crushes Gravel into Sand 1:1 but it will be more expensive and nobody would use it.  The long answer is crushed gravel comes in all sizes and sorting it by size will only give a little bit of sand so it's not very realistic to use a sorting tool like a Grizzly and magically get all sand ([see also](https://github.com/gniftygnome/basalt-crusher/wiki/Making-Gravel-and-Sand))...

## Input and Output

If placed below a Basalt Crusher, the Grizzly will acquire any Gravel produced by the Basalt Crusher and separate it into Gravel and Sand.  I may eventually find time to add support for rock crushers from other mods as well.

If feeding Coarse Dirt into the Grizzly, it goes in the top OR the front, which allows you to use a single Grizzly to serve both a Basalt Crusher and a separate feed of Coarse Dirt.  Gravel, which is caught above the screen, can be extracted from the front via a horizontal extractor such as a [Collector](https://github.com/gniftygnome/ductwork) OR from below using a plain old Minecraft Item Hopper.  The fine output (Sand or Dirt) can be extracted from the back, or again if you are limited to Item Hoppers, from below.

## Understanding the Grizzly's Inventory

The Grizzly keeps an internal stockpile of fractional blocks of each of its outputs, which allows it to process any block in its input at any time the corresponding outputs are available.  (If a corresponding output is full, the Grizzly will stop processing until it becomes available again.)  For example, one Gravel block of input will increment the Gravel stockpile by 0.75 and the Sand stockpile by 0.25.  When any stockpile exceeds 1.0 blocks as a result of processing a block, the stockpile is decremented by 1.0 blocks and 1 block is added to the appropriate output slot.  The stockpile levels are provided in the Grizzly's menu, indicated by damage bars.
