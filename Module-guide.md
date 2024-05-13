The Swarm codebase has gotten large enough to be quite intimidating at first glance (currently, as of May 2024, 28K SLOC across 224 modules).  This page contains a (work-in-progress) guide to help orient developers to the codebase.

To help with organization and enforce modularity, the codebase is first broken into a number of sublibraries, listed below.  Click on a sublibrary to jump to the section outlining its contents.

* [`swarm-util`](#swarm-util): miscellaneous utilities
* [`swarm-lang`](#swarm-lang): parsing, typechecking, etc. for the Swarm language
* [`swarm-scenario`](#swarm-scenario): scenario descriptions, parsing, & processing
* [`swarm-engine`](#swarm-engine): game simulation
* [`swarm-doc`](#swarm-doc): generating documentation
* [`swarm-tui`](#swarm-tui): textual user interface
* [`swarm-web`](#swarm-web): web interface

## `swarm-util`

The [`swarm-util`](https://github.com/swarm-game/swarm/tree/main/src/swarm-util) sublibrary contains various miscellaneous utilities which are used throughout the Swarm codebase.

- [`Control.Carrier.Accum.FixedStrict`](https://github.com/swarm-game/swarm/blob/main/src/swarm-util/Control/Carrier/Accum/FixedStrict.hs): this is a vendored version of `Control.Carrier.Accum.Strict` from the [fused-effects](https://hackage.haskell.org/package/fused%2Deffects) library that works around a [bug](https://github.com/fused-effects/fused-effects/issues/449).
- [`Data.BoolExpr.Simplify`](https://github.com/swarm-game/swarm/blob/main/src/swarm-util/Data/BoolExpr/Simplify.hs): some additional functionality on top of the [`boolexpr`](https://hackage.haskell.org/package/boolexpr) library.
- [`Swarm.Util`](https://github.com/swarm-game/swarm/blob/main/src/swarm-util/Swarm/Util.hs): a collection of useful generic functions which are not specific to Swarm but not found elsewhere.
- [`Swarm.Util.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-util/Swarm/Util): various more specialized utilities. 

## `swarm-lang`

## `swarm-scenario`

## `swarm-engine`

## `swarm-doc`

## `swarm-tui`

## `swarm-web`