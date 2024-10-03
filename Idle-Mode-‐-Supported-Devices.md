# List of devices that support idle/bypass charging mode

## Blackview
- Blackview A90: /proc/mtk_battery_cmd/current_cmd 0::0 0::1

## Google
- Pixel 7 Pro: gcpm/constant_charge_current_max 3450000 0
- Pixel 8 Pro (Husky): gcpm/constant_charge_current_max 5940000 0

## Motorola
- Moto G4 Play: battery/charging_enabled 1 0


## Xiaomi
- Mi 9 Lite: battery/charging_enabled 1 0
- Mi 9T / Redmi K20: battery/charge_control_limit 0 battery/charge_control_limit_max
- Mi 10T Pro: battery/charge_control_limit 0 battery/charge_control_limit_max
- Mi MIX 2S: battery/constant_charge_current_max 3300000 0
- POCO X5 5G: /sys/class/qcom-battery/input_suspend 0 1
- Redmi Note 8 Ginkgo: battery/charging_enabled 1 0


