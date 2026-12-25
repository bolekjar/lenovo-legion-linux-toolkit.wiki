# D-Bus

The daemon offers its settings on the **system bus** for widgets, scripts and other applications:

| | |
|---|---|
| Name | `io.github.bolekjar.LenovoLegion` |
| Object | `/io/github/bolekjar/LenovoLegion` |
| Policy | `/usr/share/dbus-1/system.d/io.github.bolekjar.LenovoLegion.conf` |

- **Reading** (properties, `Get`, signals) is allowed to everybody.
- **Changing** (`Load`, `Save`, `SetPowerProfile`, `Set`) is allowed to root and the members of the group `legion`,
  the same as the GUI. Others get `org.freedesktop.DBus.Error.AccessDenied`.
- A change made over D-Bus goes the same way as a change in the GUI: the values are checked by the daemon, the active
  profile is checked and **the GUI shows the change at once**. Changes made in the GUI, by Fn+Q or by the automatic
  switching are announced on D-Bus too.
- The properties announce their changes by `org.freedesktop.DBus.Properties.PropertiesChanged`.

## Interfaces

### io.github.bolekjar.LenovoLegion.Profiles

| Member | Signature | |
|---|---|---|
| `ActiveProfile` | property `s` | the profile loaded or saved last while its settings are still set, empty = none |
| `Profiles` | property `as` | names of the saved profiles |
| `Load(name)` | method `s` | loads a saved profile |
| `Save(name, description)` | method `ss` | saves the current settings as a profile |
| `Delete(name)` | method `s` | deletes a saved profile (also from the rules of the automatic switching); an error when it does not exist |
| `ProfileLoaded(name, reason, skipped)` | signal `ssas` | a profile was loaded (by a client or by the automatic switching), `skipped` = settings not applied |
| `ActiveProfileChanged(name)` | signal `s` | |

### io.github.bolekjar.LenovoLegion.Power

| Member | Signature | |
|---|---|---|
| `PowerProfile` | property `s` | `quiet`, `balanced`, `performance`, `extreme`, `custom` |
| `SupportedPowerProfiles` | property `as` | the power profiles of this notebook |
| `OnBattery` | property `b` | |
| `LowWattageAdapter` | property `b` | a power adapter which can not supply the full power (e.g. USB-C) |
| `SetPowerProfile(name)` | method `s` | an error when the profile is not supported or needs the charger |
| `PowerProfileChanged(name)` | signal `s` | also by Fn+Q |

### io.github.bolekjar.LenovoLegion.Data

Every setting and value of the GUI by its **data type**, as JSON (the protobuf message of the data type, the field
names of the `.proto` files in `LenovoLegion/LenovoLegion-PrepareBuild`).

| Member | Signature | |
|---|---|---|
| `DataTypes` | property `as` | the data types offered (`CPU_POWER`, `GPU_POWER`, `FAN_CURVE`, `CPU_FREQUENCY`, `OTHER`, …) |
| `Get(type)` | method `s` → `s` | the current data as JSON |
| `GetWith(type, request)` | method `ss` → `s` | the data with the request message of the type as JSON: `HW_MONITORING` `{"history":true}` (the history of the charts), `NVIDIA_NWML` `{"power_history":true}`, `RGB_CONTROLLER` `{"request_flags":4095}` (also the state of every LED; `Get` gives everything else), `GPU_RUNTIME_PM` `{"processes":true}` (the processes which hold the discrete GPU, only for root and the group `legion`), `NVIDIA_NWML` `{"processes":true}` (their video memory while the GPU is awake) |
| `Set(type, json)` | method `ss` | **only the fields to change**; the daemon checks them as a change in the GUI: values out of the range or not supported now are skipped, the other ones set, and the skipped ones are the error of the reply |
| `Changed(type)` | signal `s` | the data of the type changed (any client, Fn+Q, the automatic switching, a profile) |

`Get` shows exactly the structure `Set` takes. Read-only fields (ranges, descriptions) are ignored by `Set`.

### io.github.bolekjar.LenovoLegion.Notifications

| Member | Signature | |
|---|---|---|
| `Event(category, kind, title, text)` | signal `ssss` | what the user should see; `kind` is `info` or `warning`, a new event of a category replaces the previous one |
| `EventAction(category, kind, title, text, action, label)` | signal `ssssss` | the same with a button `label`; `action` `power-profile:<name>`: the notification agent sets the power profile by `Power.SetPowerProfile` |
| `Notify(kind, title, text)` | signal `sss` | only a profile loaded by the automatic switching and a low wattage power adapter (older clients) |

