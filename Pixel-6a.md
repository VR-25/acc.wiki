Edit 2023-08-12: do not use below, it's outdated. check telegram for latest.



Charging switch: `/sys/devices/platform/google,charger/charge_start_level 0 1`

Tested by Snuupy on Pixel 6a, Android 12.1.0 (July patch)

Logs:

```
130|bluejay:/ # acc -t /sys/devices/platform/google,charger/charge_start_level 0 1

This may take a while... ⏳
Ensure the charger is plugged �
Terminated
Hang on...
  switch: - (N/A)       current: -5mA (Idle)
  switch: - (0) current: -2073mA (Charging)

/sys/devices/platform/google,charger/charge_start_level 0 1
  switch: off (1)       current: 9mA (Idle)
  switch: on (0)        current: -1327mA (Charging)
  Switch works ✅
- battIdleMode=true
```

Other ones do not have `battIdleMode`, this includes all the ones tested by default on `acc -t`:

```
1/12: /sys/devices/platform/google,charger/charge_stop_level 100 5
  switch: off (5)	current: 223mA (Discharging)
  switch: on (100)	current: -1190mA (Charging)
  Switch works ✅
- battIdleMode=false


5/12: main-charger/current_max 2200000 0
  switch: off (0)	current: 234mA (Discharging)
  switch: on (2200000)	current: -2070mA (Charging)
  Switch works ✅
- battIdleMode=false

7/12: usb/current_max 2200000 0
  switch: off (0)	current: 202mA (Discharging)
  switch: on (2200000)	current: -929mA (Charging)
  Switch works ✅
- battIdleMode=false


9/12: main-charger/current_max 2200000 50000
  switch: off (100000)	current: 432mA (Discharging)
  switch: on (2200000)	current: -2062mA (Charging)
  Switch works ✅
- battIdleMode=false

11/12: usb/current_max 2200000 50000
  switch: off (50000)	current: 298mA (Discharging)
  switch: on (2200000)	current: -990mA (Charging)
  Switch works ✅
- battIdleMode=false

```