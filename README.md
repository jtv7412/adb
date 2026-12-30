# Remote Control of an Android TV via Tailscale and ADB

A practical guide to connecting an Android TV / Google TV to an AI assistant or a remote computer, so it can control navigation and playback without being on the same local network.

The idea in short:

- **Tailscale** creates an encrypted private network between the TV and the controlling device.
- **ADB** sends navigation and playback commands to the TV over that private network.
- **ADB Auto-Enable** keeps the ADB port fixed and starts it automatically after reboot.
- Optionally, a small **Accessibility Listener** app reports the currently focused UI element, so the assistant knows where it is without repeated screenshots.

> This guide is written so a human or an AI assistant can read it and understand the whole setup. Adjust names and addresses for your device.

---

## Important security warning

- **Never expose the ADB port (5555) to the internet.** ADB gives broad control over the device.
- Keep it reachable only inside your private Tailscale network or a trusted local network.
- Never share WireGuard keys, pairing codes, or passwords in any file or chat.
- Any command that changes the system, apps, launcher, or network must be explained before it runs: what will change, what the risk is, and how to roll back.
- **Never disable the stock launcher.** Disabling it can prevent the TV from booting and force a factory reset.
- Before any network, DNS, or VPN change, make sure the rollback method does not depend on the same connection you are changing.

---

## Requirements

1. An Android TV or Google TV.
2. A Tailscale account.
3. A computer, server, or assistant with:
   - Tailscale installed and joined to the same private network (tailnet).
   - Android Platform Tools, including `adb`.
4. **Developer options** and **Wireless debugging** enabled on the TV.

---

## Step 1: Install Tailscale on the TV

1. Install the **Tailscale** app from Google Play on the TV.
2. Sign in with the same Tailscale account.
3. Approve the VPN request.
4. In the Tailscale admin console, confirm the TV appears as a device and note its `100.x.y.z` address.

If the TV UI has no **Always-on VPN** setting, you can enable it via ADB after pairing:

```bash
adb shell settings put secure always_on_vpn_app com.tailscale.ipn
adb shell settings put secure always_on_vpn_lockdown 0
```

- `lockdown 0` means if Tailscale stops, the TV does not lose internet access.
- To roll back:

```bash
adb shell settings delete secure always_on_vpn_app
```

> This is a system-settings change. Explain the risk and rollback first, and get explicit approval from the TV owner.

---

## Step 2: Pair wireless ADB the first time

On the TV:

`Settings → System → About → tap Build 7 times` to enable Developer options, then:

`Settings → System → Developer options → Wireless debugging → Pair device with pairing code`

The TV shows an IP address, a pairing port, and a 6-digit code. From the computer:

```bash
adb pair <TV_IP>:<PAIRING_PORT>
# enter the pairing code when prompted
adb connect <TV_IP>:<DEBUG_PORT>
adb devices
```

Notes:

- The pairing port is different from the connection port; the TV shows each separately.
- Pairing codes are temporary. Do not save or publish them.
- The first pairing usually requires both devices on the same local network. Once Tailscale works, later connections go through the `100.x.y.z` address.

---

## Step 3: Fixed ADB port with ADB Auto-Enable

The problem: the Wireless debugging port changes every time, so the assistant cannot reconnect on its own after a reboot.

The solution: **ADB Auto-Enable** (`com.tpn.adbautoenable`) switches ADB to a fixed port, usually `5555`, and starts it automatically at boot.

1. Download the app from its official GitHub source and verify the file checksum before installing.
2. Install it as a regular app.
3. Pair with it once from inside the app.
4. Grant the **Secure Settings** permission if it asks.
5. Enable the fixed-port switch and choose `5555`.
6. Test: reboot the TV, open nothing, and try connecting:

```bash
adb connect 100.x.y.z:5555
adb devices
adb shell getprop ro.product.model
```

If the connection succeeds with no intervention, the setup is self-sustaining.

> A fixed port means any device on the same local network can attempt to connect. Keep the network trusted, and never forward the port from the router to the internet.

---

## Step 4: Basic control commands

```bash
# Connect
adb connect 100.x.y.z:5555

# Remote buttons
adb shell input keyevent 19   # Up
adb shell input keyevent 20   # Down
adb shell input keyevent 21   # Left
adb shell input keyevent 22   # Right
adb shell input keyevent 23   # OK / Enter
adb shell input keyevent 4    # Back
adb shell input keyevent 3    # Home
adb shell input keyevent 85   # Play/Pause
adb shell input keyevent 87   # Next
adb shell input keyevent 88   # Previous
adb shell input keyevent 24   # Volume up
adb shell input keyevent 25   # Volume down

# Open an app
adb shell monkey -p <package.name> -c android.intent.category.LAUNCHER 1

# Open a URL inside a specific app
adb shell am start -a android.intent.action.VIEW -d "<URL>" <package.name>

# Foreground app
adb shell dumpsys activity activities | grep -m1 topResumedActivity

# Current playback state
adb shell dumpsys media_session | grep -m1 "state=PlaybackState"

# Screenshot
adb shell screencap -p /data/local/tmp/screen.png
adb pull /data/local/tmp/screen.png ./screen.png
```

