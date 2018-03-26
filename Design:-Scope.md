# Goal

MOCS: Multiplayer Online Collaborative Sandbox is planned to be a real-time
text-based game in the vein of MUDs and MUSHes, with the twist that the most
possible logic is implemented as objects accessible and mutable by the players –
indeed, created by the users. The core idea: implement an ECS
(Entity-Component-System) framework with the entities and components directly
exposed to players via commands. Allow players to attach scripts to
components, and we have a playground where players both implement and play the
game at the same time.

## High-level Architecture

* Game engine
  * Parser for player input
  * ECS framework
  * State storage for persistence
  * Event system to implement real-time operation
* Authentication. ACLs?

As in previous systems with user-generated content, let's distinguish
“hard-code” (features and rules implemented in the game engine), and “soft-code”
(features and rules implemented by players inside the game).

## Case Study: Prefabs

Prefabs are an example for a component that should be implemented in soft-code
to prove the flexibility of the system, but should be provided out of the box in a
newly started server.

Prefabs are essentially templates for entities. This so far would be simple to
implement in soft code, given a `copy` verb exists. The `copy` verb itself can
be implemented in soft code, given the capability to iterate over components and
their properties. It should then be possible to add another property to the
prefab that maintains a list of entities created with it, so that updates to the
prefab can be propagated to those entities. Another approach might be separating
the prefab book-keeping and the template entities. The first approach seems
easier to reason about and implement.

To create prefabs from scratch, the player would first create a component type
to hold entity references:

```
> create component type "entity-references"
OK
> add property "references" of type "entity-references" to component type entity-references
OK
```

We could require that property types be implemented in soft code, and simply
store all property values as strings in the game engine, but it feels like this
would introduce unneeded complexity without improving flexibility. This means
property types need to be hard-coded, like `string`, `number`, `boolean`,
`entity` (this latter being a reference to another entity).
Depending on the number of primitive data types, it may be simpler to provide
generics like `list[string]`, or specialized types like `strings`. Non-trivial
games will likely also require `map[key-type, value-type]` properties.

Components living in a shared global name-space may become a problem over time.
It'd make sense to support some separator character, for example `/` in their
names, and encourage namespacing. For example, we might provide the component
type `prelude/entity-references`, but player are free to implement their own
alternatives in other namespaces (or even modify the stuff in `prelude`). This
raises the question of ACLs – let's post-pone that discussion.

With `prelude/entity-references` now created, we can create an entity that'll
act as our prefab:

```
> create entity "ball-prefab"
Created entity 22
```

We'll track a bunch of metadata for each entity in hard code, including who created it, and a
non-unique name, `ball-prefab` in our case.

We can now add a property to our prefab to track its descendants, as well as any
other properties that shall be copied to the descendants.

```
> add component "instance-references" of type prelude/entity-references to entity 22
OK
> add component "color" of type prelude/color to entity 22
OK
```

Now, we'll need to implement the prefab functionality. To do that, we'll use
another component type we pretend to have implemented, `prelude/script`, that
has a single property holding a script in whatever DSL we end up using.

```
> add component "handle-instantiate" of type prelude/script to entity 22 with script (
  handle-verb 'instantiate (my-entity my-component)
    (let ((entity (create-entity)))
      (dolist (prefab-component (exclude '(my-component 'instance-references) (get-components my-entity)))
        (let ((component (add-component entity (get-component-type prefab-component))))
          (dolist (prefab-property (get-properties prefab-component))
            (add-property component property))))
      (add-component entity (create-component 'prefab-reference ('prefab entity my-entity)))
      (nconc (get-property 'references (get-component 'instance-references my-entity)))
      (say (concat "Created entity " entity " from " my-entity))))
OK
> instantiate 22
Created entity 23 from entity 22
> set property color of component color of entity 23 to red
> describe entity 23
Entity 23 (unnamed):
  - color: prelude/color:
    - color: string = "red"
  - prefab-reference: prelude/entity-reference:
    - reference: entity = ball-prefab (id: 22)
> describe entity 22
Entity 22 (ball-prefab):
  - color: prelude/color:
    - color: string = null
  - instance-references: prelude/entity-references
    - references: list[entity] = [22]
```

