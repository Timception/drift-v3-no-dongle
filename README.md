# Drift Keyboard V3 by Timception (BLE Version)  

![Drift Keyboard V3 by Timception](keymap-drawer/DriftJTK-HyperfusenoBG.png)

Firmware for the **Drift Keyboard V3 by Timception** with **ZMK Studio** enabled.  
You can customize your layout directly in [ZMK Studio](https://studio.zmk.dev)  

This version connects by **Bluetooth, with no dongle**. See [Bluetooth](#-bluetooth) for pairing.  

---

## ✨ Features
- ✅ Precompiled firmware builds ready to flash  
- ✅ ZMK Studio support (view & change keymaps live) 
- ✅ Simple reset/reflash procedure  

---

## 🔋 Battery Installation  
How to [install batteries](/battery/) and Charging.  

---

## 📶 Bluetooth

There is no dongle in this version. The **left half** talks to your computer, and the **right half** talks to the left half.  

### Pairing
1. Turn on both halves.  
2. Hold `Raise` and press `1` to choose Bluetooth profile 1.  
3. Open the Bluetooth settings on your device and connect to **Drift V3 BLE**.  

### Bluetooth keys
These are the default keys. Hold `Raise` and press:  

| Key | What it does |
|-----|--------------|
| `1` to `5` | Switch to Bluetooth profile 1 to 5 (one device per profile) |
| `Esc` | Clear the pairing on the current profile |
| `` ` `` | Clear the pairings on **all** profiles |

If you clear a pairing, also remove **Drift V3 BLE** from that device's Bluetooth settings before you pair again.  

---

## 🔄 Reflashing Instructions

Your keyboard already has firmware installed, you usually don’t need to reflash.  
But if you want to update to the latest build, here’s how to do it:

> [!IMPORTANT]
> Only use the firmware from **this** repository. The dongle version's firmware will not work without a dongle.  

1. **Download the latest firmware**  
   - Download **[drift-v3-ble.zip](https://github.com/Timception/drift-v3-no-dongle/raw/main/precompiled-firmware/drift-v3-ble.zip)**.  

2. **Unzip the file**  
   - Inside you’ll find three `.uf2` files:  
     - `drift_left_central.uf2` → Left half firmware  
     - `drift_right.uf2` → Right half firmware  
     - `settings_reset-nice_nano__zmk-zmk.uf2` → Settings Reset firmware (needed to clean both halves before new firmware)  

3. **Flash the reset firmware on the left half**  
   - Plug in the **left half**.  
   - Double-click the **reset button** near the power switch. A new drive should appear on your computer.  
   - Drag `settings_reset-nice_nano__zmk-zmk.uf2` into the new drive and wait for it to finish.  

4. **Flash the reset firmware on the right half**  
   - Repeat step 3 with the **right half**.  

5. **Flash the left half with new firmware**  
   - Plug in the **left half** and double-click reset.  
   - Drag `drift_left_central.uf2` into the drive.  

6. **Flash the right half with new firmware**  
   - Plug in the **right half** and double-click reset.  
   - Drag `drift_right.uf2` into the drive.  

7. **Reconnect the halves**  
   - Unplug both halves and make sure both are turned on.  
   - Press the reset button once on each half, at about the same time, so they find each other.  

8. **Pair with your computer again**  
   - The reset firmware clears your Bluetooth pairings.  
   - Remove **Drift V3 BLE** from your computer's Bluetooth settings, then follow the [pairing steps](#pairing) above.  

9. ✅ You’re done!  
    - Plug the **left half** into your computer with USB.  
    - Download [ZMK Studio](https://zmk.studio/download), or open the [ZMK Studio](https://studio.zmk.dev) app online to see your Drift keyboard.  
    - Now you can view and customize your keys to your heart's content.  

10. **Useful Links for further tinkering:**  
    - More information on all the different [keys and keycodes](https://zmk.dev/docs/keymaps/list-of-keycodes)  
    - ZMK's guide to [Bluetooth](https://zmk.dev/docs/features/bluetooth)  
    - A more detailed keymapper by [Nick Coutsos](https://nickcoutsos.github.io/keymap-editor/).  

---

## Quickstart Guide   
  - [1.	How to change your keys with Nick Coutsos' Keymapper](/docs/change-keys/) - Detailed guide on how to change your keys the most customizable way. In step 1, fork [this repository](https://github.com/Timception/drift-v3-no-dongle), not the one linked in the guide.  

---

## 📸 Keymaps
The default layout is shown here:  

Each layer starting with the default/base:  
![Keymap](keymap-drawer/drift.svg)  


---

## Acknowledgments & Licensing  

This project makes use of code and ideas from the following repositories:  
- [ZMK Firmware](https://github.com/zmkfirmware) (MIT License) - Zephyr™ Mechanical Keyboard (ZMK) Firmware  
- [leafflat/sai44](https://github.com/leafflat/sai44) (MIT License) – Dongle code reference  
- [englmaxi/zmk-dongle-display](https://github.com/englmaxi/zmk-dongle-display) - Dongle display  
- [caksoylar](https://github.com/caksoylar/keymap-drawer) (MIT License) - Keymap Drawer  
- [badjeff/zmk-behavior-key-press-lip](https://github.com/badjeff/zmk-behavior-key-press-lip) - LIP Key Press Behavior  

All third-party code remains under their original licenses.  

---

- The PCB is not open source, but you could [contact me](https://www.instagram.com/majin.keyboards) if you would like a pair, that would really help me out :)  





