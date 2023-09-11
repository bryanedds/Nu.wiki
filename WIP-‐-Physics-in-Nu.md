NOTE: mention how center of mass offsets are non-existent in Nu's 3D due to this issue: https://github.com/bryanedds/Nu/issues/575

TODO: basic content.

### Model-Driven Transformation Behavior

You can set the `ModelDriven` property of a rigid body to `True` to prevent changes to the entity's transformation properties from being synchronized to the physics engine. This makes it easier for entities with transformation information in their model to be driven from the physics engine. However, enabling `ModelDriven` also means that whenever you need to change the transformation of a model-driven entity, you must do so via a function call such as `World.setBodyCenter` rather than from the model. Changing its transformation information in its model will have no effect on the entity's physical representation.