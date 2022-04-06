
# Automating the Basalt Crusher with an attached Grizzly

The system can be fully automated, which consists of the following parts:
* Depositing Basalt into the top of the Basalt Crusher.
* Depositing Jaw Liners into the side of the Basalt Crusher.
* Removing Gravel from the front or bottom of the Grizzly.
* Removing Sand from the back or bottom of the Grizzly.

## Automating with Hoppers

This is an Item Hopper implementation.  Hoppers cannot pull items horizontally, so the bottom Hopper will receive a mixture of Gravel (separated from the Grizzly's inputs), Sand (from the Basalt Crusher's Gravel output), and Dirt (from any Coarse Dirt deposited directly into the Grizzly).  This is a simple and flexible set-up.

![hopper_version](https://github.com/gniftygnome/basalt-crusher/blob/master/images/Crusher_and_Grizzly_hoppers.png)

# Automating with Ductwork blocks

This implementation uses my [Ductwork](https://github.com/gniftygnome/ductwork) mod to extract horizontally from the Grizzly, allowing us to receive sorted items.  This is very suitable for tiling to achieve operation at scale without needing to sort the outputs.  However, in this design there is no provision for processing Coarse Dirt.

![hopper_version](https://github.com/gniftygnome/basalt-crusher/blob/master/images/Crusher_and_Grizzly_ductwork.png)
