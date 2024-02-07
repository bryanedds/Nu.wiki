### A Mature, Functional, 2D and 3D Game Engine written in F#

Let's expand on each of those terms –

`Mature`

Nu is mature and exposes multiple levels of programmability depending on your performance needs. For high-level programming, there’s the MVU-like MMCC programming API. At the low level, there’s an algebraic Entity-Component-System API called `Ecs`. By default, you’ll be using the declarative MMCC API, but you can drop down to ECS if you need to scale to many tens of thousands of active on-screen entities.

There is a 2D tile map system that utilizes `Tiled#`, 2D physics via `Aether Physics`, and 3D physics via `Bullet` (and `BulletSharpPInvoke`). Both 2D and Physically-Based 3D rendering are done with cross-platform `OpenGL 4.1`. Audio and other IO systems are handled in a cross-platform way with `SDL2` / `SDL2#`. There is also an asset management system via `AssetGraph` to make sure your game can run on memory-constrained devices such as mobile. There is a declarative special effects system called, appropriately enough, `EffectSystem`, as well as an efficient `ParticleSystem`. On top of all that, there is a built-in WYSIWYG editor called Gaia.

`Functional (w/ Imperative Configuration)`

By default in the editor, Nu is configured to run in an immutable mode. In this mode, all of the simulation backing data encapsulated behind the World API is implemented with functional data structures that can be snapshotted and restored. This snapshotting is how Nu's editor, Gaia, implements its Undo and Redo operations. However, for optimal performance, Nu is configured to use mutating data structures under the hood instead when outside of the editor. Nu can be configured to run either way in both contexts, however.

`2D and 3D Game Engine`

Nu is not a code library. It is a game software framework. Thus, it sets up a specific way of approaching and thinking about the design of 2D and 3D games. But because Nu is intended to be a broadly generic toolkit for 2D and 3D game development, it is made available via an engine source forking model rather than as a black-box nuget library.

`F#`

We know what F# is, so why use it? First, because of its cross-platform nature. Nu runs on .NET Core as well as on Mono for portability to Linux and other platforms. Beyond that, F# is probably the best mainstream language available for writing a cross-platform functional game engine. Unlike Clojure, F#’s static type system makes the code easier to reason about and potentially more efficient. Unlike Scala, F# offers a simple and easy-to-use semantic model. Unlike Haskell, you get an intuitive and a well-tooled debugging experience, with no need babysit effects / monads / etc. Unlike JVM languages generally, F# allows us to code and debug with Visual Studio. Finally, game developers likely have more familiarity with the .NET ecosystem than the JVM, so that leverage is at hand.

### Model-View-Update via `MMCC`

I have said many times that Model-View-Update (or `MVU`) is the 'killer app' of functional programming. Until MVU came along, most arguments about the benefits of functional programming resided primarily in the space of the theoretical. But when Elm introduced the world to MVU with its incredibly clean authoring form factor, the space of discussion changed forever.

With Nu's generalization of `MVU` via `MMCC` (Model-Message-Command-Content), it is the first and still only practical game engine positioned to bring the killer benefits of this incredible declarative development form factor to game developers.

### Visual Composition vs. Algorithmic Composition

Nu's generalization of `MVU` via `MMCC` does have some trade-offs in terms of the authoring style it advantages. Whereas in an engine like Godot where visual scene composition is the primary mode of game authoring, Nu's use of `MMCC` biases development in it toward algorithmic composition. Instead of visually building up node graphs like Godot, `MMCC` allows for declarative form of algorithmic simulant composition. While you might create a scene in Godot that contains some hand-configured nodes that can be reused recursively, you would instead write a declarative entity dispatcher built out of child entities and facets as needed. For many classes of games, such as RPGs, puzzle games, sports games, strategy / simulation games, visual novels, and shmups, Nu's algorithmic approach to game composition aims to make your life far easier than any other general purpose game engine. For other classes of games such as first-person shooters, action games, adventure games, cinematic games, and the like, Nu should still make your life easier in the long run, but it will take some more effort up front such as using Nu's language-oriented facilities for building your own higher-level, genre-specific authoring tooling as needed.

Still, Nu ideally would give roughly equal support to each authoring approach so it can strive to be best in class in all cases, so there is a road-map to seeing how well we can support visual composition with the Overlay system here - https://github.com/bryanedds/Nu/issues/574

### Nu's Value Systems

In this talk [Platform as a Reflection of Values](https://www.youtube.com/watch?v=Xhx970_JKX4), some sample values were placed on the slides with some of them highlighted according to how a given platform prioritizes them. I thought it might be useful to do something similar for Nu -

![image](https://github.com/bryanedds/Nu/assets/1625560/36266083-7f5d-4d2b-96ef-1e9023efc13c)

DEV NOTE: Nu on Windows currently uses `SDL2-2.28.5-win32-x64`, `SDL2_image-2.8.2-win32-x64`, `SDL2_ttf-2.22.0-win32-x64`, and `SDL2_mixer-2.8.0-win32-x64`.