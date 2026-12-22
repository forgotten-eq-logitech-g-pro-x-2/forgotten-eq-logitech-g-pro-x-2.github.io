# Forgotten EQ: Logitech G PRO X 2 LIGHTSPEED

Deleted your EQ preset in G HUB, but your headset still sounds right? This page reads the EQ values out of the headset so you can enter them again.

**Use it here: https://forgotten-eq-logitech-g-pro-x-2.github.io** (Chrome or Edge on a computer)

It is one HTML file. There is nothing to install, and it never changes your EQ.

## Before you start

- **Keep the headset on.** The active EQ may be lost when it turns off.
- **Quit G HUB** from the system tray. It may load a different EQ onto the headset.
- **Don't save a new EQ** until you have written down the old one.

## How to use it

1. Plug in the LIGHTSPEED USB dongle. Bluetooth and the 3.5 mm cable won't work.
2. Open [the site](https://forgotten-eq-logitech-g-pro-x-2.github.io) in **Chrome or Edge** on a computer. You can also download `index.html` and open that.
3. Click **Read headset EQ**, choose **PRO X 2 LIGHTSPEED**, then click **Connect**.
4. Take a screenshot of the result.
5. Open G HUB, create a new preset, and enter the gain for each band.

## What the results mean

| Slot | Meaning |
|---|---|
| `0x00` | The EQ the headset is using right now |
| `0x80` | The EQ saved in the headset's memory |

Example result:

| Band | Gain |
|---|---|
| 80 Hz | +10 dB |
| 240 Hz | +3 dB |
| 750 Hz | -3 dB |
| 2200 Hz | +1 dB |
| 6600 Hz | +2 dB |

If every band shows 0 dB, that slot holds a flat EQ.

## Limits

- It reads what is on the headset **now**. It can't bring back an EQ that has been overwritten.
- The headset gives only the values, not the preset's name.
- It works with the dongle that has USB ID `046d:0af7`. Other versions are not supported.
- It has been tested on one real headset so far.

## Troubleshooting

| Problem | Try this |
|---|---|
| The headset isn't in the list | Check that the dongle is plugged in |
| "No reply" | Turn the headset on and wait for it to connect |
| "This browser cannot talk to USB devices" | Use Chrome or Edge, not Firefox |
| Something else | Open **Raw data** on the page and include it in an issue |

## How it works

The page uses [WebHID](https://developer.mozilla.org/en-US/docs/Web/API/WebHID_API) to talk to the dongle over Logitech's "Centurion" protocol. It finds the headset's onboard EQ feature (`0x0636`) and calls its read function (`0x10`) for each slot. The write function (`0x20`) is blocked in the code.

Everything runs in your browser. The page makes no network requests.

## Credits

The protocol details come from the work of [Solaar](https://github.com/pwr-Solaar/Solaar) and [HeadsetControl](https://github.com/Sapd/HeadsetControl).

This is an unofficial project, not affiliated with or endorsed by Logitech.
