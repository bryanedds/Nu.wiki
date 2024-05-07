There are four basic types of entity dispatchers in Nu -
* `Entity2dDispatcher` - for 2d simulation entities such as sprites.
* `Entity3dDispatcher` - for 3d simulation entities such as models.
* `GuiDispatcher` - for 2d graphical user interface controls such as buttons.
* `VuiDispatcher` - for 3d graphical user interface controls (there aren't any of these yet).

Here we've provided F# code templates that you can copy and paste to create the desired type of entity dispatcher -

### Entity2dDispatcher Template

1) Replace `Namespace` with your project's name.
2) Replace `Template` with the name of your entity capitalized.
3) Replace `template` with the name of your entity uncapitalized.

```F#
namespace Namespace
open System
open Prime
open Nu

[<AutoOpen>]
module Template2dDispatcher =

    type TemplateModel =
        { StaticImage : Image AssetTag }

    type TemplateMessage =
        | Update
        interface Message

    type TemplateCommand =
        | Unregistering
        interface Command

    type Template2dDispatcher () =
        inherit Entity2dDispatcher<TemplateModel, TemplateMessage, TemplateCommand> (false, false, false, { StaticImage = Assets.Default.Image })

        static member Facets =
            [typeof<StaticSpriteFacet>]

        override this.Definitions (template, entity) =
            [Entity.StaticImage := template.StaticImage
             Entity.UpdateEvent => Update
             Entity.UnregisteringEvent => Unregistering]

        override this.Message (template, message, entity, world) =
            match message with
            | Update ->
                // TODO: optionally add code to update your model every tick here.
                just template

        override this.Command (template, command, entity, world) =
            match command with
            | Unregistering ->
                // TODO: optionally add code to handle unregistering the entity here.
                just world

        override this.Content (model, entity) =
            [] // TODO: optionally add child entities here.
```

### Entity3dDispatcher Template

1) Replace `Namespace` with your project's name.
2) Replace `Template` with the name of your entity capitalized.
3) Replace `template` with the name of your entity uncapitalized.

```F#
namespace Namespace
open System
open Prime
open Nu

[<AutoOpen>]
module Template3dDispatcher =

    type TemplateModel =
        { StaticModel : StaticModel AssetTag }

    type TemplateMessage =
        | Update
        interface Message

    type TemplateCommand =
        | Unregistering
        interface Command

    type Template3dDispatcher () =
        inherit Entity3dDispatcher<TemplateModel, TemplateMessage, TemplateCommand> (false, false, false, { StaticModel = Assets.Default.StaticModel })

        static member Facets =
            [typeof<StaticModelFacet>]

        override this.Definitions (template, entity) =
            [Entity.StaticModel := template.StaticModel
             Entity.UpdateEvent => Update
             Entity.UnregisteringEvent => Unregistering]

        override this.Message (template, message, entity, world) =
            match message with
            | Update ->
                // TODO: optionally add code to update your model every tick here.
                just template

        override this.Command (template, command, entity, world) =
            match command with
            | Unregistering ->
                // TODO: optionally add code to handle unregistering the entity here.
                just world

        override this.Content (model, entity) =
            [] // TODO: optionally add child entities here.
```