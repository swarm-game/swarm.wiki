
See [DESIGN](https://github.com/swarm-game/swarm/blob/main/DESIGN.md) for official guiding principles.

Below are some unofficial musings:

## Getting stuck / restarting

"Getting stuck" should be normalized as a possibility in the game, especially since we have a dedicated button to restart the scenario. Unlike some other games where it might be quite frustrating to "lose progress" involving feats of precise manual timing, our progress is stored in code and can be recalled from the REPL history[^1].

## Progression

"Classic" mode is the "canonical" way to play Swarm.

In Classic mode there should always be the "carrot" of the next progression step in the game to motivate completion of the current game phase.
E.g. why grow a farm? So you have resources go out and explore cities.

### Exponential vs. linear progression

In part due to technical limitations, the goal in Classic mode will not necessarily be to harvest ever-more resources or satisfy some [paper-clip maximization function](https://www.lesswrong.com/tag/paperclip-maximizer).

Rather, progress may look more like a Queen Bee moving on from her old hive to stake out a new one.

## Compensating for low spatial resolution 

The [pseudo-graphics](https://en.wikipedia.org/wiki/Semigraphics) of the [TUI](https://en.wikipedia.org/wiki/Text-based_user_interface) have an appealing aesthetic to many. It also serves as a [liberating constraint](https://wiki.c2.com/?LiberatingConstraint) in the game design.

However, it does make some things harder/less appealing. There are a few ways that we could compensate for the confining nature of the TUI:
### Temporal dimension
Movement and animation (generally, dynamism) can be Swarm's strength that makes up for graphical shortcomings.

### Spatial scale
The resolution may be low, but the scale of maps could be made very large.

### Color/styling

Getting the most out of terminal color capabilities can spice up the world view.

### Multimedia

We may consider adding support for sound effects. This, however, should probably be opt-in and not necessary to play the game.
A possibility that aligns with the TUI aesthetic is simple support for the [terminal bell](https://en.wikipedia.org/wiki/Bell_character).

[^1]: See [discussion](https://github.com/swarm-game/swarm/issues/883#issuecomment-1339929259).