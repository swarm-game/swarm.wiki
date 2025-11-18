The Swarm codebase has gotten large enough to be quite intimidating at first glance (currently, as of October 2025, 36K SLOC across 224 modules).  This page contains a (work-in-progress) guide to help orient developers to the codebase.

[This should probably be somehow incorporated into the code itself: this wiki page is likely to get quickly out of date.  For example, perhaps we could focus on making the built Haddock documentation into a useful way to navigate the codebase.  See https://github.com/swarm-game/swarm/issues/2657 .]

To help with organization and enforce modularity, the codebase is first broken into a number of sublibraries, listed below.  Click on a sublibrary to jump to the section outlining its contents.

* [`swarm-util`](#swarm-util): miscellaneous utilities
* [`swarm-lang`](#swarm-lang): parsing, typechecking, etc. for the Swarm language
* [`swarm-topography`](#swarm-topography): working with locations in 2D (sub-)worlds
* [`swarm-scenario`](#swarm-scenario): scenario/world descriptions, parsing, & processing
* [`swarm-engine`](#swarm-engine): game simulation
* [`swarm-doc`](#swarm-doc): generating documentation
* [`swarm-tui`](#swarm-tui): textual user interface
* [`swarm-web`](#swarm-web): web interface

## `swarm-util`

The [`swarm-util`](https://github.com/swarm-game/swarm/tree/main/src/swarm-util) sublibrary contains various miscellaneous utilities which are used throughout the Swarm codebase.

- [`Control.Carrier.Accum.FixedStrict`](https://github.com/swarm-game/swarm/blob/main/src/swarm-util/Control/Carrier/Accum/FixedStrict.hs): this is a vendored version of `Control.Carrier.Accum.Strict` from the [fused-effects](https://hackage.haskell.org/package/fused%2Deffects) library that works around a [bug](https://github.com/fused-effects/fused-effects/issues/449).
- [`Data.BoolExpr.Simplify`](https://github.com/swarm-game/swarm/blob/main/src/swarm-util/Data/BoolExpr/Simplify.hs): some additional functionality on top of the [`boolexpr`](https://hackage.haskell.org/package/boolexpr) library.
- [`Swarm.Failure`](https://github.com/swarm-game/swarm/blob/main/src/swarm-util/Swarm/Failure.hs): data type and utilities for representing system failures.
- [`Swarm.Pretty`](https://github.com/swarm-game/swarm/blob/main/src/swarm-util/Swarm/Pretty.hs): generic pretty-printing infrastructure.
- [`Swarm.ResourceLoading`](https://github.com/swarm-game/swarm/blob/main/src/swarm-util/Swarm/ResourceLoading.hs): infrastructure for locating and loading data files.
- [`Swarm.Util`](https://github.com/swarm-game/swarm/blob/main/src/swarm-util/Swarm/Util.hs): a collection of useful generic functions which are not specific to Swarm but not found elsewhere.
- [`Swarm.Util.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-util/Swarm/Util): various more specialized utilities.

## `swarm-lang`

The [`swarm-lang`](https://github.com/swarm-game/swarm/tree/main/src/swarm-lang/Swarm) library contains definitions and tools for working with the Swarm programming language.  Unless otherwise noted all module names listed below begin with `Swarm.Language`.

![graph](https://github.com/swarm-game/swarm/assets/533859/4787444e-cbe3-4c41-9555-529940bed7be)

- Syntax
  - [`Types`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Types.hs): Swarm language types and utilities for working with them.
  - [`Direction`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Direction.hs): directions (right, left; north, south; etc.)
  - [`Syntax`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Syntax.hs): the main module defining the abstract syntax of the Swarm language.
- Parsing
  - [`Parser`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Parser.hs): defines top-level function `readTerm` for parsing an expression of the Swarm language, returning an AST annotated with source locations and comments.
  - `Parser.*`: various components of the parser:
    - [`Util`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Parser/Util.hs): parsing utilities
    - [`Core`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Parser/Core.hs): core parser definitions + utilities
    - [`Lex`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Parser/Lex.hs): lexing/tokenizing
    - [`Record`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Parser/Record.hs): parsing records at both the type and term level
    - [`Type`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Parser/Type.hs): parsing Swarm language types
    - [`Term`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Parser/Term.hs): parsing Swarm language terms
    - [`Comment`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Parser/Comment.hs): re-inserting comments into the parsed AST
  - [`Key`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Key.hs): data type, parsing + pretty printing for keys (*i.e.* key presses). 
- Checking
  - [`Context`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Context.hs): mappings from variables to information about them (types, requirements, ...)
  - [`Module`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Module.hs): a module is a typechecked term together with a context of names defined in that term.
  - [`Capability`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Capability.hs): definition of capabilities needed to use certain commands or language features.
  - [`Requirement`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Requirement.hs): type and functions for dealing with *requirements*, *i.e.* what is needed to be able to build a robot executing a certain program.  Includes capabilities as well as inventory.
  - [`Typed`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Typed.hs): values packaged together with their type and requirements.
  - [`Typecheck`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Typecheck.hs): the main type checking + inference algorithm.
  - [unification](https://en.wikipedia.org/wiki/Unification_(computer_science)), i.e. solving equations between types:
    - [`Swarm.Effect.Unify`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Effect/Unify.hs): definition of a unification effect and some operations it supports.
    - [`Swarm.Effect.Unify.Common`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Effect/Unify/Common.hs): common definitions (mostly re: substitution) used in implementations of unification.
    - [`Swarm.Effect.Unify.Naive`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Effect/Unify/Naive.hs): a slow-but-obviously-correct implementation of unification.
    - [`Swarm.Effect.Unify.Fast`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Effect/Unify/Fast.hs): a faster implementation of unification.
- [`Elaborate`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Elaborate.hs): term elaboration that happens after type checking.
- [`Pipeline`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Pipeline.hs): the entire term processing pipeline: parse -> type check -> requirements analysis -> elaborate.
- [`Pretty`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Pretty.hs): pretty-printing for the Swarm language.
- [`Value`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/Value.hs): runtime values.
- [`LSP.*`](https://github.com/swarm-game/swarm/blob/main/src/swarm-lang/Swarm/Language/LSP.hs): implementation of the Language Server Protocol.

## `swarm-topography`

- [`Location`](https://github.com/swarm-game/swarm/blob/main/src/swarm-topography/Swarm/Game/Location.hs): Types and utilities for representing user-facing (x,y) locations and headings.
- [`Universe`](https://github.com/swarm-game/swarm/blob/main/src/swarm-topography/Swarm/Game/Universe.hs): Types and utilities for working with "universal locations", i.e. locations together with a particular "subworld".  Scenarios can have multiple "subworlds", each with its own independent 2D coordinate system.
- [`World.Coords`](https://github.com/swarm-game/swarm/blob/main/src/swarm-topography/Swarm/Game/World/Coords.hs): Types and utilities for working with internal *world coordinates*, which are stored in (row, column) order and used to internally address things like load tiles and view chunks.
- `Scenario.Topography.*`: code for defining and working with scenario topography, including structures and waypoints. 

## `swarm-scenario`

![graph](https://github.com/swarm-game/swarm/assets/533859/343ff007-4a5a-4faf-a31d-708aca9588a6)

This package has a lot of code for describing *scenarios*, including maps, entities, terrain, and robots.  Scenarios have lots of optional features, so there is a lot of stuff here.

First, some miscellaneous modules.

- [`Swarm.Constant`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Constant.hs): miscellaneous constants, *e.g.* URLs
- [`Swarm.Util.Content`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Util/Content.hs): utilities for extracting content (terrain and entities) from the world map.

All the rest of the modules live under the `Swarm.Game` namespace.

- Entities + terrain:
  - [`Display`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/Display.hs): A `Display` tracks information needed to render terrain and entities in a single cell.
  - [`Terrain`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/Terrain.hs): Each cell in the world has an inherent terrain type (rock, ice, grass, etc.).  This module has code for dealing with terrain: terrain types, terrain maps, and parsing + loading terrain data.
  - [`Entity`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/Entity.hs): An `Entity` represents an object that exists in the world.  Each entity has a way to be displayed, some metadata such as a name and description, some properties, and possibly an inventory of other entities.  This module also defines the `Inventory` type, since the two types are mutually recursive (an inventory contains entities, which can have inventories).
  - [`Device`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/Device.hs): A "device" is an entity that provides one or more capabilities.  This module defines types and utilities for keeping track of which entities provide which capability and vice versa.
  - [`Ingredients`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/Ingredients.hs), [`Recipe`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/Recipe.hs):  A recipe represents some kind of process for transforming some input entities into some output entities.
  - [`Land`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/Land.hs): Puts together terrain + entities.
- [`Cosmetic.*`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/Cosmetic.hs): describing the appearance of things: colors, attributes, `Display` records, and texels.
- [`State.Config`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/State/Config.hs): a record containing information needed when creating a new `GameState` at the start of a scenario.
- [`State.Landscape`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/State/Landscape.hs): all information about the world tracked during play: multiple parallel worlds, terrain, entities, structure recognizer automata, etc.
- Robots
  - [`Robot`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/Robot.hs): the main data type to represent robots.
  - [`Robot.Walk`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/Robot/Walk.hs): robot-specific exceptions to what can and cannot be walked on.
- World
  - [`World.DSL.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-scenario/Swarm/Game/World/DSL): Code to parse, typecheck, and interpret the world map description DSL.
  - [`World.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-scenario/Swarm/Game/World): Code to represent worlds as functions from coordinates to terrain + entities, to lookup and update information in worlds, and for loading + storing worlds by tiles.
- [`Achievement.Definitions`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/Achievement/Definitions.hs): types to represent achievements.
- Scenarios
  - [`Scenario`](https://github.com/swarm-game/swarm/blob/main/src/swarm-scenario/Swarm/Game/Scenario.hs): definition of `Scenario` record type + related types, and code for parsing + loading scenarios from disk.
  - [`Scenario.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-scenario/Swarm/Game/Scenario): various subrecords of the `Scenario` record type.

## `swarm-engine`

This package defines the runtime game simulation code.

- [`Swarm.Log`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Log.hs): log messages, for both robot logs and the system log.

All the rest of the modules live in the `Swarm.Game.*` namespace:

- [`Tick`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Tick.hs): type and utility functions for in-game tick counts
- [`Achievement.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-engine/Swarm/Game/Achievement): in-game achievements: types, descriptions, and serializing to/from disk.
- [`Popup`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Popup.hs): Popup notifications (for things like achievements, unlocked recipes or commands, etc.).
- [`Value`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Value.hs): Utilities for converting native Haskell values to corresponding `Swarm.Language.Value` values.
- [`Exception`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Exception.hs): Runtime swarm-language exceptions.
- [`CESK`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/CESK.hs): CESK machines which form the basis of the Swarm robot runtime system.
- [`Robot.Activity`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Robot/Activity.hs): tracking monitoring statistics (tick budget, step count, command histogram, etc.) for running robots.
- [`Robot.Concrete`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Robot/Concrete.hs): concrete, instantiated (as opposed to template) robots.
- [`ScenarioInfo`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/ScenarioInfo.hs): saving and loading info about scenarios (status, path, etc.) as well as recursively loading scenario collections.
- [`Scenario.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-engine/Swarm/Game/Scenario): various runtime scenario processing code: checking win conditions, scoring, tracking play status.
- [`State`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/State.hs): the `GameState` record which tracks all runtime game state.  A new `GameState` is created every time the player starts a new scenario.
  - [`State.Initialize`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/State/Initialize.hs): creating an initial `GameState` record when starting a scenario.
  - [`State.Redraw`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/State/Redraw.hs): Keeping track of which parts of the world view need to be redrawn.
  - [`State.Robot`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/State/Robot.hs): dealing with runtime sets of robots (active, inactive, waiting, etc.) + other related things.
  - [`State.Robots.Internal`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/State/Robots/Internal.hs): `GameState` subrecord storing all the robots, along with some lenses that break internal invariants.
  - [`State.Substate`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/State/Substate.hs): Various subrecords of `GameState`, split out into a separate module.
  - [`State.ViewCenter.Internal`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/State/ViewCenter/Internal.hs): The "view center" keeps track of what the user is viewing, i.e. where we should center the world viewport.
  - [`State.Runtime`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/State/Runtime.hs): The `RuntimeState` record is not part of the `GameState`, but stores non-UI-specific, persistent state (i.e. state that persists across multiple scenarios).
- [`Step`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Step.hs): this module is way too large, and contains code for stepping robot CESK machines along with a bunch of other related things.  Stepping the CESK machine is in turn broken down into a number of submodules:
  - [`Step.Const`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Step/Const.hs): the biggest submodule, which primarily contains a giant function (`execConst`) for interpreting all the built-in constants.
  - [`Step.Util.Command`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Step/Util/Command.hs): helper functions used in `Step.Const`. 
  - [`Step.Arithmetic`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Step/Arithmetic.hs): Interpreting comparison and arithmetic functions.
  - [`Step.Combustion`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Step/Combustion.hs): Interpreting the `ignite` command + creating system robots to carry out + spread combustion. 
  - [`Step.Flood`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Step/Flood.hs): Implementation of the `volume` command via flood fill.
  - [`Step.Path.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-engine/Swarm/Game/Step/Path): Implementation and utilities for the `path` command, which does pathfinding.
  - [`Step.Util`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Step/Util.hs): Other utilities.  Honestly not sure of the distinction between this module and `Step.Util.Command`.
  - [`Step.Validate`](https://github.com/swarm-game/swarm/blob/main/src/swarm-engine/Swarm/Game/Step/Validate.hs): Running scenarios to completion and checking for win conditions + errors.

## `swarm-doc`

This package defines code for generating external documentation, such as wiki pages / cheat sheets and editor configuration.  All modules live in the `Swarm.Doc.*` namespace.

- [`Command`](https://github.com/swarm-game/swarm/blob/main/src/swarm-doc/Swarm/Doc/Command.hs): Generate an abstract matrix of command attributes, for use in generating documentation.
- [`Keyword`](https://github.com/swarm-game/swarm/blob/main/src/swarm-doc/Swarm/Doc/Keyword.hs): Collect + generate information on keywords, to be used in generating documentation and testing.
- [`Pedagogy`](https://github.com/swarm-game/swarm/blob/main/src/swarm-doc/Swarm/Doc/Pedagogy.hs): Ensure the tutorials are pedagogically sound, in the sense of introducing commands before they are used.
- [`Schema.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-doc/Swarm/Doc/Schema): Processing JSON schema files for scenario format.
- [`Wiki.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-doc/Swarm/Doc/Wiki): Generating stuff for the Swarm wiki.
- [`Gen`](https://github.com/swarm-game/swarm/blob/main/src/swarm-doc/Swarm/Doc/Gen.hs): Main module for auto-generating various forms of documentation.

## `swarm-tui`

This package implements the textual user interface (TUI) for the game.  All modules live in the `Swarm.TUI.*` namespace.

- [`Border`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Border.hs): custom border drawing code that can place labels various places around the border.
- [`Panel`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Panel.hs): custom panel widgets for the UI.
- [`List`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/List.hs): custom list event handler that skips over separators.
- [`Model`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Model.hs): Application state for the `brick` UI.  Mostly data/record type definitions, with a few utility functions.  Also has a ton of submodules defining various pieces of the UI state.
    - [`Dialog.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-tui/Swarm/TUI/Model/Dialog): maintaining the state of specialized dialog windows such as the goal/objective list and the structures dialog.
    - [`Achievements`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Model/Achievements.hs): helper functions for granting and displaying achievements.
    - [`DebugOption`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Model/DebugOption.hs): available debugging flags
    - [`Event`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Model/Event.hs): abstract user-initiated events, i.e. actions that can be bound to keys.
    - [`KeyBindings`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Model/KeyBindings.hs): code for loading + displaying custom keybindings.
    - [`Menu`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Model/Menu.hs): types for representing menus in the UI.
    - [`Name`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Model/Name.hs): types used for brick widget names.
    - [`Repl`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Model/Repl.hs): types and utility functions for REPL state + REPL history.
    - [`StateUpdate`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Model/StateUpdate.hs): functions for creating + updating state records (e.g. initializing on new game, etc.)
    - [`ViewChunk`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Model/ViewChunk.hs): "view chunks", i.e. 2^k x 2^k sections of the world which are individually cached for world drawing.
    - [`WebCommand`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Model/WebCommand.hs): types to represent commands sent from web API handlers to the Controller, and responses.
    - [`UI.*`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Model/UI.hs): UI state which is independent of an active scenario (menu state, debug options, attributes, etc.)
- [`Controller`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Controller.hs): main entry point for handling UI events.
    - [`SaveScenario`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Controller/SaveScenario.hs): utility functions for saving scenario metadata (completion status, achievements, etc.)
    - [`UpdateUI`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Controller/UpdateUI.hs): logic for deciding what parts of the TUI to redraw each frame.
    - [`Util`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Controller/Util.hs): various shared utilities
    - [`EventHandlers.*`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/Controller/EventHandlers.hs): all rebindable UI events + their handling code
- [`Editor.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-tui/Swarm/TUI/Editor): world editor.
- [`Inventory.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-tui/Swarm/TUI/Inventory): inventory sorting.
- [`Launch.*`](https://github.com/swarm-game/swarm/tree/main/src/swarm-tui/Swarm/TUI/Launch): Scenario launch dialog.
- [`View.*`](https://github.com/swarm-game/swarm/blob/main/src/swarm-tui/Swarm/TUI/View.hs): drawing the TUI. 

## `swarm-web`

This package implements the Swarm web service, which can serve various static information about a running game.