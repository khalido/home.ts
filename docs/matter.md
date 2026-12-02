# Matter

Not built ([#4](https://github.com/khalido/home.ts/issues/4)). The first device is a Tapo L535E colour bulb, Matter over Wi-Fi (KO, 2026-12). When it comes, the plan is a `matter` connector that talks WebSocket to a Matter server on the Pi, with Google Home staying the main controller. This page holds what we found, so the next session starts from it.

## The words

- **Matter** is the language: standard device types (light, plug, temperature sensor) and their attributes, so one controller reads any brand. Buy for the Matter logo.
- **Thread** is one radio Matter runs over: a low-power mesh, right for battery sensors. Wi-Fi and Ethernet are the others. A Thread logo alone does not mean Matter.
- A **Thread border router** links the Thread mesh to the home network: recent eeros, Nest Hub 2nd gen and Max, Nest Wifi Pro, Apple TV 4K, HomePod mini. Mains-powered Thread devices (bulbs, plugs) also extend the mesh.
- A **fabric** is one controller's set of devices and keys: Google Home's, Apple Home's, ours.

## Security: who can control a device

Being on the LAN is not enough. A new device carries a setup code (a QR code or 11 digits). Commissioning uses it once to prove you hold the device, then gives the device an operational certificate for that fabric. From then on it obeys only controllers holding that fabric's certificate, over encrypted sessions. The setup code is spent once commissioned; adding a second controller needs a fresh one-time code from a controller already on the device (multi-admin). The standard asks every device to hold at least 5 fabrics; removing one leaves the others alone.

## How this house would run it

1. **Google Home is the main controller.** Commission every device in the Google Home app first, so voice and the app keep working.
2. **The Pi joins as a second admin.** In Google Home, open the device's pairing window ("Linked Matter apps & services"), get the one-time code, and commission it into our fabric.
3. **Our controller talks straight to the device** over IPv6 on the LAN; Thread devices through a border router. No cloud. It reads attributes and subscribes to changes (a sleepy sensor pushes; never poll it).
4. **The fabric's keys live with the controller**, on the Pi, in a file. The library stores no keys, so the library never holds them.

## How the library would talk Matter

| Option                                                            | What                                                                                                                                                                                                          | For                                                                                                                                                                                                                               | Against                                                                                      |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| **matterjs-server**, a WebSocket client in the library (the plan) | The Open Home Foundation's [Matter server](https://github.com/matter-js/matterjs-server) on the Pi (`npx matter-server` or its Docker image, port 5580, `/ws`); a `matter` connector speaks its WebSocket API | Home Assistant's own Matter server since app 9.0 (June 2026), so the device quirks get fixed there. Keys stay in the server's `--storage-path`, not in our code. WebSocket is a web standard: the connector stays runtime-neutral | One more process on the Pi. Beta, not CSA re-certified. Its API is shaped for Home Assistant |
| matter.js in-process                                              | [matter.js](https://github.com/project-chip/matter.js) as a controller inside chota                                                                                                                           | No extra process                                                                                                                                                                                                                  | Node-only code, UDP and mDNS in the consumer; chota owns fabric storage and every quirk      |
| python-matter-server                                              | The old Home Assistant server                                                                                                                                                                                 |                                                                                                                                                                                                                                   | End of life: 8.1.2 was its last release                                                      |

The Hue bridge can expose its lights over Matter. Don't use it: Home Assistant advises against it too, since the native Hue API (the hue connector) does more.

## The server's WebSocket API

From matterjs-server's `docs/websockets_api.md` and `docs/cli.md` on main, read 2026-12-03 (npm `matter-server` 1.6.1). Not yet run against a device.

- **Connection:** `ws://host:5580/ws`, JSON text frames. The server first sends `server_info` (`fabric_id`, `schema_version` 15, `wifi_credentials_set`, `bluetooth_enabled`, …).
- **Request:** `{ message_id, command, args }`. **Reply:** `{ message_id, result }` or `{ message_id, error_code, details, reason? }`. Codes: 0 unknown, 1 commission failed, 2 interview failed, 3 node not ready, 4 not resolving, 5 no such node, 7 SDK error, 8 invalid arguments, 9 invalid command. A commissioning `reason` is `not-discovered`, `passcode-mismatch`, `invalid-payload`, `attestation-rejected`, `timeout` or `other`.
- **Big numbers:** node and fabric ids can pass 2^53 and come as bare JSON numbers, so parse with a bigint-safe parser. The repo's `@matter-server/ws-client` package already does.
- **Commands we need:** `start_listening` (returns every node; events follow on that connection; send it again after each reconnect), `commission_with_code { code, network_only: true }` (an `MT:` QR string or the 11-digit manual code; `network_only` because a shared device is already on the network, no Bluetooth), `device_command { node_id, endpoint_id, cluster_id, command_name, payload }`, `read_attribute { node_id, attribute_path }`, `remove_node`. The server subscribes to every node itself; `subscribe_attribute` is refused.
- **Events:** `{ event, data }`. `attribute_updated` is `[node_id, "endpoint/cluster/attribute", value]`; `node_added` and `node_updated` carry the whole node; `node_removed` the id. A node going offline or back is `node_updated` with `available`. After a server restart a node is unavailable until it first reports, and that report comes as `node_updated`, not `attribute_updated`.
- **Attributes** are keyed `"endpoint/cluster/attribute"` in decimal, as `"1/6/0"`.

| Cluster             | Attributes                                                                                       | Commands                                                                                                                                                                                                  |
| ------------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| OnOff 6             | 0 OnOff                                                                                          | `on`, `off`, `toggle`, payload `{}`                                                                                                                                                                       |
| LevelControl 8      | 0 CurrentLevel (1–254)                                                                           | `moveToLevelWithOnOff { level, transitionTime }`                                                                                                                                                          |
| ColorControl 768    | 0 CurrentHue, 1 CurrentSaturation, 3 CurrentX, 4 CurrentY, 7 ColorTemperatureMireds, 8 ColorMode | `moveToHueAndSaturation { hue, saturation, transitionTime, optionsMask: 0, optionsOverride: 0 }`, `moveToColorTemperature { colorTemperatureMireds, transitionTime, optionsMask: 0, optionsOverride: 0 }` |
| BasicInformation 40 | 1 VendorName, 3 ProductName, 5 NodeLabel, 15 SerialNumber, 18 UniqueID                           | none                                                                                                                                                                                                      |

Command and payload names are camelCased by the server. The attribute ids for ColorControl and BasicInformation are the Matter spec's, unverified against a device.

- **CLI:** `npx matter-server --port 5580 --storage-path <dir> --listen-address 127.0.0.1`. The default binds every interface and there is no auth, so the listen address is not optional. Bluetooth stays off unless `--bluetooth-adapter` or `--ble-proxy` is given. `--primary-interface` names the interface for mDNS.
- **Sharing from Google Home:** the bulb's settings, Linked Matter apps & services, Link apps & services, which shows a pairing code. How long it lasts is unverified (sources say 3 to 15 minutes): keep the screen open while the server commissions.
- **Tapo reports, community only:** slow level transitions on Matter Wi-Fi bulbs ([home-assistant/core#113775](https://github.com/home-assistant/core/issues/113775)); commissioning failures, one fixed by turning off 5 GHz; a bulb dropping offline. None found in the matter.js trackers.

## Network

From Home Assistant's notes, which hold for any controller:

- IPv6 enabled on the Pi (link-local is enough; no IPv6 internet or DHCPv6 needed), and IPv6 multicast passing freely.
- One flat network: Wi-Fi Matter devices, border routers and the Pi on the same LAN or VLAN. Multicast "optimisation", IGMP snooping and client isolation break discovery.
- Wi-Fi Matter devices commission on 2.4 GHz.
- Commissioning needs a phone (Android 8.1+, iOS 16+) close to the device: it uses Bluetooth only to pair.

## First steps

1. Pair the Tapo bulb in Google Home.
2. On the Pi: `npx matter-server --storage-path ~/.local/state/matter --listen-address 127.0.0.1`, under Bun first, Node if that fails. Check that IPv6 is on.
3. Share the bulb from Google Home with a one-time code; commission it through the server's WebSocket API with a throwaway script.
4. Read and switch it; restart the server and read again (keys and node ids survive).
5. Then decide the connector: its state is per-device attributes by Matter device type, `iot_class` `local_push`.

## Sources

- [Home Assistant: Matter](https://www.home-assistant.io/integrations/matter/): commissioning, sharing from Google Home, border routers, network requirements, troubleshooting.
- [Home Assistant: the Matter upgrade](https://www.home-assistant.io/blog/2026/06/23/the-matter-upgrade-youve-been-waiting-for/): Matter Server 9.0 on matter.js.
- [matter-js/matterjs-server](https://github.com/matter-js/matterjs-server) (Apache-2.0), [matter-js/python-matter-server](https://github.com/matter-js/python-matter-server) (end of life), [project-chip/matter.js](https://github.com/project-chip/matter.js) (Apache-2.0).
- [Google: supported Matter device types](https://developers.home.google.com/matter/supported-devices).
