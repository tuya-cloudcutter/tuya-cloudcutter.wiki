# FAQ

* [How do I find out what firmware version my device has?](#how-do-i-find-out-what-firmware-version-my-device-has)
* [My device gets stuck after DHCP, what can I do?](#my-device-gets-stuck-after-dhcp-what-can-i-do)
* [How do I put my device into slow-blink AP mode?](#how-do-i-put-my-device-into-slow-blink-ap-mode)
* [I'm not sure what module is in my device, how do I find out?](#im-not-sure-what-module-is-in-my-device-how-do-i-find-out)
* [What is the difference between cutting and flashing](#what-is-the-difference-between-cutting-and-flashing)
* [Can I uncut a device and connect it back to Tuya?](#can-i-uncut-a-device-and-connect-it-back-to-tuya)
* [I have already cut my device, but it is not working as expected, what should I do?](#i-have-already-cut-my-device-but-it-is-not-working-as-expected-what-should-i-do)
* [What is the difference between a profile and a schema?](#what-is-the-difference-between-a-profile-and-a-schema)
* [I plan to use a 3rd party firmware, do I need to worry about device schemas?](#i-plan-to-use-a-3rd-party-firmware-do-i-need-to-worry-about-device-schemas)
* [I have flashed an incorrect firmware and my device no longer responds, what can I do?](#i-have-flashed-an-incorrect-firmware-and-my-device-no-longer-responds-what-can-i-do)
* [I have a lot of the same device to flash, how can I make the process easier?](#i-have-a-lot-of-the-same-device-to-flash-how-can-i-make-the-process-easier)
* [Tuya-CloudCutter stops my DNS, but then fails to download docker images or profile data, how can this be resolved?](#tuya-cloudcutter-stops-my-dns-but-then-fails-to-download-docker-images-or-profile-data-how-can-this-be-resolved)
* [What custom firmware options are available?](#what-custom-firmware-options-are-available)
* [I have flashed a 3rd party firmware, how can I configure my device?](#i-have-flashed-a-3rd-party-firmware-how-can-i-configure-my-device)
* [I received a gateway mismatch message, but it appears to be correct, what can I do?](#i-received-a-gateway-mismatch-message-but-it-appears-to-be-correct-what-can-i-do)
* [Can I use my device in Home Assistant after cutting without custom firmware?](#can-i-use-my-device-in-home-assistant-after-cutting-without-custom-firmware)
* [Why do RTL8710BN devices have two profiles for every version?](#why-do-rtl8710bn-devices-have-two-profiles-for-every-version)

## How do I find out what firmware version my device has?

The only currently known way is to pair your device with the SmartLife app (or whatever branded app your device uses), select the device, select the pencil icon (sometimes displayed as 3 dots instead) in the upper-right-hand corner, and select `Device Update`.  Do not worry, this will not automatically start an update, it will take you to a screen that will show one or two versions.  The `Main Module` version is what you need to know.

If your device instantly instructs you to update, you may not be able to see your current version, it may only show you the available version to update to.  You can only assume a lower version is currently installed.  It may be difficult to get to the pencil menu because of a prompt to update, but that Update Firmware button will take you to the same `Device Update` screen.

If your device is not supported by manufacturer and model, you may use this information to instead choose `By firmware version and name` where the version number must match, and if there are multiple, the name must best match the device function you are trying to update.  Please note this method is generally not recommended for cutting as the device may not have full functionality.  We generally only recommend this option for flashing 3rd party firmware.

---

## My device gets stuck after DHCP, what can I do?

If CloudCutter pauses after a device requests DHCP information, the device is having issues with your wireless network, or the timing of its availability.  CloudCutter first connects to the AP mode, sends a signal for the device to connect to the CloudCutter wireless network, then starts its AP to finish the exploit.  If the device tries to connect before the AP is ready to accept new connections, the Tuya device will wait 60 seconds before trying to connect again.  Some devices will only start the activation process if they connect on the first try, while most will try on their next connection.

- Keep CloudCutter running
- Put the target device back into pairing mode.  You should try to use slow-blink mode, as the instruction may be different for fast-blink mode, however you can try fast-blink mode as a last resort.
- Before opening the Smart Life app, please note for the best results, you should have the following permissions set for the app:
  - Network: Allow (you can change this when done if desired)
  - Location: *do NOT allow*
    - The reason for disallowing is because if it is allowed, Smart Life will try to connect to the network, and if it does, it tries to verify it has internet access, which the CloudCutter network will not have.  Without the permission, it will just have the ssid/password as text fields you can fill in manually.
  - Nearby Devices: Optional, useful for bluetooth/fast-blink mode, but slow-blink mode is recommended
- Open the Smart Life app on an Android or iOS app and follow these steps:
    - Click Add Device button or + button with Add device option
      - If asked for location access, hit close at the top if available, or continue then hit cancel on the pop-up asking to set, or the already set/ignore option depending on version/screen.
    - Manually add a device, no matter what device you have select either `Socket (Wi-Fi)`
    - When asked to enter wifi credentials, use:
        - SSID: `cloudcutterflash`
        - Password: `abcdabcd`
    - Select next until it asks you to select the indicator light or beep method, and select the slow blinking option.
        - If you are using a branded app, you may have to change the option in the upper right hand corner from `EZ Mode` to `AP Mode`
    - Depending on your version of the SmartLife app, the next parts may appear different;
        - If you get a screen to connect to the device's hotspot, open `Go to Connect` and connect to the device's `A-` prefixed hotspont, then return to the app.  If it gives you the option to `Confirm hot spot connection, next` at the bottom of the screen, choose that option.
        - If you immediately see a countdown timer, navigate to your phone's WiFi settings, and connect to the device's `A-` prefixed hotspot, then return to the app
- The device **_will not_** connect to the Smart Life app, **this is normal**.  The device has been cut, so it will no longer actually connect to Smart Life cloud services, but it should now re-connect to the CloudCutter AP and continue where it left off, including re-requesting DHCP information.  If all of this fails, you might consider seeking an older version of SmartLife from a reputable source (such as APKPure, no such option for IOS users) to complete this process, version 4.8.2 is known to work with these instructions.

Note, your phone may force you to connect to the `cloudcutterflash` AP in order to send the information to the device.  This is fine an will not harm anything, but you will see more unusual requests in your log as a result.

---

## How do I put my device into slow-blink AP mode?

First, it is important to distinguish that there are two Tuya pairing modes:
* `EZ Mode` which makes the device blink quickly, sometimes referred to smart pairing mode.
* `AP Mode` which makes the device blink slowly and broadcast a unsecured AP (ex: SmartLife-1A2B)

Every device must be put into `EZ Mode` before it can be put into `AP Mode`.  Most devices can be put into pairing mode in one of two ways:
* Devices with buttons: long press (press and hold) the primary button, usually the power or toggle button, until the device starts blinking
* Devices without buttons: power-cycle the device by turning them off for approximately one second, followed by on for approximately 1 second, a set number of times.  Usually this number is 3, but some device required 4 or 5, consult the instructions that came with your device.

Once a device is in `EZ Mode`, you must repeat the same process, and the device should switch to `AP Mode`
Some devices allow you to go straight to `AP Mode` by doing the off/on process 6 times without pausing, but some do not.

See https://support.tuya.com/en/help/_detail/K9hut3w10nby8 for more information.

If you are unsure of the reset procedure and the device already has a profile, you can view the profile at https://upk.libretiny.eu/ and search the input data for `rstnum`, which will indicate either how many times you must power cycle or how many seconds you must hold a button to switch between join modes.

---

## I'm not sure what module is in my device, how do I find out?

Tuya ships devices with many modules, with Beken, Realtek, and Espressif being the most common.  You can determine if your device is Espressif or Beken/Realtek by putting your device into `AP Mode` and getting the BSSID (note, not the SSID.  A BSSID is a MAC address in the form of ??:??:??:??:??:??) with a wifi analyzer and look it up with a mac address lookup database such as [macaddress.io](https://macaddress.io/).  If the address is not found or says the vendor company name is `Espressif Inc` the device is Espressif and not supported by Tuya-CloudCutter.  If the vendor company name is `Tuya Smart Inc`, the device is either Beken or Realtek.  There is currently no way to distinguish between the two by BSSID.

Beyond BSSID, the Tuya firmware version number may give a hint to which module is present.

Espressif and Realtek devices are not supported by Tuya-CloudCutter.

---

## What is the difference between cutting and flashing?

Cutting keeps the existing Tuya software/operating system on your device and lets you use the original functionality, with the exception that it will no longer connect to Tuya's cloud service at all.  You can use local alternatives to control your device such as [LocalTuya](https://github.com/rospogrigio/localtuya) or [TinyTuya](https://github.com/jasonacox/tinytuya).  Firmware flashing replaces the original firmware with the custom firmware you provide.  Currently [ESPHome via LibreTiny](https://docs.libretiny.eu/docs/projects/esphome/) and [OpenBK7231T_App](https://github.com/openshwprojects/OpenBK7231T_App) are viable options for Beken-based devices.

---

## Can I uncut a device and connect it back to Tuya?

No, cutting is permanent, as the secret values shared with Tuya are removed and cannot be recreated.  If that functionality no longer meets your needs, you may need to consider a 3rd party firmware instead.

---

## I have already cut my device, but it is not working as expected, what should I do?

You can cut a device as many times as you want with no repercussions.  However, flashing your device is permanent, and there is no easy way back.  You can try selecting any other device that shares the same profile with your device.  If there is only one available, and it does not work, 3rd party firmware flashing may be your only viable option.

---

## What is the difference between a profile and a schema?

A profile is something shared by a group of (but not all) devices.  A schema is usually specific to a device model.  The profile is the core of the exploit used by Tuya-CloudCutter, but the schema is what ensures you have proper local control for cut devices.  Several classes of devices may share a profile with similar devices (such as bulbs may share a profile with other bulbs, or plugs may share a profile with other plugs), but each device has a schema that instructs Tuya's firmware how to control the device, so even if two bulbs have the same features and profile, they may have different schemas.

---

## I plan to use a 3rd party firmware, do I need to worry about device schemas?

No, the schema is only relevant when cutting a device.  To flash a device that shares an existing profile, choose `By firmware version and name`.  It will first instruct you to choose a firmware version, then a manufacturer, then a model.  For firmware flashing, you may choose any manufacturer and model, it will not make any difference, only the firmware version matters.

---

## I have flashed an incorrect firmware and my device no longer responds, what can I do?

The only solution to a bad flash is to serial flash the device.  Once the device has been successfully OTA flashed once, it cannot be flashed by Tuya-CloudCutter again.

---

## I have a lot of the same device to flash, how can I make the process easier?

Unfortunately, only one device can be flashed at a time.  Tuya-CloudCutter has some input parameters that can make device selection quicker, but you must complete the process once with the normal input method (without needing more advanced instructions).  Once you have done one device, you can then use the `-p` parameter and the `-s` parameter if you are cutting or the `-f` parameter if you are flashing custom firmware.

`-p` is the slug of the device you wish to use.  This will match the name of the device directory in the `device-profiles` directory.  This will only be present after selecting the device once through the normal methods.

Cutting: `-s SSID PASSWORD` will pass your SSID and password in so you don't have to manually type it later.  If your SSID or PASSWORD contain spaces, you will need to quote each value.  Some special characters may need escaping.  If that is a problem, use the regular input mode instead.

Custom Firmware Flashing: `-f` is the filename (without any path, ex: `bk7231t_app.ota.ug.bin`) that exists in the `custom-firmware` directory.

---

## Tuya-CloudCutter stops my DNS, but then fails to download docker images or profile data, how can this be resolved?

Some Linux distributions use loop-back DNS queries, where they run their own DNS daemon on 127.0.0.1 and generate their own DNS resolver chain.  This is a bit outside of the scope for Tuya-CloudCutter to resolve on it's own, it will only do the bare minimum of making sure it can exploit DNS requests during the exploit process by asking to stop the current DNS daemon.  To work around this, you generally have two options:

1. Run Tuya-CloudCutter choosing `no` when requested to kill the service at port 53, let it build the docker image, then select your device mfg/make/firmware version, then cancel out with `CTRL+C` when it asks for device interaction.  Then run again, selecting `yes` to killing the service at port 53.
2. Add an external nameserver to your `/etc/resolve.conf` DNS configuration file.  This will likely be overridden the next time your DNS service starts back up.  Valid options may be `nameserver 1.1.1.1`, `nameserver 8.8.8.8`, or `nameserver 9.9.9.9`

After you complete the Tuya-CloudCutter process, you may need to restart your OS or DNS service to resume normal internet functionality.

---

## What custom firmware options are available?

There are custom firmware projects already available for BK7231 (*in alphabetical order*):

- [ESPHome](https://github.com/kuba2k2/libretuya-esphome), based on [LibreTiny core](https://github.com/kuba2k2/libretiny) / [docs](https://docs.libretiny.eu/docs/projects/esphome/) - ESPHome is a system to control your devices by simple yet powerful configuration files and control them remotely through Home Automation systems
- [OpenBK7231T_App](https://github.com/openshwprojects/OpenBK7231T_App) (OpenBeken) / [supported devices list](https://openbekeniot.github.io/webapp/devicesList.html), [Youtube flashing guides](https://www.youtube.com/playlist?list=PLzbXEc2ebpH0CZDbczAXT94BuSGrd_GoM), [Youtube tips and tricks](https://www.youtube.com/playlist?list=PLzbXEc2ebpH0I8m_Cfbqv1MTlQuBKYvlx), [docs](https://github.com/openshwprojects/OpenBK7231T_App/blob/main/docs/README.md) - Tasmota/Esphome replacement for new Tuya modules featuring MQTT and Home Assistant compatibility

If your app/project/firmware is not listed here, and you want it to be, this wiki is user editable, or open an issue and we will add it.

---

## I have flashed a 3rd party firmware, how can I configure my device?

For devices with direct matching profiles and schema, CloudCutter provides device configuration data if available, though not all devices provide that data.  This is a configuration conversion and is not guaranteed to work or may need some tweaking based on known device functionality.  Some devices may have multiple modules and different configurations.  These are meant to be used as templates and adjusting to match your exact device is left to you.

- [ESPHome UPK2ESPHome](https://libretiny-eu.github.io/upk2esphome/) provides a way to import an existing CloudCutter profile and generate a base template for the device.
- [OpenBK7231T_App Configuration Generator](https://openbekeniot.github.io/webapp/templateImporter.html) provides a tool to take CloudCutter device data and generate a template. You can also import CloudCutter device data directly in OpenBeken web app, see [youtube tutorial](https://www.youtube.com/watch?v=VDbaLR_0YWs) and [article](https://www.elektroda.com/rtvforum/topic3973669.html).

If you used a device that only matches profile, the pins may not match, and you may need to probe your device either physically or with a pin scanner such as [ESPHome Kickstart](https://github.com/libretiny-eu/esphome-kickstart) which lets you bind to pins on-the-fly to monitor device interaction.

If a CloudCutter device has no `device_configuration` section or has `user-config-ty`, `iot-config-ty`, or `common-ty` in the profile name, the device is likely TuyaMCU controlled and you must set up a TuyaMCU module on RX1/TX1 to control the device.

---

## I received a gateway mismatch message, but it appears to be correct, what can I do?

The issue stems from NetworkManager not properly clearing out AP profiles, and the message actually has line returns it it, which is why it is unable to match despite looking correct.  You can resolve this by either running with the `-r` parameter, which will reset NetworkManager and it's profiles, or you can remove the stale NetworkManager profiles in `/etc/NetworkManager/system-connections`

---

## Can I use my device in Home Assistant after cutting without custom firmware?

Yes, custom firmware is not required for usage in Home Assistant. After cutting you can install [LocalTuya](https://github.com/rospogrigio/localtuya) using HACS (Note, from HA Version 2026.11 HACS has been replaced by 'marketplace'). When done, you can add a new device by using the IP address of the device, the device id and the local key which you receive after cutting. If the plugin has an error with detecting DPS (the features of the device), you can try setting the "Manual DPS" option to _0_ for it to continue.

---

## Why do RTL8710BN devices have two profiles for every version?

RTL8710BN uses a dual-OTA slot layout, without mapping the active partition to a specialized memory mapping, meaning the execution addresses the exploits need are in different locations depending on which partition is active.  Most devices will only use one of the profiles provided, but devices that have received OTA updates, or devices that had a different factory starting partition.  If the version matches and one profile doesn't work, try the other.  If both do not work, it is the wrong profile for your device.
