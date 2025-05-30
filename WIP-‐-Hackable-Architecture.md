One of the features of Nu that makes it particularly hackable is its (literally) straightforward architecture. There are very few circular dependencies within any modules, and none at all in-the-large.

![image](https://github.com/user-attachments/assets/7e90178b-6603-4762-b385-9044f1535dc4)

This visualization was generated from actual build artifacts using [this script](). Each node is a folder in the Nu project (the Core folder is omitted for clarity). Note that every dependency only ever points downward from the most abstract modules to the most concrete, forming a dependency graph that is entirely directed and acyclic.

This is made possible by a feature of F#, inherited from ML, which is rare in modern languages: types, values, functions and modules must always be declared _prior_ to their ever being referenced (except within a single file using the `and` keyword). This enforces a level of architectural rigor which would otherwise be difficult to maintain.

This imparts several benefits for anyone interested in hacking or contributing to Nu:

- Studying Nu is simply a matter of reading the project code from top to bottom like a book
- Changes to code only ever have downstream effects