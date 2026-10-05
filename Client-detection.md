# Client detection

Grim reads the client brand and the plugin channels a client registers (`minecraft:register`, `REGISTER` before 1.13). Mods and mod loaders announce their custom payload channels this way, so Grim can tell which mods a player is using.

> [!NOTE]
> Only mods with custom networking register channels. Purely client side mods (Freecam, Sodium, most cheats) can't be detected this way, and modified clients can hide or fake channels. Treat detections as information, not proof.

Detected mods are shown in `/grim profile`, in the brand notification and through the `%mods%` placeholder.

## Detected mods
| Mod / client       | Channels                                       |
| ------------------ | ---------------------------------------------- |
| Fabric API         | `fabric:*`, `fabric-*:*`                       |
| Forge              | `forge:*`, `fml:*`, legacy `FML`, `FML\|HS`, `FML\|MP`, `FORGE` |
| NeoForge           | `neoforge:*`                                   |
| Lunar Client       | `lunar:apollo`                                 |
| Feather Client     | `feather:client`                               |
| LabyMod            | `labymod:*`                                    |
| Simple Voice Chat  | `voicechat:*`                                  |
| Plasmo Voice       | `plasmo:voice`, `plasmo:voice/*`               |
| Xaero's Minimap    | `xaerominimap:*`                               |
| Xaero's World Map  | `xaeroworldmap:*`                              |
| JourneyMap         | `journeymap:*`                                 |
| VoxelMap           | `voxelmap:*`                                   |
| Litematica         | `servux:litematics`                            |
| MiniHUD            | `servux:hud_metadata`, `servux:structures`     |
| WorldEdit CUI      | `worldedit:cui`, `WECUI`                       |
| Replay Mod         | `replaymod:restrict`, `Replay\|Restrict`       |

Forge and Lunar Client only register some channels after the server registered them, so they may not show up on servers without plugins using these channels.

You can add your own signatures in `config.yml` as `"regex -> name"`:
```yaml
client-brand:
    mod-signatures:
        - "^mymod: -> My Mod"
```

## Rules
Rules alert staff or kick players based on their brand or detected mods. Each rule acts once per session. The list is empty by default.
```yaml
client-brand:
    rules:
        - regex: "(?i)^wurst"
          type: brand
          action: kick
        - regex: "^Xaero's Minimap$"
          type: mod
          action: alert
```
`type: mod` matches the detected mod names and the raw channel names. A rule can set its own `message`, otherwise `rule-alert-format` and `rule-kick-message` from `messages.yml` are used.

## Brand spoofing (BadPacketsT)
`BadPacketsT` flags clients that call themselves `vanilla` while registering Fabric, Forge or NeoForge channels. It can also flag a different brand later in the same session. It is off by default:
```yaml
client-brand:
    spoof-check:
        enabled: false
        vanilla-with-mod-loader: true
        brand-change: false
```
The check flags at most once per session, so the default `BadPackets` punishment group won't alert for it. Add a group like this to `punishments.yml`:
```yaml
    BrandSpoof:
        remove-violations-after: 300
        checks:
            - "BadPacketsT"
        commands:
            - "1:1 [alert]"
            - "1:1 [log]"
```

## Statistics
`/grim brands stats` (permission `grim.brand.stats`) shows the brands, detected mods and client versions of all online players.

## Bedrock players
`/grim profile` shows the device and input mode of Bedrock players when Floodgate or Geyser is installed.
