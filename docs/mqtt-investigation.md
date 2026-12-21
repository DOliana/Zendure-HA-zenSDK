# MQTT battery reads: investigation

## Status

This is an investigation, not an implemented or tested MQTT integration. The target device is a SolarFlow 1600 AC; its exact variant and firmware still need confirmation. No MQTT messages from this device have been captured yet.

The goal is to read battery data through an external MQTT broker, such as Mosquitto, while keeping local REST commands for writing settings. MQTT battery reads should not make periodic HTTP requests to the battery. REST and MQTT read configurations should be alternatives, with common helpers, calculated entities, automation, and REST write commands shared where possible.

## Existing configuration

The [English package](../Global%20(EN)%20Integration/packages/zendure_gielz1986_global.yaml) and [Dutch package](../Dutch%20(NL)%20Integration/packages/zendure_gielz1986_nl.yaml) each contain:

- A battery `rest:` resource polling `/properties/report` every second, with many sensors calculated directly from the response's `properties` and `packData`.
- A separate HomeWizard P1 `rest:` resource polling `/api/v1/data` every second. The home-energy sensor prefers a configured alternative sensor, but that does not stop HomeWizard polling.
- A GitHub release REST sensor polling once per hour, and `rest_command:` actions that write to the battery's `/properties/write` endpoint.

The automation and dashboard use the existing sensor entity IDs. For example, REST writes use the serial-number sensor, and battery power is calculated from several properties in the same response. A replacement needs to preserve the expected entity IDs, units, meanings, and availability behavior; simply changing the URL is not sufficient.

Separating battery REST reads does not automatically disable HomeWizard or GitHub REST reads, and keeping REST writes means HTTP traffic is still possible when commands run. Making HomeWizard polling optional remains a separate requirement.

## MQTT findings

[Zendure's zenSDK documentation](https://github.com/Zendure/zenSDK) describes configuring a device to connect to a local MQTT broker through `HA.Mqtt.SetConfig`. It also says the user-configurable MQTT client supports plain MQTT, not TLS. Protect that connection with a trusted, isolated network and suitable broker access controls; do not expose it directly to the internet. Firmware and local API requirements should be checked against the current documentation before changing the device configuration.

The zenSDK README does not define a complete MQTT telemetry contract. The [Zendure Home Assistant integration's MQTT driver](https://github.com/Zendure/Zendure-HA/blob/main/custom_components/zendure_ha/zendure/driver.py) handles these topic patterns, where the leading slash is significant:

| Topic | Observed use in that integration |
|---|---|
| `/<product-id>/<device-id>/properties/report` | Incoming property reports. |
| `/<product-id>/<device-id>/properties/read/reply` | Incoming response to a property read. |
| `/<product-id>/<device-id>/properties/energy` | Incoming energy report, handled separately for some devices. |
| `iot/<product-id>/<device-id>/properties/read` | Outgoing read request; the integration sends `{"properties":["getAll"]}` when connecting. |

These are implementation evidence, not proof that every topic or property is available on the target firmware. The same driver also handles device registration and other messages; a broker alone may not provide every response a device expects. Verify the device's actual behavior before relying on direct package-only subscriptions.

The integration processes individual fields in `properties` and battery entries in `packData`. Reports may be partial: a [reported issue](https://github.com/Zendure/Zendure-HA/issues/1278) describes a different model omitting battery values from MQTT reports. Do not assume each MQTT message is equivalent to a complete REST response.

Home Assistant's [MQTT sensor configuration](https://www.home-assistant.io/integrations/sensor.mqtt/) uses a `state_topic`; its [schema](https://github.com/home-assistant/core/blob/dev/homeassistant/components/mqtt/config.py) validates that as a topic, not a template. A runtime input helper cannot simply be substituted into `state_topic`. A future package may instead use a YAML-configured topic, MQTT discovery, or another verified approach; the choice is not yet made.

## Safety and compatibility questions

- Determine how to combine partial updates without clearing valid values, mixing stale fields into calculated power, or silently replacing missing readings with zero.
- Establish how quickly the device publishes each control-critical value, including after startup, reconnect, mode changes, and a REST write. The automation runs every five seconds, so update timing matters.
- Detect device disconnection and stale or missing values. Ensure automatic control and REST writes do not continue using old readings when the battery or broker is offline.
- Confirm how the device serial number is obtained for REST writes, since the current sensor reads the top-level `sn` from the HTTP response.
- Check battery-pack ordering, per-pack values, and all entity IDs and units against the existing English and Dutch packages. Preserve compatibility with existing dashboards, automations, and any documented proxy use.
- Define startup, retained-message, broker restart, and recovery behavior. Do not treat a retained message as proof that the battery is currently online.
- Install only one battery read configuration at a time; loading REST and MQTT variants together could create duplicate entities or conflicting IDs.

## Data needed to continue

1. Confirm the exact model variant, firmware version, and Home Assistant version. Set up a local broker and connect Home Assistant and the battery using the [official instructions](https://github.com/Zendure/zenSDK); do not share broker credentials.
2. Before testing changes in behavior, put the battery in a safe state and ensure automatic control is not issuing commands. Observe the device and use its normal controls if needed.
3. In Home Assistant's MQTT integration, use **Configure → Listen to a topic**. Start with `/#` if the device topic is unknown, then narrow the listener to the battery's topic. The listener may show other devices or sensitive information.
4. Capture several consecutive battery report messages with their topic names and timestamps, including startup/reconnection and normal updates. If available, include a complete report, partial updates, and reports after a safe mode or power change. Note the message intervals, whether messages are retained, and what happens when the device disconnects and reconnects.
5. Redact serial numbers, device IDs, IP addresses, tokens, credentials, and unrelated devices before sharing. Keep the structure, field names, representative values, and consistent placeholders for the same identifier so the message sequence remains understandable.

Use the captured data to implement and test the selected read backend, including missing fields, stale data, reconnects, and REST writes. Validate on a real device before enabling automatic control.
