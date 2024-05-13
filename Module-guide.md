The Swarm codebase has gotten large enough to be quite intimidating at first glance (currently, as of May 2024, 28K SLOC across 224 modules).  This page contains a (work-in-progress) guide to help orient developers to the codebase.

To help with organization and enforce modularity, the codebase is first broken into a number of sublibraries

* [`swarm-util`](#swarm-util)
* `swarm-lang`
* `swarm-scenario`
* `swarm-engine`
* `swarm-doc`
* `swarm-tui`
* `swarm-web`

## `swarm-util`