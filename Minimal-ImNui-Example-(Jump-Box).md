For this example, we'll intersperse our explanation directly in the code. The code is taken from the ImNui tutorial project here - https://github.com/bryanedds/Nu/tree/master/Projects/Jump%20Box

Quick screenshot of said tutorial project here -

![image](https://github.com/user-attachments/assets/5f32596a-caac-4a70-9a01-61f9f5509231)

```F#
namespace MyGame
open System
open System.Numerics
open Prime
open Nu

// this is our top-level ImNui model type. It determines what state the game is in. To learn about ImNui in Nu, see -
// https://github.com/bryanedds/Nu/wiki/Immediate-Mode-for-Games-via-ImNui
type MyGame =
    { Collisions : int }

// this extends the Game API to expose the above ImNui model as a property.
[<AutoOpen>]
module MyGameExtensions =
    type Game with
        member this.GetMyGame world = this.GetModelGeneric<MyGame> world
        member this.SetMyGame value world = this.SetModelGeneric<MyGame> value world
        member this.MyGame = this.ModelGeneric<MyGame> ()
```

Just like you saw in the Nelmish demo, ImNui also uses a model that is exposed with a property lens.

```F#
// this is the dispatcher that customizes the top-level behavior of our game.
type MyGameDispatcher () =
    inherit GameDispatcher<MyGame> ({ Collisions = 0 })
```

The ImNui-based dispatchers use a single type parameter instead of the three used by MMCC. Since we don't need signals like messages or commands for ImNui, we need only specify the model here.

```F#
    // here we handle running the game
    override this.Run (myGame, _, world) =
```

Instead of overriding the Message or Command methods to define our game behavior, we override a single Run method like so -

```F#
        // declare screen and group
        let (_, world) = World.beginScreen "Screen" true Vanilla [] world
        let world = World.beginGroup "Group" [] world
```

If you're familiar with ImGui, you'll recognize the begin and end function pairs where the begin functions bring you into a new identity scope. Here we declare the opening of a screen's scope and inside of it, we declare the opening of a group's scope. You have to be in a group scope before you can declare entities like so -

```F#
        // declare a block
        let (_, world) = World.doBlock2d "Block2d" [Entity.Position .= v3 0.0f -64.0f 0.0f] world
```

Here is a 3D block and like with MMCC, we see how we have an equality operator used to specify its property (in this case, we declare the the 3D block has a position where X = 0.0f, Y = -64.0f, and Z = -0.0f. The `.=` operator is used to specify a static equality; that is, an initial value for a property.

```F#
        // declare a box, store its handle and body id for reference, then handle its body interactions
        let (results, world) = World.doBox2d "Box2d" [Entity.Position .= v3 0.0f 64.0f 0.0f; Entity.Observable .= true] world
        let box = world.RecentEntity
        let boxBodyId = box.GetBodyId world
        let myGame =
            FQueue.fold (fun myGame result ->
                match result with
                | BodyPenetration _ -> { myGame with Collisions = inc myGame.Collisions }
                | _ -> myGame)
                myGame results
```

Here we declare a box that can be propelled off of the block. A box is a dynamic rigid body whereas a block is a static rigid body. Additionally, we mark the box as Observable so that it can generate the collision information that we place in the `results` binding. We then do a fold over the `results` to see if its body has penetrated anything since the last frame and if so, increment the `Collisions` count in the model.

```F#
        // declare a control panel
        let world = World.beginPanel "Panel" [Entity.Position .= v3 -128.0f 0.0f 0.0f; Entity.Layout .= Flow (FlowDownward, FlowUnlimited)] world
        let world = World.doText "Collisions" [Entity.Text @= "Collisions: " + string myGame.Collisions] world
        let world =
            match World.doButton "Jump!" [Entity.EnabledLocal @= World.getBodyGrounded boxBodyId world; Entity.Text .= "Jump!"] world with
            | (true, world) -> World.applyBodyLinearImpulse (v3Up * 256.0f) None boxBodyId world
            | (false, world) -> world
        let world = World.doFillBar "FillBar" [Entity.Fill @= single myGame.Collisions / 10.0f] world
        let world = if myGame.Collisions >= 10 then World.doText "Full!" [Entity.Text .= "Full!"] world else world
        let world = World.endPanel world
```

Within the same group, we then declare a little user interface inside of a panel that automatically positions its children with a downward flow algorithm. It contains a text entity the shows the number of collisions, a button that when clicked (in the `(true, world)` case) applies a linear velocity to the box, a fill bar that fills based on the number of collisions (up to 10), and some text that displays "Full!" when the fill bar is full. Here we see the use of the other ImNui dynamic equality operator, `@=`. I call it the plug operator because it plugs the value into the given property for the lifetime of the simulant rather than just when initializing like the `.=` operator.

```F#
        // finish declaring group and screen
        let world = World.endGroup world
        let world = World.endScreen world
```

Now it's time to close the group and screen scope using their respective `end` functions.

```F#
        // handle Alt+F4 while unaccompanied
        let world =
            if World.isKeyboardAltDown world && World.isKeyboardKeyDown KeyboardKey.F4 world && world.Unaccompanied
            then World.exit world
            else world
```

We then handle exiting by detecting Alt+F4 while outside of the editor (world.Unaccompanied).

```F#
        // fin
        (myGame, world)
```

Finally, we return the potentially transformed model and world values.