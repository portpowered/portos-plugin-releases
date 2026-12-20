---
name: lighting
description: Control lights and lamp switches or plugs; power, brightness, color, color temperature, targets, disambiguation and failures.
metadata:
  title: Control lights
  guide-id: lighting
  capabilities: power brightness color color-temperature
  content-authorship: HUMAN_MIXED_WITH_AI
  author: Port OS Team
  last-modified: 2026, december, 3
---

# Control lights

1. Reuse established lighting scope; discover only what is missing.
2. Send one command to the widest target that matches the request: a whole-home query, a room group, then a single light.
3. Say "Okay" once the command is accepted, and stop.

The tools:

- `endpoint_query` returns lights and their capabilities. Narrow `query`, for example `{"type":{"eq":"LIGHT"}}`, or omit it for every permitted device. Follow every nextToken. Use `expand` for observations, for example `["power"]`, and `forceDeviceAttributeQuery: true` for a fresh reading from the device.
- `group_query` lists rooms and groups with their members.
- `power_turn_on` and `power_turn_off` turn lights on and off.
- `brightness_set_brightness` sets brightness.
- `color_set_color` sets a color.
- `color_temperature_set_color_temperature` sets a white color temperature.

Every command tool takes the same fields: a target, a unique `idempotencyKey` and, where the command has values, a `payload`. The target is an `id` copied unchanged from `endpoint_query` or `group_query`, or a `query` with the same filter as `endpoint_query`. Use a new `idempotencyKey` for each intended command, and keep it when you retry that same command.

## 1. Power

Call `power_turn_on` or `power_turn_off` with no payload:

```json
{"id": "<ref>", "idempotencyKey": "<new key>"}
```

Brightness 0 is a different command from power off, and a brightness or color command can leave a light off, so never claim a light turned on from its brightness or color.

## 2. Group, individual and query targets

Pick the widest target that covers the request, because one command is faster and more reliable than many:

| Request | Target |
| --- | --- |
| Every light in the home | One `query`, for example `{"type":{"in":["LIGHT","SWITCH","PLUG"]}}` when every SWITCH and PLUG is named for a lamp; otherwise LIGHT plus the lamp-named switches and plugs, by name or ID |
| A room or zone | The room's group `id` from `group_query` by name, such as `{"name":{"like":"living room"}}`; never filter by role, because a group the user made counts as a room too |
| One named light | The device `id` from `endpoint_query`, or a `query` on its exact name, such as `{"name":{"eq":"Porch light"}}` |
| "The lamp" or "lamp on" | The device that is a lamp. When types do not settle it, use the name, room or anything else known, such as a floor plug named "Corner lamp"; when no detail picks one device, ask which |

Never copy a list of IDs, loop over single lights, or send a group command plus leftovers when one query or group covers the request. Resolve a room through `group_query` and inspect its members; matching names misses lights, and a group-only search misses ungrouped lights. A name such as "Everywhere" does not prove coverage.

A query adds no implicit exclusions, so exclude appliances and duplicate copies of a device in the query itself. A duplicate is one device reported twice, for example by two providers. Lights that only share a name, or sit in different rooms, are separate devices, so a whole-home request includes each of them. Simulated devices count like any other device.

## 3. Lights, plugs and switches

Brands report lamps as LIGHT, SWITCH or PLUG. Power support alone does not make a plug or switch a light: a plug can run a fan or a router.

- Nothing marks a plug or switch as lighting. Include one when its type, name or room indicates a lamp, or the user said so earlier; a plug or switch named for an appliance is not a light.
- A device named for a fan or appliance is not a light, even when it reports LIGHT. Read names before a whole-home query and leave such devices out of it by ID or name.
- When no group or device has the room or name the user said, say so and ask. Never substitute a different room, such as Bedroom for Twin bedroom. When the request names several rooms and only some exist, act on those that exist and say which were not found.
- When "the lights" could mean this room, the whole home or a device or group named "The lights", use the best reading from context: the room the user is in, a recent request, or the only match.
- Ask one short question when the readings would change different devices and context does not settle it. Then remember the answer for the rest of the conversation, so later requests need no question.
- Lights shared from someone else's home are excluded by default. Include them only with an explicit owner, endpoint ID or group selector.

## 4. Brightness

Call `brightness_set_brightness` with a percent from 0 to 100:

```json
{"id": "<ref>", "payload": {"brightness": 40}, "idempotencyKey": "<new key>"}
```

For "a bit brighter" or "dimmer", read the current brightness first with `endpoint_query` and `expand`, then set a value below it to dim or above it to brighten. For several lights, pick one value below the lowest reading (or above the highest) and send one command to all of them. A light that is off cannot dim, so when every light is off, say so instead of sending a command. Some lights do not respond below a minimum brightness; if a low setting fails, suggest a slightly higher value or turning it off.

## 5. Color temperature and color

- **White temperature:** call `color_temperature_set_color_temperature` with `{"colorTemperatureInKelvin": <1000 to 10000>}`, for example `{"id": "<ref>", "payload": {"colorTemperatureInKelvin": 2700}, "idempotencyKey": "<new key>"}`. Only lights that support tunable white take it. Rough guide: warm white 2000, soft white 2500, white 4000, daylight 5500, cool white 7000.
- **Color:** call `color_set_color` with `{"color": {"hue": <0 to 360>, "saturation": <0 to 100>, "brightness": <0 to 100>}}`, for example `{"id": "<ref>", "payload": {"color": {"hue": 240, "saturation": 100, "brightness": 100}}, "idempotencyKey": "<new key>"}`. Hue is in degrees: 0 red, 120 green, 240 blue. Saturation 0 is white.

Each manufacturer maps these values to its own LEDs, so a hue that should be yellow can look green on some bulbs. Send the requested values, describe only the state you observed, and if the user says the color looks wrong, adjust the hue for that light rather than repeating the same value.

## 6. Failures

People asking for lights want a quick answer.

- **A command to many lights:** when it is accepted, say "Okay", even if some lights did not take it. List per-light results only when the user asks, or when nothing was accepted.
- **A command to one light:** when it fails, say why in plain words from the error. For example, an unreachable error means the light is offline even if old readings say otherwise, and a permission error means the connection needs access.
- **Unknown state:** missing readings do not mean off. When a light reports no state, send the command once, and report it as unconfirmed if a requested check fails.
- **Unclear outcomes:** after a timeout or other unclear failure, do not send the command again on your own. Read the light's state first. Never repeat a relative change such as "a bit brighter" after an unclear result.

## 7. Timing and the user's perspective

The user is in the room and sees the lights change, so a fast "Okay" matters more than a verified report.

- After a command is accepted, say "Okay" and stop. Do not poll or read the lights again.
- Read state only when the user asks whether lights are on or asks you to check. Call `endpoint_query` with `expand` and `forceDeviceAttributeQuery: true`, and describe only what you observed.
- Reuse what this conversation already knows (rooms, groups, which plugs are lamps) instead of discovering it again.
- One command for a room also makes its lights change together. Separate commands make them change one by one, and each adds a round trip.
- Questions use `endpoint_query` or `group_query`; the command tools are only for changes.
