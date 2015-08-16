# Custom Color Schemes
Weechat Android supports custom color schemes(In versions released after August 16th, 2015). Creating your own color scheme is simple, and I'll accept PRs to include your color scheme as part of the app.

## Color Scheme Loading
Each color scheme is defined in it's own file, which must be named `[anything_you_want]theme.properties`. If it doesn't end in `theme.properties`, it won't be available to pick. These theme files should be placed in your "External Storage Directory"'s subfolder named weechat. On my nexus 5 this is `/mnt/sdcard/weechat`. The settings screen of the app will tell you where it's looking for the color schemes. Once you have the file in place, you can open up settings in the app and select your new scheme.

## File Format
That out of the way, lets talk about the format of the file. Each file must
conform to the java `properties` file format, which mostly means lines are
`key = value` pairs, blank lines are ignored, and comments must be on their
own line and start with a #.

The most important variables to set are `NAME`, which is the name shown in the
app, and then the variables `color0` through `color15`. You can also define
`DEFAULT` and `DEFAULT_BG` to set the default foreground and background colors.
If unset, the default foreground is `color7`, and the default background is `color0`.

Color values are specified in hex with a leading 0x. They are parsed as integers, so if
you leave that part off or try to use #FFFFFF you'll probably encounter a crash.

```properties
NAME = Default Theme
# This is a bog-standard default theme, with rather bad colors
# for Dark Blue(color12) and Dark Green(color10)
DEFAULT      = 0xC0C0C0
DEFAULT_BG   = 0x000000

color0  = 0x000000
color1  = 0x800000
color2  = 0x008000
color3  = 0x808000
color4  = 0x000080
color5  = 0x800080
color6  = 0x008080
color7  = 0xC0C0C0
color8  = 0x808080
color9  = 0xFF0000
color10 = 0x00FF00
color11 = 0xFFFF00
color12 = 0x0000FF
color13 = 0xFF00FF
color14 = 0x00FFFF
color15 = 0xFFFFFF
```

### Other variables
There are some other variables used to set the color of various things, such as
the timestamp, highlights, last_read_marker, etc. These all come from weechat's
own config, and can be found here:

https://github.com/ubergeek42/weechat-android/blob/abf62573ee3aed11daeb56acf11ac2b50415103e/weechat-relay/src/main/java/com/ubergeek42/weechat/ColorScheme.java#L21

Not all of these are used/obeyed by the app, so you might not be able to get something
working properly. If there is a color you want to change but seems stuck please open an
issue.

## Examples
You can refer to the existing built in themes when creating your own, see this directory:

https://github.com/ubergeek42/weechat-android/tree/master/weechat-android/src/main/assets