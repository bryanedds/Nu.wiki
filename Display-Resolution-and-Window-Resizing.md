You can control the window size at start-up by changing the `DisplayScalar` in App.config as well (Globals.Render.DisplayScalar).

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <appSettings>
    <add key="DisplayScalar" value="2" />
  </appSettings>
</configuration>
```

Nu has a concept of **virtual resolution**. Virtual resolution represents the actual 2D coordinates of the display area, which is independent of window size. Currently, Nu's window can be resized only by a multiple of the `Constants.Render.DisplayVirtualResolution`. This 

You can override the virtual resolution by adding a `DisplayVirtualResolution` entry in your project's App.config like so -

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <appSettings>
    <add key="DisplayScalar" value="2" />
    <add key="DisplayResolution" value="[320 180]" />
  </appSettings>
</configuration>
```

The resulting display resolution is defined as `DisplayVirtualResolution * DisplayScalar`.

Generally, it's recommended only to change the `DisplayScalar`, and not to anything above 3 since many people still have desktop resolutions of 1920x1080.

We currently don't offer any resolutions that aren't an integer scalar of `DisplayScalar` in the editor, tho we're working on adding more flexibility to Gaia editor window resizing here - https://github.com/bryanedds/Nu/issues/549