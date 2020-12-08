"Fluid Pipe" , available in 1.14.4 or newer minecraft version, is a block to transfer fluids from a fluid handler to another handler. Fluid handler is something which has ability to receive or push fluids, like a tank. Pipes enable you to move fluids automatically from tank to machine that consumes fluid.

"Item Pipe" is available in 1.15.2 or newer version. It transfers items from/to some storages(Chest, Item Handler, Minecart with Chest, Minecart with Hopper). It takes time(some secends) to pull items first, but the speed will go up. It transfers 16 items at one operation.

## 4 Connection Types
For each pipe and each direction, pipe has connection state. `Not Connected`, `Connected`, `Input`, `Output`.
![connection](https://raw.githubusercontent.com/wiki/Kotori316/FluidTank/pipe/connection.png)
You can change connection state by right click with items (this means state won't change if you hold blocks).

## Basic Usage

See picture below. There are 2 tanks (connections) , a tank filled with water and empty tank.
![f1](https://raw.githubusercontent.com/wiki/Kotori316/FluidTank/pipe/f1.png)

Let's move water from left tank to right one. Place pipes to make a path. If block can accept 4000 mB of water, the pipe state is changed to `Output`, as pipe next to wood tank shows.
![f2](https://raw.githubusercontent.com/wiki/Kotori316/FluidTank/pipe/f2.png)

Change pipe state to pull water from tank. Just right click pipe.
![f3](https://raw.githubusercontent.com/wiki/Kotori316/FluidTank/pipe/f3.png)
Then fluid is moved to other tank.

## Another Example

See picture below. You find many tanks filled with water and want to move them to one tank.
![g1](https://raw.githubusercontent.com/wiki/Kotori316/FluidTank/pipe/g1.png)

Place "Chest As Tank", which enable you to treat chest as a tank, and destination tank.
![g2](https://raw.githubusercontent.com/wiki/Kotori316/FluidTank/pipe/g2.png)

Make fluid path. 
![g3](https://raw.githubusercontent.com/wiki/Kotori316/FluidTank/pipe/g3.png)

Change pipe state to `Input`.
![g4](https://raw.githubusercontent.com/wiki/Kotori316/FluidTank/pipe/g4.png)

Done!
![g5](https://raw.githubusercontent.com/wiki/Kotori316/FluidTank/pipe/g5.png)

## Change color(from 1.16.4)
You can change color of pipes with **Dyes** or dyed Leather Armor(see [this](https://minecraft.gamepedia.com/Dye#Dyeing_armor) to detail of dyeing). Just right click with Dyes to change pipe color. The item will not be consumed and the pipe connection will not change. The default color is white.

Different color pipes are not connected automatically(when placed into the world) unless you connect manualy.

## Config Options
* `enablePipeRainbowRenderer` (default=false) set true to enable rainbow rendering of pipe.
* `pipeColor` (default=-1) This entry works when `enablePipeRainbowRenderer` is false. Set color in decimal format. Pick color on [this site](https://www.google.com/search?q=hex+color) and **add `FFFFFFFFFF` as prefix**, then convert to dec from hex.  
  Example. Color `0f21a8`(blue) should be added `FFFFFFFFFF`, then convert `FFFFFFFFFF0f21a8` to dec and result is `-15785560`.
  This entry sets the default color(the initial state when placed into world) of pipes.
