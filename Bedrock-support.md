# Bedrock support (experimental)

> [!WARNING]
> Experimental support is only available on the [`feat/geyser-player-checks`](https://github.com/SolunaMC/Grim/tree/feat/geyser-player-checks) branch and is off by default. Test it on a staging server first.

By default Grim exempts Bedrock players (Geyser/Floodgate) completely, as Bedrock clients don't use Java movement physics.

With experimental support enabled, Bedrock players are tracked like players with `grim.disabled`: no movement simulation, no setbacks and no reach check. Only the checks listed in `bedrock.checks` can flag them. The default list contains the packet sanity checks (`Crash`, `Exploit`), which don't depend on movement physics.

## Enabling it
The settings are in `bedrock.yml`. Set `enabled: true` and run `/grim reload`. Bedrock players who are online during the reload are tracked the next time they join.
```yaml
bedrock:
    enabled: false
    # Works like punishments.yml, "Exploit" matches ExploitA, ExploitB, ...
    checks:
        - Crash
        - Exploit
```

## Known limits
* Geyser translates Bedrock packets into Java packets. A translation quirk can look like a protocol violation, so watch the alerts before adding punishments for Bedrock players.
* Movement, combat and timer checks stay off for Bedrock players.
