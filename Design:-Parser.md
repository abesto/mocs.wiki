# Parser for user commands

This component will implement the logic that turns strings input by players into
structured actions. Those actions will then be passed to the game engine for
execution.

To decide what kind of parser we need and how to construct it, let's start by
listing some representative user commands we'll want to handle. Let's assume
upper-case / lower-case doesn't matter.

```
# Interacting with the entity / component framework
## Create a new component type
create component type "entity-references"
create a new component type "entity-references"
create new component type "entity-references"
create new component type named "entity-references"

## Add a property to a component type
add property "references" of type "entity-references" to component type entity-references
create new property "references" of type "entity-references" on entity-references
new property "references" of type "entity-references" on entity-references

## Define behavior, attach behavior to component / component type
```

These examples are pretty straight-forward in that they're hard-coded once, and
never change. The language here is not too complex, with some variations and
optional words here and there. When handling behaviors, we may want to do a
syntax check of the DSL, but other than that it's probably good enough to just
store the code as a string. Speaking of which, we'll probably want to provide
some useful editor for the DSL on most clients.

Everything else needs to be implemented in soft code.

```
pick up sword
wield sword
attack ogre # needs to infer "with sword"
north
look
inventory
look at ogre
examine orc
wait # probably no-op
give lantern to elf
```

It appears most commands have some kind of context, some kind of slots that need
to be automatically filled, like:

 * the player character
 * wielded weapon
 * current location of the player character

Filling those slots requires inspecting the game state (ie. running soft code).
That's part of the game engine. Our job at this stage is just to extract
information like this:

```
take sword -> {'verb': 'take', 'args': ['sword']}
pick up sword -> {'verb': 'take', 'args': ['sword']}
attack ogre -> {'verb': 'attack', 'args': ['ogre']}
give lantern to elf -> {'verb': 'give to', 'args': ['lantern', 'elf']}
north -> {'verb': 'go', 'args': ['north']}
```

`give lantern to elf` is an example that shows that arguments may be "in
between" parts of the verb, so we're looking at chatbot-style regexes at the
least, as opposed to simple "function arg0 arg1" structures.

`pick up sword` shows that we'll need a notion of aliases.

`north` shows that sometimes the verb is implicit. This can be implemented as a
generalization of aliases.
