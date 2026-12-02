# TouchShare

Send any file between Android devices by touching them together - no NFC chip needed.

**Custom NFC** = BLE proximity (RSSI) + accelerometer tap sync + 19 kHz ultrasound.

## How a transfer works (Xender-style, Bluetooth replaces the QR code)
1. Touch -> receiver opens a Bluetooth LE (L2CAP) control link to the sender.
2. Sender shows its offer; receiver accepts.
3. Sender builds a Wi-Fi network and sends its REAL name/password over the Bluetooth link:
   - main mode: Android local-only hotspot (receiver gets one "Connect" prompt)
   - first fallback: Wi-Fi Direct group
4. Receiver joins and connects to the sender's local TCP server (one-time token).
5. Files stream over TCP (64 KB chunks, CRC32 + ack per file). If both Wi-Fi methods fail, files go over Bluetooth.

Technical details are only in the in-app "Troubleshooting log" (copy button).

## Build
Push to GitHub -> Actions -> "Build TouchShare APK" -> artifact `touchshare-apk`. Requires Android 10+.

## Known limits
- No resume after an interrupted transfer. Keep both screens on (the app keeps them on during a transfer).

## Changes in this build (Android 15 -> Android 10 fix attempt)
- Receiver now tells the sender whether it supports 5 GHz. If the sender's hotspot is 5/6 GHz only and the receiver is 2.4 GHz only, the hotspot is skipped and Wi-Fi Direct is used straight away.
- Wi-Fi Direct group is first requested on 2.4 GHz (falls back to the system default if the phone refuses).
- Troubleshooting log now records: hotspot band/security, whether the receiver can see the hotspot (and at what MHz), receiver 5 GHz support.
- Wi-Fi Direct join now runs peer discovery before connecting (it never did), logs every P2P request result and the peers it sees, and waits 12s instead of 9s.
- Harmless "p2p action failed, reason=2" lines from cleanup calls are no longer logged.
