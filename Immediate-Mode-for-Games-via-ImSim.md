We provide an alternative API to MMCC that is premised on the stack-based identity idiom first seen in ImGui. Like MMCC, it's also a simplifying declarative API for game development. In many ways, it's simpler than MMCC and can be less performance-sensitive due to its lack of diffing. ImSim is something we've recently come up with, so unlike MMCC, it hasn't yet been used in a shipping commercial title. But we think it will work at least as well if not better for the types of games we make!

The first difference you will see with ImSim is that, unlike ImGui, it works for **all simulant types**, not just gui entities. Like MMCC, ImSim is a simulation-wide generalization of the purely user-interface technology that inspired it. In short, ImSim allows you 'immediate mode all the things' - a concept Bryan had been playing with in his head for the past year or so but hadn't been able to put into code until recently.

Probably the best way to see how to use the declarative ImSim API is to read the following tutorial after having read the previous MMCC tutorial pages -

[Minimal ImSim Example (Jump Box)](https://github.com/bryanedds/Nu/wiki/Minimal-ImSim-Example-(Jump-Box))