# BLE Unplugged Captures

Bluetooth LE packet captures (`.pcapng`) used as teaching material in the **BLE Unplugged Expert tier** course. Each file is a real over-the-air capture recorded with the Nordic nRF Sniffer following two BleuIO Standard dongles. Open any `.pcapng` in Wireshark to inspect the protocol layer.

The course (which contains the prose walkthroughs that explain what each capture shows) is at https://learn.novelbits.io/courses/ble-unplugged. The captures are released here as a standalone reference.

## What's in this repo

| File | Lesson | Teaches |
|---|---|---|
| `13-03-advertising.pcapng` | M13.3 Capturing Advertising Packets | ADV_IND, ADV_NONCONN_IND, SCAN_REQ/SCAN_RSP exchange |
| `13-04-connection-establishment.pcapng` | M13.4 Capturing Connection Establishment | CONNECT_IND + LL setup handshake (Version, Feature, Length) |
| `13-05-read-write.pcapng` | M13.5 Capturing Read and Write Operations | ATT Read/Write Request/Response opcodes |
| `13-06-notifications.pcapng` | M13.6 Capturing Notifications and Indications | CCCD writes + Handle Value Notification |
| `13-08-full-lifecycle.pcapng` | M13.8 Capture Exercise: Full Lifecycle | Complete Bluetooth LE session lifecycle |
| `14-03-conn-param-negotiation.pcapng` | M14.3 Connection Parameter Negotiation | LL_CONNECTION_UPDATE_IND with Instant field |
| `14-04-read-write-trace.pcapng` | M14.4 Tracing a Read/Write Cycle | GATT operation latency at the connection-event boundary |
| `14-05-notification-subscription.pcapng` | M14.5 Tracing Notification Subscriptions | CCCD subscription writes paired to value-handle notifications |
| `14-06-just-works-pairing.pcapng` | M14.6 Capturing Just Works Pairing | LESC SMP flow + LL encryption start |
| `14-07-numeric-comparison.pcapng` | M14.7 Capturing Passkey and Numeric Comparison | LESC Numeric Comparison + AuthReq MITM flag |
| `15-01-sniffer-at-correlation.pcapng` | M15.1 Correlating Sniffer and AT Command Output | AT-command-to-PDU correlation methodology |
| `15-01-sniffer-at-correlation-timeline.txt` | M15.1 (companion) | AT command timestamps for the correlation capture |

## How to use these files

1. Install Wireshark (4.x) from https://www.wireshark.org.
2. Download the `.pcapng` file for the lesson you're working through.
3. Open it in Wireshark (`File > Open`).
4. Apply the display filters the lesson recommends to navigate to specific PDUs.

You don't need any of the BleuIO or Raytac sniffer hardware to read these captures. The hardware is only required if you want to record your own. The captures here are the same ones the course's lesson prose references frame-by-frame.

## Hardware fingerprint (for reference)

- **Sniffer**: Raytac MDBT50Q-RX (nRF52840) running Nordic nRF Sniffer firmware 4.1.1
- **Two BleuIO Standard dongles**: firmware 2.7.9.78
- **Central MAC**: `40:48:fd:e5:37:91`
- **Peripheral MAC**: `40:48:fd:ea:e4:88`
- **ATT MTU** in connection captures: 512 (BleuIO default)

## Versioning and re-captures

Captures may be regenerated as the course evolves. Each release is tagged. If the lesson prose references specific frame numbers or timestamps, those will match the release the lesson links against.

- **Release `v1.0`**: initial public release. All 11 captures.

## License

Captures are released under CC0. Use freely for any purpose, commercial or otherwise. The lesson prose, video walkthroughs, and course materials remain proprietary to Novel Bits and are accessible via the course at https://learn.novelbits.io.
