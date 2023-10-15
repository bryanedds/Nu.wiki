TODO: refer to dispatchers in WorldDispatchers.fs.

TODO: sample template to copy and paste for sample entity dispatcher.

EntityDispatcher2d template (replace `Namespace` with your project's names, `Template` with the name of your entity capitalized, and `template` with the name of your entity uncapitalized`):

```F#
namespace Namespace
open System
open Prime
open Nu


[<AutoOpen>]
module TemplateDispatcher2d =


    type TemplateModel =
        { StaticImage : Image AssetTag }


    type TemplateMessage =
        | Update
        interface Message


    type TemplateCommand =
        | Unregistering
        interface Command


    type TemplateDispatcher2d () =
        inherit EntityDispatcher2d<TemplateModel, TemplateMessage, TemplateCommand> (false, { StaticImage = Assets.Default.Image })


        static member Facets =
            [typeof<StaticSpriteFacet>]


        override this.Initialize (template, entity) =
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