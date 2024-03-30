There are two general patterns of MMCC usage that we have discovered so far - Pure MMCC and Split MMCC. Which one you should use depends on the type of game you're making. Let's understand each.

# Pure MMCC

Pure MMCC is a pattern of MMCC usage where most every interactive entity in a game has its life time and transform controlled completely by MMCC.

An example of this style is the tiles in the Twenty48 project -

https://github.com/bryanedds/Nu/blob/b63eda89903da8aed7b1d321a957af0a0a7feffc/Projects/Twenty48/GameplayDispatcher.fs#L112-L130

Notice how the board and all of its tiles have their existence and positioning dictated via MMCC model data. The tiles do not come from a scene authored in Gaia - they're just placed there by the virtue of the Gameplay model's data and algorithms. Another example is OmniBlade's props -

https://github.com/bryanedds/Nu/blob/b63eda89903da8aed7b1d321a957af0a0a7feffc/Projects/OmniBlade/Field/FieldDispatcher.fs#L617-L620

...and its battles characters and their UI -

https://github.com/bryanedds/Nu/blob/b63eda89903da8aed7b1d321a957af0a0a7feffc/Projects/OmniBlade/Battle/BattleDispatcher.fs#L389-L440

Where individual interactive entities like tiles, props, characters have their lifetimes and transforms dictated completely by MMCC model data, this is what we term Pure MMCC. The exception would include static elements like Gui groups or Scene groups that have basically nothing but static entities. A pure MMCC game can and should still utilize these types of elements since they are easier to click together in the editor.

Pure MMCC is really great for non-action games like puzzle games, strategy RPGs, shmups, fighting games, point-and-click adventure game, interactive novels, UI-driven RPGs like OmniBlade, and generally any game without a ton of complex physics-driven action. In fact, you can use Pure MMCC with physics-based game, so long as the physics are completely implemented in the MMCC model. But it's not the best not for every game.

# Split MMCC

For games with heavily physics-driven gameplay that need to use the integrated physics behavior provided by Aether Physics or Bullet Physics, such as action adventure games, first-person shooters, 3D racing game, VR games (tho Nu itself doesn't support VR yet), you will want to utilize a different usage pattern. This pattern pushes much of the MMCC usage down into individual entities and then relying on those entities producing events for consumption by the controller screen simulant to coordinate gameplay behavior.

Examples include the EnemyDispatcher and PlayerDispatcher in Blaze Vector -

https://github.com/bryanedds/Nu/blob/b63eda89903da8aed7b1d321a957af0a0a7feffc/Projects/BlazeVector/Enemy.fs

https://github.com/bryanedds/Nu/blob/master/Projects/BlazeVector/Player.fs

The events these MMCC dispatcher produce are handled by the gameplay screen to update its MMCC model here -

https://github.com/bryanedds/Nu/blob/f2d46d91c7ca9067a3363dc3897e7b296d6b8dfd/Projects/BlazeVector/Gameplay.fs#L45-L50





