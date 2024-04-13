You're going to end up with a lot of model functions, so you're going to need some conventions on how to name them if you want to stay out of the weeds. This is the nomenclature that Nu developers are discussing as our recommendations -

* `eval_` - computes output from a model based on some parameters, often w/ in-depth calculations, EG, `evalAttack`.
* `apply_` - takes a set of parameters and a model and produces a transformed model, EG, `applyDamage`.
* `with_` - transforms a specific portion of the model in a specific way (not the 'with' pattern tho), EG, `withHitPoints`
* `map_` - like `with_` but a higher order function with a `mapper` parameter, EG, `mapAnimationState`.
* `update_` - transforms model through time, EG, `updateAnimation`

One trade-off we've seen is that sometimes the `with_` nomenclature can make the function too implementation-specific.

Beyond this, we strongly suggest using the programming patterns found in the example Nu projects.