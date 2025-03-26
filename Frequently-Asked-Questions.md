# Nu Game Engine FAQ (new!)

### How Nu Works as a Functional Game Engine

"At one point, you mentioned Nu's dispatchers were 'stateless'? How does Nu as a stateless game engine actually work?"

Firstly, Nu isn't stateless at all; Nu is functional, in that, at least in non-Imperative mode, its publicly exposed values are immutable. You see, all values in a Nu game, even those used by entity / simulant properties, are immutable and reside somewhere in the World value. That's why almost all of Nu's operations take a World value and produce a potentially new updated World value. However, when releasing the game, you can flip the Imperative flag to true and Nu will use logic that mutates those world-attached value instead in most cases.

While Nu is not stateless, its Dispatchers and Facet types are. Dispatchers and Facets are the way the users extend Nu's entity types (as well as other simulants like Groups, Screens, and the Game value itself). Whereas the user-defined entity behavior is defined by stateless Dispatchers and Facets subtypes, the actual properties of said entities are stored in a map of dynamic property bags attached to the World value. This style of functional programming is known as 'crank the world'. That is, you place whatever state you need to change in centralized 'world' type then create functions that know how to take an existing 'world' value and produce a new 'world' value.

The 'crank the world' pattern works recursively as well, allowing an outer 'world' to contain (optionally encapsulating) any number of inner 'worlds' each with the own type definition and specific sets of local values. We use this approach along with of form of encapsulation know as data abstraction in order to cleanly build Nu out of even simpler pieces while enforcing the sometimes subtle invariants each subpart needs to maintain.

There are other ways to write functional programs other than 'crank the world' style, but Nu uses this approach because it's the simplest, most understandable, and most performant way to write functional programs that, with additional logic and using data abstraction, you can transparently give it imperative semantics wherever needed. IE, even outside of Imperative mode, Nu internally uses the purely imperative Aether and Jolt physics engine while using even more interesting technique internally to maintain referential transparency.