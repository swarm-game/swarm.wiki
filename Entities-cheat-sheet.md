Ideally, this page could be auto-generated; see https://github.com/swarm-game/swarm/issues/344 .

# Entities

This is a quick-overview table of entities - **click the [name](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#tree) for detailed description**.

*) As a note, most entities have the Portable property, so we show it in a separate column.

| ? |Name|Capabilities|Properties*|Portable|
|:-:|----|------------|-----------|:------:|
|`T`|[tree](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#tree)| | Growable | :heavy_check_mark: |
|`y`|[branch](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#branch)| | | :heavy_check_mark: |
|`l`|[log](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#log)| | | :heavy_check_mark: |
|`l`|[logger](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#logger)|Log| |:heavy_check_mark: |
|`w`|[board](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#board)| | |:heavy_check_mark: |
|`π`|[workbench](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#workbench)|Make| |:heavy_check_mark: |
|`o`|[rock](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#rock)| |  |:heavy_check_mark: |
|`@`|[boulder](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#boulder)| | Unwalkable | :negative_squared_cross_mark:  |
|`A`|[mountain](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#mountain)| |  Unwalkable | :negative_squared_cross_mark: |
|`C`|[copper ore](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#copper-ore)| | |:heavy_check_mark: |
| `\|` |[copper wire](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#copper-wire)| | |:heavy_check_mark: |
|`8`|[strange loop](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#strange-loop)| Recursion | |:heavy_check_mark: |
|`I`|[copper pipe](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#copper-pipe)| | |:heavy_check_mark: |
|`#`|[furnace](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#furnace)| | | :heavy_check_mark: |
|`M`|[motor](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#motor)| | | :heavy_check_mark: |
|`*`|[flower](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#flower)| | Growable | :heavy_check_mark: |
|`λ`|[lambda](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#lambda)| Lambda |  Growable | :heavy_check_mark: |
|`C`|[curry](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#curry)| | |:heavy_check_mark: |
|` `|[water](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#water)| | Growable, Liquid |:heavy_check_mark: |
|`~`|[wavy water](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#wavy-water)| | Growable, Liquid |:heavy_check_mark: |
|`B`|[boat](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#boat)| Float | |:heavy_check_mark: |
|`0`|[bit (0)](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#bit-0)| | Growable |:heavy_check_mark: |
|`1`|[bit (1)](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#bit-1)| | Growable |:heavy_check_mark: |
|`!`|[drill bit](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#drill-bit)| | |:heavy_check_mark: |
|`□`|[box](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#box)| | |:heavy_check_mark: |
|`*`|[gear](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#gear)| | |:heavy_check_mark: |
|`C`|[counter](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#counter)| | |:heavy_check_mark: |
|`L`|[Linux](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#linux)| | |:heavy_check_mark: |
|`%`|[treads](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#treads)| Move, Turn | |:heavy_check_mark: |
|`<`|[grabber](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#grabber)| Grab, Give, Place, Install | |:heavy_check_mark: |
|`#`|[solar panel](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#solar-panel)| | |:heavy_check_mark: |
|`!`|[drill](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#drill)| | |:heavy_check_mark: |
|`3`|[3D printer](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#3d-printer)| Build | |:heavy_check_mark: |
|`D`|[dictionary](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#dictionary)| Env | |:heavy_check_mark: |
|`y`|[branch predictor](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#branch-predictor)| Cond | |:heavy_check_mark: |
|`*`|[detonator](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#detonator)| Selfdestruct | |:heavy_check_mark: |
|`O`|[life support system](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#life-support-system)| | |:heavy_check_mark: |
|`$`|[scanner](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet#scanner)| Scan, Sensefront | |:heavy_check_mark: |

## tree

  - Char: `T`
  - Properties: Portable, Growable
  - Capabilities: None

A tall, living entity made of a tough cellular material called "wood". They regrow after being harvested and are an important raw ingredient used in making a many different devices.

## branch

  - Char: `y`
  - Properties: Portable
  - Capabilities: None

A branch cut from a tree. It's as if the tree had to make a decision and was exploring two options.

## log

  - Char: `l`
  - Properties: Portable
  - Capabilities: None

A wooden log, obtained by harvesting a tree and cutting off its branches.

## logger

  - Char: `l`
  - Properties: Portable
  - Capabilities: Log

A logger, capable of storing errors, exceptions and output from the `log` command.

## board

  - Char: `w`
  - Properties: Portable
  - Capabilities: None

A wooden board.

## workbench

  - Char: `π`
  - Properties: Portable
  - Capabilities: Make

A plain wooden workbench, providing space for you to make other things using the `make` command.

Example:

```
make "log"
```

## rock

  - Char: `o`
  - Properties: Portable
  - Capabilities: None

A small rock.

## boulder

  - Char: `@`
  - Properties: Unwalkable
  - Capabilities: None

A rock.

## mountain

  - Char: `A`
  - Properties: Unwalkable
  - Capabilities: None

A mountain.

## copper ore

  - Char: `C`
  - Properties: Portable
  - Capabilities: None

Raw copper ore. It is extremely useful for making wires, pipes, and other metal things. Often, in locations where copper can be found on the surface, additional copper can be found by drilling beneath the surface.

## copper wire

  - Char: `|`
  - Properties: Portable
  - Capabilities: None

Copper wire is very good at conducting electricity and useful for making various types of circuits and machines.

## strange loop

  - Char: `8`
  - Properties: Portable
  - Capabilities: Recursion

Two copper wires twisted together in a strange shape that loops back on itself. It must be useful for something...

## copper pipe

  - Char: `I`
  - Properties: Portable
  - Capabilities: None

A pipe made out of a thin sheet of copper. Great for transmitting water or steam.

## furnace

  - Char: `#`
  - Properties: Portable
  - Capabilities: None

A furnace can be used to turn metal ore into various useful products.

## motor

  - Char: `M`
  - Properties: Portable
  - Capabilities: None

A motor is useful for making devices that can turn when electric current is applied.

## flower

  - Char: `*`
  - Properties: Portable, Growable
  - Capabilities: None

A flower.

## lambda

  - Char: `λ`
  - Properties: Portable, Growable
  - Capabilities: Lambda

A wild lambda. They are somewhat rare, but regrow when picked. Lambdas are delicious when cooked into curry.

Lambdas can also be used to create functions. For example,

```
def thrice : cmd () -> cmd () = \c. c;c;c end
```

defines the function `thrice` which repeats a command three times.

## curry

  - Char: `C`
  - Properties: Portable
  - Capabilities: None

Delicious curry cooked from wild lambdas.

## water

  - Char: ` `
  - Properties: Portable, Growable, Liquid
  - Capabilities: None

Water.

## wavy water

  - Char: `~`
  - Properties: Portable, Growable, Liquid
  - Capabilities: None

A wavy section of water.

## boat

  - Char: `B`
  - Properties: Portable
  - Capabilities: Float

A robot with a boat installed can float on top of water without drowning\!

Note: most devices are automatically installed on robots that will require them; but since floating is not associated with any particular command, a boat must be manually installed on any robot that will need it.

## bit (0)

  - Char: `0`
  - Properties: Portable, Growable
  - Capabilities: None

A bit.

## bit (1)

  - Char: `1`
  - Properties: Portable, Growable
  - Capabilities: None

A bit.

## drill bit

  - Char: `!`
  - Properties: Portable
  - Capabilities: None

A drill bit is an important component of a drill.

## box

  - Char: `□`
  - Properties: Portable
  - Capabilities: None

A wooden box. It can hold things.

## gear

  - Char: `*`
  - Properties: Portable
  - Capabilities: None

A wooden gear.

## counter

  - Char: `C`
  - Properties: Portable
  - Capabilities: None

An 8-bit counter.

## Linux

  - Char: `L`
  - Properties: Portable
  - Capabilities: None

A copy of the Linux operating system.

## treads

  - Char: `%`
  - Properties: Portable
  - Capabilities: Move, Turn

Installing treads on a robot allows it to move (via the `move` command) and turn (via the `turn` command).

Example:

```
move; turn left; move; turn north
```

## grabber

  - Char: `<`
  - Properties: Portable
  - Capabilities: Grab, Give, Place, Install

A grabber arm allows a robot to manipulate items via the `grab`, `place`, `give`, and `install` commands.

The `grab` command takes no arguments; it simply grabs whatever is available, and also returns the name of the grabbed thing as a string. It raises an exception if run in a cell that does not contain an item.

The `place` command takes one argument, the name of the item to place. The item is removed from the robot's inventory and placed in the robot's current cell (which must be empty). Raises an exception if the operation fails.

The `give` command takes two arguments: the name of the robot to give an item to (which can be at most 1 cell away), and the name of the item to give. Raises an exception if the operation fails.

The `install` command takes two arguments: the name of the robot on which to install a device (which can be at most 1 cell away), and the name of the device to install.

## solar panel

  - Char: `#`
  - Properties: Portable
  - Capabilities: None

An extremely efficient solar panel, capable of generating sufficient power from ambient starlight alone. A robot powered by one of these can operate any time, including on cloudy days and at night.

## drill

  - Char: `!`
  - Properties: Portable
  - Capabilities: None

A drill allows robots to drill through rocks and mountains.

## 3D printer

  - Char: `3`
  - Properties: Portable
  - Capabilities: Build

A 3D printer gives you the capability of printing more robots\! You can access the 3D printer via the `build` command.

Example:

```
build "fred" {move; grab; turn back; move; give "base" "tree"}
```

builds a robot named "fred" to get the tree on the cell to the east (if there is one) and bring it back to you. Note that if there is already a robot named "fred", the new robot will be given a similar but unique name. The `build` command always returns the name of the newly constructed robot. For example,

```
name <- build "fred" {move}; view name
```

builds a robot and then views it (no matter what it ends up being named).

## dictionary

  - Char: `D`
  - Properties: Portable
  - Capabilities: Env

A dictionary allows a robot to remember definitions and reuse them later. You can access this ability with either a `def` command, which creates a name for an expression or command that is available from then on, or with a `let` expression, which names an expression or command locally within another expression.

```
def m2 : cmd () = move; move end
```

```
let x : int = 3 in x^2 + 2*x + 1
```

The type annotations in `def` and `let` are optional.

## branch predictor

  - Char: `y`
  - Properties: Portable
  - Capabilities: Cond

A branch predictor is a device which allows a robot to interpret conditional expressions. The syntax for a conditional expression is `if` followed by three arguments: a boolean test and then two expressions of the same type.

Example:

```
if (x > 3) move {turn west; move}
```

## detonator

  - Char: `*`
  - Properties: Portable
  - Capabilities: Selfdestruct

An explosive device which can be used to self-destruct, via the `selfdestruct` command. Immediately vaporizes the robot and any inventory it is carrying. Can be useful, say, if you are sending out some exploratory robots and don't want them cluttering up the world once they are done.

## life support system

  - Char: `O`
  - Properties: Portable
  - Capabilities: None

A state-of-the-art life support system which maintains the particular temperature and mixture of gases you need to survive. It uses a sophisticated recirculating system and can run pretty much indefinitely. Unfortunately, the atmosphere outside is severly toxic (why do the inhabitants of this planet need so much nitrogen\!?), so you'll have to stay inside for now.

## scanner

  - Char: `$`
  - Properties: Portable
  - Capabilities: Scan, Sensefront

With a scanner device, robots can use the `scan` command to learn about their surroundings. Simply give `scan` a direction in which to scan, and information about the scanned item (if any) will be added to the robot's inventory.

A scanner also enables the `blocked` command, which returns a boolean value indicating whether the robot's path is blocked (i.e. whether executing a `move` command would fail).

Finally, robots can use the `upload` command to copy their accumulated knowledge to another nearby robot; for example, `upload "base"`.
