# Notifications

The **notification agent** (`/opt/LenovoLegion/LenovoLegion-Agent`) shows what the daemon tells as notifications of
the desktop (KDE Plasma, GNOME, mako, quickshell, … – any server of `org.freedesktop.Notifications`), **also when the
application is not running**. It runs in the session of every user: XDG autostart
`/etc/xdg/autostart/lenovo-legion-agent.desktop` starts it at the login.

## What it shows

| Category | When | Default |
|---|---|---|
| Power mode | Fn+Q or the firmware changed the power mode | on |
| Power mode set by another program | not the application or Fn+Q (e.g. the power profiles of the desktop at the login); its button sets the previous mode again, the daemon does not change it back | on |
| Keyboard | the keyboard lighting changed by Fn+Space or the backlight keys | on |
| Camera | the camera switch | on |
| Fn lock | Fn+Esc | on |
| Touchpad / Windows key | the touchpad or the Windows key locked / unlocked | on |
| Logo light | the logo light switched | on |
| Power adapter | the charger connected / disconnected | **off** |
| Profile | a profile loaded by the automatic switching (a warning when some settings were not applied) | on |
| Low wattage adapter | a power adapter which can not supply the full power (e.g. USB-C) | on |

Only the categories your notebook supports are offered. The changes of the keys and of the firmware are short and
not kept in the history of the notification server; a profile and the power adapter stay longer. Changes made in the
application, over D-Bus or by a profile are not told (you made them).

The agent also tells on its own:

- **the daemon is not running** (stopped or failed, also at the login): the notification stays until the daemon runs
  again, then *runs again* replaces it. A restart of the daemon is not reported, neither the shutdown of the system.
- **restart needed after an update**: the daemon or the kernel modules run in another release than the agent (an
  update was installed, the system was not restarted); told once.

A notification of a category replaces the previous one while it is still shown (several automatic profile loads in a
row show the last one); after it disappeared the next one is a new notification.

At the login the notification server of the desktop may start later than the agent (e.g. a shell which is not started
by D-Bus): a notification waits for it, at most 1 minute.

## Settings

In the application under **Settings → Notification Agent**:

- **Desktop notifications** switches the agent off for your user: it writes the standard override
  `~/.config/autostart/lenovo-legion-agent.desktop` with `Hidden=true` (the agent then exits and is not started at the
  login).
- The categories below it (`~/.config/LenovoLegion/notifications.conf`, read at every notification, no restart
  needed).

## Troubleshooting

No notifications at all:

```bash
pgrep -a LenovoLegion-Agent                          # runs in your session?
cat ~/.config/autostart/lenovo-legion-agent.desktop  # Hidden=true: switched off in Settings
tail ~/.local/state/LenovoLegion/LenovoLegion-Agent.log
busctl --user status org.freedesktop.Notifications   # the notification server of the desktop
```

- Not running: log out and in again, or start `/opt/LenovoLegion/LenovoLegion-Agent` (it runs only once per user).
- The log says *waits for the notification server*: the desktop has no notification server running.
- A category missing: it is switched off in Settings, or the notebook does not report that change.

The events come from the D-Bus signals `Event` and `EventAction` (with a button) of the daemon, see [[D-Bus]]; your own widgets and scripts can listen to
it too.
