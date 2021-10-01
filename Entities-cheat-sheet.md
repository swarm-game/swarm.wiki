| `?` | Name | Capabilities | Short description |
|-----|------|--------------|-------------------|
| `*` | [`detonator`](https://github.com/byorgey/swarm/wiki/Entities-cheat-sheet/_edit#detonator) | `selfdestruct` | Installed in built robots by default. |

# Entities

## detonator
- char: `*`
- properties: portable
- capabilities: selfdestruct

An explosive device that can be used to self-destruct, via the
`selfdestruct` command.  Immediately vaporizes the robot and any
inventory it is carrying.

Can be useful, say, if you are sending out some exploratory robots
and don't want them cluttering up the world once they are done.
