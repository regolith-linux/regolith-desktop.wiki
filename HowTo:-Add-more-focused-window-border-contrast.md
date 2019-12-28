
The default Regolith style may not provide enough contrast for some to differentiate between the focused window and others in the active workspace.  There are two primary ways of adding more visual hints as to the focused window: opacity and borders.  This howto will cover the latter.

1. Stage the [i3 config and Regolith Xresource styles in user directory](https://github.com/regolith-linux/regolith-desktop/wiki/HowTo:-Stage-your-own-version-of-Regolith-configuration-files).
2. Edit your `~/.config/regolith/i3/config` file and add the line `default_border pixel 2` to cause i3 to create window borders of 2 pixes.  See the [i3 user guide](https://i3wm.org/docs/userguide.html#_default_border_style_for_new_windows) for more details.
