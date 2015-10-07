# Custom Color Schemes
Weechat-Android supports custom color schemes. Creating your own color scheme is simple, and I'll accept PRs to include your color scheme as part of the app.

## Color Scheme Loading
Each color scheme is defined in it's own file, which must be named `[anything_you_want]theme.properties`. 
If it doesn't end in `theme.properties`, it won't be available to pick. 
These theme files should be placed in your `External Storage Directory`'s subfolder named weechat. 
On Nexus 5 this is `/mnt/sdcard/weechat`, on Moto G this is `/storage/emulated/0/weechat`.
The settings screen of the app will tell you where it's looking for the color schemes. 
Once you have the file in place, you can open up settings in the app and select your new scheme.

## File Format
Each file must conform to the java `properties` file format, which mostly means lines are `key = value` 
pairs, blank lines are ignored, and comments must be on their own line and start with a `#`.
Keys are case-sensitive. Values are numbers between `0x000000` and `0xffffff` in any format parsable by java. The file can contain the following data, all of which is optional:

#### Name and default colors
  - `NAME` — name of the scheme
  - `DEFAULT` — color of the text if it's not otherwise colored (default: `color7`)
  - `DEFAULT_BG` — background color of the whole chat area (default: `color0`)

#### Basic terminal colors

Basic terminal colors are set using keys `color0` .. `color15`.
The default values are:

     0. Black       1. Light Red      2. Light Green  3. Light Yellow (Brown)
     4. Light Blue  5. Light Magenta  6. Light Cyan   7. Light Gray
     8. Gray        9. Red           10. Green       11. Yellow
    12. Blue       13. Magenta       14. Cyan        15. White
    
#### Extended terminal colors

Extended terminal colors cannot be set using the properties file.

#### Weechat options

While most of the time Weechat transmits color codes that are supposed to correspond directly
to the colors themselves, some of the codes are used to retrieve color information from the
preferences. You can append `_bg` to the option to set background color. Here's a list of options you can set and corresponding default (foreground/background) colors:

  - `separator` — not used (12/)
  - `chat` — welp.. (`DEFAULT`/`DEFAULT_BG`)
  - `chat_time` — used to color the time stamp (`DEFAULT`/)
  - `chat_time_delimiters` — not used (3/)
  - `chat_prefix_error` (11/)
  - `chat_prefix_network` (13/)
  - `chat_prefix_action` — the `*` in `* user slaps everyone` (15/)
  - `chat_prefix_join` — `-->` (2/)
  - `chat_prefix_quit` — `<--` (1/)
  - `chat_prefix_more` — the `+` that appears after truncated nickname (5/)
  - `chat_prefix_suffix` (10/)
  - `chat_buffer` (15/)
  - `chat_server` (3/)
  - `chat_channel` (15/)
  - `chat_nick` (6/)
  - `chat_nick_self` — our own nick (15/)
  - `chat_nick_other` — nick of the person you are talking to in private (14/)
  - `chat_host` — color of `user@host` (14/)
  - `chat_delimiters` —  `()`s and `[]`s around (some) nicks and hosts (10/)
  - `chat_highlight` — highlights! works nicely with colorize_lines.pl (11/13)
  - `chat_read_marker` — read marker line. background value is not used (13/)
  - `chat_text_found` (11/5)
  - `chat_value` (14/)
  - `chat_prefix_buffer` (3/)
  - `chat_tags` (9/)
  - `chat_inactive_window` (8/)
  - `chat_inactive_buffer` — this colors “non-human lines” if the according option is set. background is ignored (8/)
  - `chat_prefix_buffer_inactive_buffer` (8/)
  - `chat_nick_offline` (8/)
  - `chat_nick_offline_highlight` (`DEFAULT`/8)
  - `chat_nick_prefix` — the `<` before the nick (10/)
  - `chat_nick_suffix` — the `>` after the nick (10/)
  - `emphasis` (11/13) (for some reason this is `emphasized` in `/iset`)
  - `chat_day_change` (14/)

The list of options roughly corresponds to the list you get when you do `/iset color.chat` in Weechat.

## Examples

```Properties
# hello this is my cute theme
NAME = Such theme

# 0f1315 is the color of the default background of status line
# default color of the text remains color7, light gray
DEFAULT_BG = 0x0f1315

# let's color every bit of mostly useless information as 3b3f42!
chat_time = 0x3b3f42
chat_prefix_more = 0x3b3f42
chat_prefix_action = 0x3b3f42
chat_inactive_buffer = 0x3b3f42
chat_read_marker = 0x3b3f42

# i'm using gray color in weechat for stuff like @ before nicks
# let's translate it to 3b3f42 as well!
color8 = 0x3b3f42

# highlights are black on some kind of a reddish color i like
chat_highlight = 0x000000
chat_highlight_bg = 0xff5f5f

```

You can also refer to the existing built-in themes when creating your own, see this directory: https://github.com/ubergeek42/weechat-android/tree/master/weechat-android/src/main/assets