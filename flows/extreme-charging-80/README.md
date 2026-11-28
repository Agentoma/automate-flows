# Extreme Charging &lt;80%

Plugging in your Pixel below 80% turns on Android 17's Extreme Charging by setting the global setting `bodega_enabled` to `1`. The flow runs once per plug-in, waits 2 seconds, then writes that setting and loops back to the start.

This flow is built and running on my Pixel 11 Pro XL, but it has not been end-to-end tested yet. It has not fired on a plug-in below 80%.

## Requirements

- A Pixel on Android 17 with `bodega_eligible=1`
- [LlamaLab Automate](https://llamalab.com/automate/)

You can check eligibility over ADB:

```bash
adb shell settings get global bodega_eligible
```

`1` means the toggle exists on your build.

## One-time permission

Automate needs a one-time grant to change system settings. Connect the phone over USB or wireless debugging, then run:

```bash
adb shell pm grant com.llamalab.automate android.permission.WRITE_SECURE_SETTINGS
```

That grant covers the main profile. Run the flow from the main profile.

## Build the flow

Create a new flow in Automate named **Extreme Charging &lt;80%**, then add these four blocks and wire them as below. After the last block, loop back to the first.

1. **Power source plugged** — When changed, any source.
2. **Battery level** — 0–79, Immediately.
3. **Delay** — 2 seconds.
4. **System setting set** — Global, name `bodega_enabled`, value `1`. Type the value as an fx text expression.

Wiring:

- Block 1 **YES** → block 2. Block 1 **NO** loops back to block 1 (or sits until the next change, depending on how you wire "when changed").
- Block 2 **YES** → block 3. Block 2 **NO** loops back to block 1.
- Block 3 **OK** → block 4.
- Block 4 **OK** loops back to block 1.

## Battery optimization

Set Automate's battery use to **Unrestricted** (Settings → Apps → Automate → App battery usage). Otherwise Android can put the app to sleep and the flow will miss a plug-in.

## Caveats

- Built on a Pixel 11 Pro XL. The setting key is `bodega_enabled` on this Android 17 build; the name may vary by build.
- Confirm `bodega_eligible=1` before you rely on this.
- Not end-to-end tested. The first real test is the next plug-in below 80%.