Categories of `Event`: the changes made by the keys or the firmware – `power-mode` (Fn+Q, the firmware), `keyboard`
(Fn+Space, the backlight keys), `camera` (the camera switch), `fn-lock` (Fn+Esc), `key-lock` (touchpad, Windows key),
`logo` (logo light), `charger` (power adapter connected / disconnected) – and `profile` (loaded by the automatic
switching), `adapter` (low wattage power adapter). Changes made by a client (the GUI, D-Bus, a profile) are not
announced. `EventAction` with `power-mode-external`: another program set the power mode (not the daemon, not Fn+Q, e.g.
the power profiles of the desktop at the login); the daemon does not change it back, the button offers the previous
mode.

## Examples

`busctl` needs the signature of the arguments after the method (`s` = string, `ss` = two strings, …), see
`busctl introspect io.github.bolekjar.LenovoLegion /io/github/bolekjar/LenovoLegion`.

```bash
SVC=io.github.bolekjar.LenovoLegion
OBJ=/io/github/bolekjar/LenovoLegion
IF=io.github.bolekjar.LenovoLegion

# power profile
busctl get-property $SVC $OBJ $IF.Power PowerProfile
busctl call $SVC $OBJ $IF.Power SetPowerProfile s quiet

# profiles
busctl get-property $SVC $OBJ $IF.Profiles Profiles
busctl call $SVC $OBJ $IF.Profiles Load s Gaming

# any data type as JSON (readable with jq)
busctl --json=short call $SVC $OBJ $IF.Data Get s CPU_POWER | jq -r '.data[0]' | jq

# change only one value: the long term power limit (Custom mode), the fan full speed
busctl call $SVC $OBJ $IF.Data Set ss CPU_POWER '{"cpu_ltp_limit":{"current_value":80}}'
busctl call $SVC $OBJ $IF.Data Set ss FAN_OPTION '{"full_speed":{"current_value":true}}'

# watch all changes and notifications
busctl monitor $SVC
```

Python (`dbus-next`):

```python
import asyncio, json
from dbus_next.aio import MessageBus
from dbus_next import BusType

async def main():
    bus = await MessageBus(bus_type=BusType.SYSTEM).connect()
    node = await bus.introspect('io.github.bolekjar.LenovoLegion', '/io/github/bolekjar/LenovoLegion')
    obj = bus.get_proxy_object('io.github.bolekjar.LenovoLegion', '/io/github/bolekjar/LenovoLegion', node)

    power = obj.get_interface('io.github.bolekjar.LenovoLegion.Power')
    data = obj.get_interface('io.github.bolekjar.LenovoLegion.Data')

    print(await power.get_power_profile())
    print(json.loads(await data.call_get('CPU_POWER')))

    data.on_changed(lambda type: print('changed:', type))
    await asyncio.Event().wait()

asyncio.run(main())
```

## Notification agent

The notification agent is a client of the signal `Event`, see [[Notifications]] for all it shows and its settings.

`/opt/LenovoLegion/LenovoLegion-Agent` runs in the session of every user (XDG autostart
`/etc/xdg/autostart/lenovo-legion-agent.desktop`, started at the login) and shows as notifications of the desktop,
**also when the application is not running**:

- the changes made by the keys or the firmware: power mode (Fn+Q), keyboard lighting, camera, Fn lock, touchpad /
  Windows key, logo light, power adapter (off by default) – short notifications, not kept in the history,
- a profile loaded by the automatic switching (a warning when some settings were not applied),
- a low wattage power adapter,
- **the daemon is not running** (stopped or failed); the notification stays until the daemon runs again, then
  "runs again" replaces it. A restart of the daemon is not reported.

Switch it off in **Settings → Notification Agent → Desktop notifications** (per user: it writes the standard override
`~/.config/autostart/lenovo-legion-agent.desktop` with `Hidden=true`), the categories below the switch
(`~/.config/LenovoLegion/notifications.conf`, read at every notification). Its log is
`~/.local/state/LenovoLegion/LenovoLegion-Agent.log`.

## Troubleshooting

**The name is missing** (`busctl status io.github.bolekjar.LenovoLegion` fails), the log of the daemon says
`D-Bus: the name … can not be owned`: the policy file is missing. Install the package again or copy the file and reload
the bus:

```bash
sudo cp LenovoLegion/LenovoLegion-Daemon/io.github.bolekjar.LenovoLegion.conf /usr/share/dbus-1/system.d/
sudo busctl call org.freedesktop.DBus /org/freedesktop/DBus org.freedesktop.DBus ReloadConfig
sudo systemctl restart lenovo-legion-daemon
```

The daemon and the GUI work also without D-Bus (the GUI talks to the daemon by its own socket).

**`AccessDenied`**: your user is not in the group `legion` (`groups`; log in again after it was added).
