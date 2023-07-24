Nu has it's own implementation of MVU called Model-Message-Command-Content (or `MMCC`).

`MMCC` is a generalization of MVU that affords it three additional capabilities important for game programming -

1. It expands the scope of applicability from just UI programming to general simulation programming, additionally providing users an in-the-box means of defining their own stateful simulants.

2. It allows users to conveniently separate effectful operations (such as those that do IO or transform the World) from functional operations (those that transform a Model).

3. It allows the MVU pattern to be used recursively in that each simulant (Game, Screen, Group, or Entity) can contain its own isolated internal MMCC structure.

The `Model` part of MVU is exactly the same in MMCC. The `Update` part of MVU is split into two parts in MMCC; a `Message` function and `Command` function, each with their own algebraic types to specify the messages or commands each is to handle. The `View` part of MVU is similar to the `Content` function in MMCC. Unlike MVU `Views`, MMCC uses a more generalized Content function to represent all the active simulatans in a game, not just the UI or even things that appear on screen.