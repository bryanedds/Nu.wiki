One of Nu's strengths is how its simplicity and truly open source nature makes engine modification a valid and preferred approach for certain types of user scenarios.

Here's how the lack of this strength affected Unity's multiple render pipeline difficulties -

https://youtu.be/ioMKDonZcgg?t=2896

When you make a system hyper-extensible with tons of hooks or even an uber-pluggable model, you also significantly increase the complexity of that system, ironically sometimes to the point of making it significantly harder to modify and extend. Providing additional hooks and even a powerfully scriptable API can work in some situtations, but at least as often as not, just makes the system overly complex to maintain and modify. In these cases, it's often better to just expose the source, keep the system as simple as possible, and use that simplicity as leverage for end-users to modify the system to their heart's desires. Best of all, in a surprising number of cases, much if not all of those users' local changes can be upstreamed back into the engine by leveraging the engineering understanding surfaced by the user's implementation process either as an additional feature path in the engine or as an augmentation of the existing semantics.

To this end, here is a change list showing how we added Spine 2D integration into Nu that users can use as an example for similarly complex engine modifications - https://github.com/bryanedds/Nu/compare/645dd659fd48af545ee4e09592d95de5428a4a1d...spine-delta (make a proper wiki page for this?)