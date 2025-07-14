Nu has a concept of `virtual resolution`. Virtual resolution represents the actual 2D coordinates of the display area, which is independent of window size. The resulting display resolution is defined as `DisplayVirtualResolution * DisplayScalar`. This is also the default window size.

You can change `DisplayVirtualResolution` and `DisplayScalar` in App.config like so -

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <appSettings>
    <add key="DisplayVirtualResolution" value="[320 180]" />
    <add key="DisplayScalar" value="2" />
  </appSettings>
</configuration>
```

Currently, `DisplayScalar` can only be set to an integer value. When you resize the window in Nu, you're actually just changing the `DisplayScalar`.