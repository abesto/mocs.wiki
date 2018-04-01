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

Since these verbs are all defined in soft code, the parser needs to be configurable
at runtime. Since parsing, as established before, doesn't read the game world,
verbs also need to be global. They might have different results depending on the
state of the game world, but a given player command must always translate to the
same intent in the parser layer (given the same registered verbs, of course).

## Possible implementation

Two layers.

Layer one: transcribe a player command into some canonical representation of
the command. For example `n` would become `go north`, while `get sword` would become
`take sword`. `give lantern elf` might become `give the lantern to the elf`, or it
might be a parsing error. To define these translations, we'll need to expose a new
hard coded command `translate`.

```
> translate "n" to "go north"
OK
> translate "get :word:" to "take {1}"
OK
> translate "give (the|a|an)? :words:object: to :words:recipient:" to "give :object: to :recipient:"
OK
```

The specific syntax doesn't matter for the purposes of this discussion.

Like any parser, we'll run into problems when patterns overlap. For example,
one might define the verb `get dressed`, which would then make the command
`get dressed` ambiguous. Did the user mean to execute the `take` verb on the
`dressed` item, or did they mean to execute the `get dressed` action? There are
several approaches to address this:

 1. Disallow rules that match the same inputs. This requires deep introspection of
    the matching rules: the enforcing code would need to generate `dressed` into the
    argument of `get` to realize there's the possibility of an overlap. Or at least
    to run each pattern against all the other patterns, with an intersection of
    matching inputs for overlapping placeholders.
 1. Set up a priority order between matching rules. The first matching rule wins.
    By default, a newly created rule is inserted into the priority order based on
    the length of the string used to define the matching rule, which is a good
    approximation for the specificity of the matching rule. The more specific a rule,
    the higher its priority. Players should also have a way to override the order of
    matching rules.
 1. If one interpretation (one way of parsing) a command results in an invalid command
    (like `get dressed` when there isn't an object `dressed` in the same location as
    the player), try the next interpretation. This fallback logic doesn't need to be
    implemented inside the parser; it's sufficient for the parser to emit all possible
    ways of parsing a command. The previous point provides a good way to define the
    order of the emitted interpretations.

Layer two: parse the canonical command into an intent.

```
> define     new   verb "give :words: to :words:"
OK
> give the lantern to elf
```

The parser needs to be smart enough to recognize that many spaces are the same as one space.

The last command (`give lantern to elf`) would now first be translated to `give lantern to elf`,
which would then be parsed into `{'pattern': 'give :words: to :words:', 'args': ['lantern', 'elf']}`.
Since there are no other matching rules defined that would match this command, this is the
only output of the parser.

On the other hand:

```
> define verb "get dressed"
OK
> define verb "get :words:"
```

Would output two interpretations:

```json
[{"pattern": "get dressed"},
 {"pattern": "get :words:", "args": ["dressed"]}]
```

This lets us refine option two for addressing overlapping matching rules: it's
not enough to compare the string representations of rules. We should also notice
placeholders, and prefer non-placeholder strings to placeholder strings. An easy
implementation of this is to pretend the length of any capture group is the shortest
it can be. If that's hard to implement, let's just pretend the length of any capture
group is one.

There's a trade-off here between complexity of the rule priority generator and
the expressive power of the command pattern syntax. If the command pattern syntax
has access to the full power of regular expressions, then the priority generator
needs to be able to generate strings matching the pattern. Further, it needs to
generate the _shortest_ sub-string for capturing groups, and the _longest_
sub-string for non-capturing groups, unless that would be infinite, in which
case I give up.

Alternately, we might limit the power of the command pattern syntax to predefined
placeholder patterns, and require players to implement alternatives with `translate`
directives as opposed to the `|` and `?` regex constructs. This is likely preferable
also to keep the individual patterns simple to write and understand.

## Alternative implementation

The translation layer needs to handle (break) loops between translation rules. If this
turns out to be too complex, it may be better to instead work with a wholly
different model: to define many possible alternatives when defining a verb. This provides
slightly less flexibility, but pays with increased clarity.

