# Configuration

*Not all config settings are listed. You can find a full list [here](https://github.com/SolunaMC/Grim/blob/2.0/common/src/main/resources/config/en.yml)*.

## Config settings

How long should players have until we kick them for not responding to transactions in seconds.
```yaml
max-transaction-time: 60
```

Grim sometimes cancels illegal packets such as with timer, after X packets in a second are cancelled, they are kicked.
```yaml
packet-spam-threshold: 100
```

Enables experimental checks that may not be stable.
```yaml
experimental-checks: false
```

## Exploit limits

Limits for the crash and exploit checks, in the `exploit` section. Packets above a limit are cancelled and the check flags. To disable a limit, use -1.
```yaml
exploit:
    # Tab complete requests per second (CrashH)
    tab-completes-per-second: 100
    # Largest creative or click packet in bytes and deepest item nesting (CrashB, ExploitE)
    max-item-packet-bytes: 2097152
    max-item-nbt-depth: 128
    # Sign edits (ExploitC)
    max-sign-line-length: 100
    max-sign-length: 256
    sign-block-control-characters: true
    # Off by default as sign input plugins prefill lines with § codes
    sign-block-format-codes: false
    # Plugin messages (ExploitD), blocked channels can end with * to match a prefix
    payloads-per-second: 500
    max-payload-bytes: 1048576
    blocked-payload-channels: []
    # Commands (ChatE)
    commands-per-second: 20
    max-command-length: 2048
```

## Client detection

The `client-brand` section also contains the settings for mod detection, client rules and the brand spoof check, see [Client detection](https://github.com/SolunaMC/Grim/wiki/Client-detection).
