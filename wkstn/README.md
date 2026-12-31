# i3wm minimal install

## Core packages

`sudo apt install xorg i3 lightdm network-manager gcc make pkexec lxpolkit git curl pipewire-audio pavucontrol blueman flameshot`

## Touchpad convenience

`sudo vim /etc/X11/xorg.conf.d/30-touchpad.conf`

```bash
Section "InputClass"
Identifier "Touchpad Settings"
MatchIsTouchpad "on"
Driver "libinput"

Option "NaturalScrolling" "true"
Option "Tapping" "true"
EndSection
```

## GRUB

```
GRUB_DEFAULT=0
GRUB_TIMEOUT=0
GRUB_HIDDEN_TIMEOUT=0
GRUB_HIDDEN_TIMEOUT_QUIET=true
GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
GRUB_CMDLINE_LINUX_DEFAULT="quiet loglevel=2"
GRUB_CMDLINE_LINUX=""
```

`sudo grub-update`

## bluetooth bredr

`sudo vim /etc/bluetooth/main.conf`

`ControllerMode = bredr`

`sudo systemctl restart bluetooth`


## i3status

`vim ~/.config/i3status/config`

```bash
# i3status configuration file.
# see "man i3status" for documentation.

# It is important that this file is edited as UTF-8.
# The following line should contain a sharp s:
# ß
# If the above line is not correctly displayed, fix your editor first!

general {
        colors = true
        interval = 5
}

order += "battery all"
order += "wireless _first_"
order += "tztime local"

wireless _first_ {
        format_up = "W: (%quality at %essid) %ip"
        format_down = "W: down"
}

battery all {
        format = "%status %percentage"
}

tztime local {
        format = "%d-%m-%Y %H:%M:%S"
}
```

## i3 binds

```
# lxpolkit (privileged gui prompt)
exec --no-startup-id lxpolkit

# xrandr - monitor-above
bindsym $mod+Ctrl+1 exec "xrandr --output eDP --primary --mode 1920x1080 --rate 60.01 --output HDMI-A-0 --mode 1920x1080 --rate 100.00 --above eDP"

# xrandr - auto
bindsym $mod+Ctrl+0 exec "xrandr --auto"

# Lock screen (unbind previous $mod+l)
bindsym $mod+l exec i3lock
```

## Network-manager

`sudo vim /etc/NetworkManager/NetworkManager.conf`

```
[ifupdown]
managed=true
```

## Power-button

`sudo vim /etc/systemd/logind.conf`

`HandlePowerKey=ignore`