The mock Lisp code does the following:

 * Creates a new entity
 * Copies all components and all properties of those components to the new
   entity from the prefab, with the exception of the “current” component
   (namely, the `script` component handling the `instantiate` verb), plus the
   `instance-references` component, which is an implementation detail of the
   prefab logic
 * Prints the ID of the newly created entity

A special case of prefabs is the prefab-prefab, which is the same as above
example, except it also adds the `handle-instantiate` component. With that
implemented one can easily create new prefabs:

```
> instantiate prelude/prefab-prefab
Created entity 49 from 2
> add component "color" of type prelude/color to entity 49
OK
> describe entity 49
Entity 49:
  - prefab-reference: prelude/entity-reference:
    - reference: entity = 2
  - instance-references: prelude/entity-references
    - references: list[entity] = []
  - color: prelude/color:
    - color: string = null
> instantiate 49
Created entity 50 from 49
> describe entity 50
Entity 50:
  - color: prelude/color:
    - color: string = null
  - prefab-reference: prelude/entity-reference:
    - reference: entity = 49
```

Prefabs being entities allows for all kinds of cool concepts: you can think of a
prefab as a magic wand. You get to carry them around, or lock them into safe
containers that can't be put into player inventory. Of course this only makes
sense if the verb dispatching system can be configured, for each verb probably,
whether that verb can apply to remote entities, or only ones that are held, or
what. This functionality for verbs needs to be hard-coded and exposed via the
script DSL.

## Case Study: Maze

A maze has a simple kind of entity: rooms. We also need a concept for the player
(or whatever represents the player, keep this in mind, the player might be a
disembodied spirit that can take control of different entities, anyway), for the
player to be _in_ a room. Pending design on the player, for now assume the
player “is” entity 42. In that case:

```
> add component "location" of type prelude/location to entity 42
OK
> describe entity 42
Entity 42:
  - location: prelude/location
    - reference: entity = null
```

Let's define the “exits” component type:

```
> create component type "prelude/exits"
OK
> add property "exits" of type map[string, entity] to prelude/exits
OK
> add property "handle-move" of type prelude/script to prelude/exits with script (
handle-verb 'exit (exits-entity exits-component exit-name target-entity)
  ; assert that the entity we're trying to move is actually in this location before moving it
  (assert (equals target-entity (get-property-value 'reference' (get-component 'location target-entity))))
  ; assert that the requested exit exists
  (assert (contains-key exit-name (get-property-value 'exits exits-component)))
  ; move that thang
  (set-property 'reference
                (get-component 'location target-entity)
                (get exit-name (get-property-value 'exits exits-component)))
  (say (concat "Moved " target-entity " from " exits-entity " via " exit-name " to "
               (get-property-value 'location (get-component 'location target-entity)))))
OK
```

Note that here, unlike before, we want the script to be set on the component
_type_, as opposed to instances of the component. An elegant way of implementing
this is allowing component types to define default values for properties.

So... while this is a bit clumsy, it's enough to represent a maze. Assume some
trivial prefab with a `prelude/exits` component and some trivial helper verbs, then:

```
> instantiate prelude/room-prefab named "north room"
Created entity north (id: 91) from prelude/room-prefab (id: 12)
> instantiate prelude/room-prefab named "south room"
Created entity north (id: 92) from prelude/room-prefab (id: 12)
> add-exit from room 91 to room 92 via "south"
OK
> add-exit from room 92 to room 91 via "north"
OK
> set property reference of component location of entity 42 to 91
OK
> exit 92 north 42
Assertion failed: entity 42 is not in entity 92
> exit 91 south 42
Moved 42 from 91 to 92
```

To make this less clumsy, we'll need some way to represent “global” or at least
player-entity-specific “auto-verbs” that act on the player entity. Well-known
standard verbs like that would be `inventory`, but also `north`. The latter
might be implemented as something like:

```
(handle-verb 'north (my-entity)
             (silent-say (list 'exit
                               (get-property-value 'reference (get-component 'location my-entity))
                               'north
                               my-entity)))
```

So that the player can then:

```
> north
Moved 42 from 92 to 91
```