Example packages:

- SmartTube: `org.smarttube.stable`
- Official YouTube for TV: `com.google.android.youtube.tv`
- Tailscale: `com.tailscale.ipn`
- ADB Auto-Enable: `com.tpn.adbautoenable`

Example: search in SmartTube and play the first result:

```bash
adb shell am start -a android.intent.action.VIEW \
  -d "https://www.youtube.com/results?search_query=QUERY" \
  org.smarttube.stable
sleep 4
adb shell input keyevent 23
```

---

## Step 5 (optional): Know the focused element without screenshots

Screenshots are slow and expensive. The alternative: a small Accessibility app that writes the currently focused element's name to the system log, which the assistant reads over ADB.

Safe app specifications:

- A regular app, not a system app.
- **No internet permission.**
- No actions or gestures; local logging only.
- Logs `TYPE_VIEW_FOCUSED` events with the package name and element text.
- Easy to disable or uninstall for a full rollback.

After installing and enabling it in Accessibility settings, or via ADB with the TV owner's approval, read the latest focus event:

```bash
adb shell 'logcat -d | grep MuseTvA11y | grep TYPE_VIEW_FOCUSED | tail -1'
```

Notes from experience:

- Works well in the stock launcher and native apps, and reports the focused video title in SmartTube.
- WebView-based apps may not send useful focus events.
- The assistant does not receive a live stream; it reads the log when checking.
- Important rule: when the focused element matches the target, **press immediately and stop**. Do not keep scanning buttons, because extra arrow presses can move the video seek bar instead of reaching the button.

---

## Operating rules for the assistant

1. **Navigation and playback only**, unless the TV owner explicitly requests a specific named change.
2. Never press a button unasked, and stop immediately when told to stop.
3. Announce visible actions before taking them: opening an app, installing, or taking a screenshot.
4. Before any system/app/launcher/network command: state the exact scope, the risk, and the rollback, and get explicit approval.
5. Never disable the stock launcher, core Google services, SystemUI, or any package carrying the TV's name.
6. Try alternative launchers as regular apps first, and keep the stock launcher enabled as a fallback.
7. Verify current state before claiming what is playing; a stale screenshot can be wrong because autoplay moves to another video.
8. If stuck or taking too long, take a screenshot instead of guessing blindly.
9. From the Google TV Home screen, press **Down** first to enter the apps row before moving Right, or you will cycle through movie cards.
10. Watch for ads in official YouTube before running settings sequences.

---

## Troubleshooting

### `error: closed` or device `offline`

ADB connections drop often. Try:

```bash
adb kill-server
adb connect 100.x.y.z:5555
adb devices
```

If you use a local forwarder on a port such as `127.0.0.1:15555`, restart it after killing the ADB server.

### Cannot connect after reboot

- Confirm Tailscale is running on the TV and set as Always-on VPN.
- Confirm ADB Auto-Enable is enabled with port `5555`.
- Connect to the Tailscale address (`100.x.y.z`), not the local address.

### Large file transfers to the TV arrive corrupted

Some TVs have bandwidth limits or small storage, and a large transfer can arrive with the correct size but corrupted content.

- Always verify MD5 before installing.
- Split large files into small parts (around 2 MB).
- Transfer each part, concatenate only the intended parts, verify the checksum, and re-transfer missing parts.

### TV internet speed is slow

- Ask about the source of the number first: a speed test (Ookla) is different from video playback quality.
- Check the Wi-Fi link:

```bash
adb shell dumpsys wifi | grep -iE "SSID|frequency|RSSI|link speed"
```

- If the Wi-Fi link is fast but downloads are slow, the problem is usually the router, the ISP, or a speed limit assigned to the TV, not the wireless link itself.

---

## Full rollback

1. Disable the Accessibility service and uninstall the listener app if installed.
2. Uninstall ADB Auto-Enable or disable its fixed-port option.
3. Remove the Always-on VPN setting:

```bash
adb shell settings delete secure always_on_vpn_app
```

4. Sign out of Tailscale on the TV or remove the device from the Tailscale admin console.
5. Turn off Wireless debugging in Developer options.

After that, no remote access to the TV remains.

---

## Final setup summary

- The TV is joined to the private Tailscale network, and Tailscale starts automatically.
- ADB is available on fixed port `5555` inside the private network only.
- The assistant connects without the TV owner opening anything or supplying a new port.
- Control is limited to navigation and playback; any system change needs explicit approval with the risk and rollback explained first.
