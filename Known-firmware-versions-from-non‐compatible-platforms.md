If a profile doesn't already exist for CloudCutter, and it is not on the [known patched firmware](https://github.com/tuya-cloudcutter/tuya-cloudcutter/wiki/Known-Patched-Firmware), it may be missing because it belongs to a non-compatible platform module.  The following is a list of known common firmware versions belonging to other modules.  Matching a firmware version here doesn't guarantee your device matches, as firmware versions are not unique, but it could be a hint you need to check/verify.  This list is not definitive, just more commonly known devices.

## ESP8266

| Firmware Version | Firmware Class | Devices |
|---|---|---|
| 1.0.1 | cuco_sw2_america_adjust | Gosund Plugs |
| 1.0.3 | HYS_01_089_SOCKET | Teckin Plugs |
| 1.0.9 | oem_esp_plug | Plugs / Switches |
| 1.0.9 | esp_common_raw_lowper | Battery TuyaMCU devices |
| 1.1.0 | esp_common_raw_lowper | Battery TuyaMCU devices |
| 1.1.0 | oem_esp_plug | Plugs / Switches |
| 1.1.1 | oem_esp_plug | Plugs / Switches |
| 1.1.1 | oem_esp_hlw8032_2plug_kuke | Energy Monitoring Double Plugs |
| 1.1.2 | oem_esp_dltj | Energy Monitoring Plugs |
| 1.1.4 | oem_esp_dltj | Energy Monitoring Plugs |
| 1.1.5 | oem_esp_switch | Relays / Switches |
| 1.1.6 | oem_esp_dltj | Energy Monitoring Plugs |
| 1.1.7 | oem_esp_dltj | Energy Monitoring Plugs |
| 1.6.1 | oem_esp_light | Bulbs / Lights |
| 2.1.9 | oem_tuya_irbox | IR Repeaters |
| 3.1.1 | esp_common_e2s | Garage Door Openers |
| 3.1.4 | esp_common_raw | TuyaMCU Devices |
| 3.3.8 | oem_esp_light_tuya | Bulbs / Lights |
| 3.3.30 | oem_esp_light_tuya | Bulbs / Lights |
| 3.3.31 | oem_esp_light_tuya | Bulbs / Lights |

## Realtek RTL8720CM

| Firmware Version | Firmware Class | Devices |
|---|---|---|
| 1.2.17 | oem_rtl8720cm_dynamic_gateway_light_ty | Ceiling Lights with Bluetooth Gateway |
| 1.4.2 | oem_rtl8720cm_gw_plug | Zigbee/Bluetooth Gateway |
| 1.15.3 | oem_rtl8720cm_gw_plug | Zigbee/Bluetooth Gateway |
| 1.17.5 | oem_rtl8720cm_gw_plug | Zigbee/Bluetooth Gateway |

## Beken T1 (BK7238)

Note: while these are technically Beken, they may not be supported by any tooling or alternative firmware as it is a different platform
| Firmware Version | Firmware Class | Devices |
|---|---|---|
| 0.0.5 | oem_t1_irbox_mol_ty | Universal IR Repeater |
| 0.0.8 | otem_t1_slide_strip_ty | RGBIC Light Strips |
| 1.0.0 | otem_t1_slide_strip_ty | RGBIC Light Strips |
| 1.0.0 | oem_t1_plug | Energy Monitoring Plug |
| 1.0.1 | t1_common_user_config_ir_ty | Universal IR Repeater |
| 1.0.2 | oem_t1_plug | Energy Monitoring Plug |
| 1.0.2 | oem_t1_irbox_mol_ty | Universal IR Repeater |
| 1.0.2 | oem_t1_slide_strip_ty | RGBIC Light Strips |
| 1.0.2 | oem_t1_cutout_self_switch | Circuit Breakers |
| 1.0.3 | oem_t1_cutout_self_switch | Circuit Breakers |
| 1.0.5 | oem_t1_switch | Switches & Relays |
| 1.0.6 | oem_t1_slide_strip_ty | RGBIC Light Strips |
| 1.0.6 | oem_t1_light_ty | Bulbs |
| 1.0.9 | oem_t1_light_ty | Bulbs |
| 1.0.10 | oem_t1_strip_ty | LED Strips |
| 1.0.11 | oem_t1_light_ty | Bulbs |
| 1.0.13 | oem_t1_light_ty | Bulbs |
| 1.0.13 | oem_t1_slide_strip_ty | RGBIC Light Strips |
| 1.0.14 | oem_t1_strip_ty | LED Strips |
| 1.0.17 | oem_t1_light_ty | Bulbs |
| 1.0.21 | oem_t1_light_ty | Bulbs |
| 1.0.23 | oem_t1_light_ty | Bulbs |
| 1.0.28 | oem_t1_slide_strip_ty | RGBIC Light Strips |
| 1.0.37 | oem_t1_slide_strip_ty | RGBIC Light Strips |
| 1.0.43 | oem_t1_light_ty | Bulbs |
| 1.0.50 | oem_t1_slide_strip_ty | RGBIC Light Strips |
| 1.0.51 | oem_t1_light_ty | Bulbs |
| 1.0.76 | oem_t1_light_ty | Bulbs |
| 1.0.81 | oem_t1_light_ty | Bulbs |
| 1.1.0 | oem_t1_cutout_self_switch | DIN Rail Breakers |
| 1.1.1 | oem_t1_irbox_mol_ty | Universal IR Repeater |
| 1.1.4 | oem_t1_plug | Energy Monitoring Plug |
| 1.1.4 | oem_t1_switch | Switches & Relays |
| 1.1.6 | oem_t1_plug | Energy Monitoring Plug |
| 1.1.8 | oem_t1_plug | Energy Monitoring Plug |
| 1.1.8 | oem_t1_cutout_self_switch | DIN Rail Breakers |
| 1.1.9 | oem_t1_switch | Switches & Relays |
| 1.2.1 | oem_t1_irbox_mol_ty | Universal IR Repeater |
| 1.2.3 | oem_t1_switch | Switches & Relays |
| 1.2.5 | oem_t1_switch | Switches & Relays |
| 1.2.13 | oem_t1_switch | Switches & Relays |
| 3.0.22 | t1_common_user_config_ty | TuyaMCU devices |

## Beken T3 (BK7236)

Note: while these are technically Beken, they may not be supported by any tooling or alternative firmware as it is a different platform
| Firmware Version | Firmware Class | Devices |
|---|---|---|
| 0.1.5 | oem_t3_plug | Energy Monitoring Plugs |
| 3.0.41 | bk7236_video_lock_ty | Door Locks |

## Lightning LN882H

| Firmware Version | Firmware Class | Devices |
|---|---|---|
| 1.0.0 | LN882H_1ao7dahkgqvvqtpx | RGBCT Bulbs |
| 1.0.0 | ele_plug_s138b | Plugs |
| 1.0.0 | rm_plug1elp_qmygh48d7dckwrcx | Plugs |
| 1.0.4 | ln_elec_plug | Plugs |
| 1.0.5 | cuco_plug_sw5b | GHome SW5 Light Switch | 
| 1.1.3 | cuco_plug_sw5b | GHome SW5 Light Switch |
