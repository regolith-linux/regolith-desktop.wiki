By default `gnome-flashback` handles receiving and rendering notifications.  If you desire more control over the notification UI, `dunst` provides more options.

1. Install dunst:
```bash
$ sudo apt install dunst
$ mkdir -p ~/.config/dunst
$ cp /etc/xdg/dunst/dunstrc ~/.config/dunst/
```
2. Disable the notification subsystem in `gnome-flashback`:
```bash
$ gsettings set org.gnome.gnome-flashback notifications false
```
3. Test `dunst`:
```bash
$ notify-send "this is a test"
```

You'll notice that the default look of `dunst` is pretty basic.  Have a look at your dunst configuration file at `~/.config/dunst/dunstrc` to make changes.