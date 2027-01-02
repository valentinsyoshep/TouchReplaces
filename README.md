# TouchReplaces

> Replace and make easy the Repair Effect Portal Locker Attributte Chat Exp Sound with 1 plugin

**Author:** YoshepGaming · **Version:** 1.3.2 · **Server:** Spigot / Purpur 1.13+ (Purpur starts at 1.14)

One plugin, one `config.yml`, one `language.yml`.

## Features

| Feature | Description |
|---|---|
| Repair | Repair menu, free by permission or paid through Vault |
| Locker | Lock chests and other blocks, share them by command or GUI |
| Chat | Chat colors, `[item]`, chat clearing, filter |
| Effect | Give and clear potion effects |
| Portal | Portals with their own commands and permissions |
| Attribute | Permanent or temporary player attributes |
| Exp | Add, remove and set levels or exp |
| Sound | Play sounds to players, entities or coordinates |

## Install

1. Download the latest `.jar` from [Releases](../../releases).
2. Stop the server.
3. Disable the old scripts (Easy*.sk).
4. Put the `.jar` in `plugins/`.
5. Start the server and run `/touchreplaces version`.

**Optional:** Vault + an economy plugin, PlaceholderAPI, WorldGuard / RedProtect.

## Configuration

Files are in `plugins/TouchReplaces/`. Run `/touchreplaces reload` after editing.

| File | Content |
|---|---|
| `config.yml` | All settings, with comments |
| `language.yml` | All messages |
| `data.yml` | Portals, locks, chat colors. Do not edit while the server runs |

Updating does not overwrite existing files. Back up and delete `language.yml` to get the new English messages and help.

## Commands

Tab completion and help only show what the sender is allowed to use.
Full list: [Wiki](../../wiki).

## Locker

- `locker.auto-lock-on-place: true` locks blocks when placed; `false` requires `/lock`.
- Sneak + right click your block with an empty hand to open the whitelist GUI.
- `locker.disabled-worlds` lists worlds without locker for normal players.

## Placeholders

`%touchreplaces_<name>%` (requires PlaceholderAPI, registered automatically).

- `version`, `module_<feature>`
- `repair_price_hand`, `repair_price_all`, `repair_free_hand`, `repair_free_all`
- `locker_count`, `locker_mode`, `portal_count`
- `attribute_<attribute>`, `attribute_total_<attribute>`, `temp_count`, `temp_line_<n>`, `temp_time_<attribute>`, `temp_amount_<attribute>`
- `chat_color`, `chat_format`, `chat_muted`, `chat_mute_time`, `chat_warnings`, `color_used`, `format_used`
- `exp_level`, `exp_total`, `exp_to_level`, `effect_count`, `effect_time_<effect>`
- `sound_volume`, `sound_pitch`

Legacy aliases: `%touchatb_temp_...%`, `%chatcolor_color_used%`, `%chatcolor_format_used%`.

## Build

GitHub Actions builds every commit. Locally (JDK 17 + Maven): `mvn package`.

## Notes

- Data from the old scripts is not imported automatically.
- Command blocks using vanilla `/effect` or `/xp` should use `/minecraft:effect` and `/minecraft:xp`.
- Portal commands run from the console; use `{player}` or `%player%`.
