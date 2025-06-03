One of the features of Nu that makes it particularly hackable is its (literally) straightforward architecture. There are very few circular dependencies within any modules, and none at all in-the-large.

![image](https://github.com/user-attachments/assets/b8ab79e8-4212-4008-9031-50c05798c43b)

This visualization was generated from actual build artifacts using [this script](). Each node is a folder in the Nu project (the Core folder is omitted for clarity). Note that every dependency only ever points downward from the most abstract modules to the most concrete, forming a dependency graph that is entirely directed and acyclic.

This is made possible by a feature of F#, inherited from ML, which is rare in modern languages: types, values, functions and modules must always be declared _prior_ to their ever being referenced (except within a single file using the `and` keyword). This enforces a level of architectural rigor which would otherwise be difficult to maintain.

This imparts several benefits for anyone interested in hacking or contributing to Nu:

- Studying Nu fully is a matter of reading the project code from top to bottom like a book
- Changes to code only ever have downstream effects

While Nu doesn't (currently) provide extensibility by way of a modularized plugin system, it is comparatively simple, for example, to add new rendering capabilities by adding a new case to the [RenderMessage3D](https://github.com/bryanedds/Nu/blob/e45a2355007a240ba0bbf21a03edf8342b8dfe95/Nu/Nu/Render/Renderer3d.fs#L594) type. The resulting compilation errors and warnings serve to guide, to a large extent, the areas of the code that must then be implemented.