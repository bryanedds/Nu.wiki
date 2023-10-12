NOTE: mention how center of mass offsets are non-existent in Nu's 3D due to this issue: https://github.com/bryanedds/Nu/issues/575

TODO: basic content.

### Model-Driven Physics Behavior

You can set the `ModelDriven` property of a rigid body to `True` to prevent changes to the entity's transformation properties from being automatically synchronized with the physics backend. However, enabling `ModelDriven` also means that whenever you need to change the physical transformation of a model-driven entity, you must do so via a function call such as `World.setBodyCenter` rather than from the model. Changing an entity's transformation via its transform property or its model will have no effect on its physical representation.