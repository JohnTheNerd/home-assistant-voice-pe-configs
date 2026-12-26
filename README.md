# Home Assistant Voice PE configs

[Voice Incubator](https://github.com/OHF-Voice/firmware-voice-incubator) runs on the Voice PEs. The shared [ESPHome package](voice-pe-incubator.yaml) imports the upstream board configuration and components directly. The Morgan app supplies the Hey Morgan wake model and timer sound. The earlier [Assist package](voice-pe-additions.yaml) remains available for devices still using it.

## ESPHome Device Builder

1. Publish the shared YAML at the root of this repo on `master` before using the room examples. Copy the two files in [components/](components/) to the same relative paths under the Builder configuration directory, usually `/config/esphome/`. Preserve existing unrelated files. If either path is already in use, resolve the conflict first.
2. Use the room YAML as the final device configuration. Set `encryption_key` in Builder's Secrets. The native API and OTA share this key. The examples use one secret across rooms, so anyone who obtains that key can control and update all of them. For isolation use a distinct secret reference per device.
3. All rooms use `wifi_ssid` and `wifi_password` in Builder. After changing a Wi-Fi secret, rebuild and install on each PE while the previous network is still reachable. Preserve any room-specific Wi-Fi or static IP settings. If mDNS cannot reach a device, set `wifi.use_address` to its current IP in Builder.
4. Validate and install one device first. Confirm its HA area, wake detection, playback and a short timer before rolling out further. Set the satellite addresses in the Incubator app if discovery cannot cross networks.

## Migrating an existing PE

The room examples assume encrypted OTA is ready. For a planned key rotation on a trusted network, the first wireless install needs the current key under `ota` → `encryption` → `old_key`. Remove that reference once the new key works. During a rename, target the device's current address. Password-based firmware needs a different migration. Follow the [ESPHome OTA guide](https://esphome.io/components/ota/esphome/#enabling-encryption-on-an-existing-device) before switching. Keep old credentials private.

## Firmware updates

Choose **Install → Wirelessly** in Builder. The examples check this repo's `master` branch. The shared package checks upstream `main` for both `devices/voice-pe.yaml` and the Git components. The two checkout operations are independent. To reproduce a rollout exactly, set `incubator_ref` to a tested upstream commit SHA. With `refresh: 0s`, validation also checks GitHub.

The upstream YAML declares a local component directory. ESPHome 2026.12.2 checks that the two local Python entry points exist before loading the later Git source. The local files deliberately fail if selected. The firmware implementation comes from upstream. Recheck this ordering on ESPHome upgrades.

The Morgan app and HA integrations update separately. The Incubator satellite connection on TCP 6055 carries plaintext audio and controls. Restrict access to trusted hosts.
