# Data Schema

Data structures demonstrated below are all in YAML-style for readability, but the actual data files are JSONs.

This is currently work-in-progress. Everything may change.

_Current version: 2.2_

## `players.json`

```yaml
_version: '2.2'
_update: Milliseconds
players:
  - uuid: UuidShort
    name: string
    names:
      - name: string
        changedToAt: Milliseconds?
      - ...
    time_start: Milliseconds
    time_last: Milliseconds
    time_lived: Seconds
    banned: boolean
  - ...
```

## `day/*.json`

Gzipped, so the actual filename will be `*.json.gz`. `*` stands for the corresponding date in YYYY-MM-DD format.

```yaml
_version: '2.2'
_update: Milliseconds
world_lived: Seconds
players:
  - uuid: UuidShort
    time_last: Milliseconds
    time_lived: Seconds
    banned: boolean
    stats:
    achievements:
    advancements:
  - ...
```

## `player/*.json`

Gzipped, so the actual filename will be `*.json.gz`. `*` stands for the corresponding player's uuid (short form).

```yaml
_version: '2.2'
_update: Milliseconds
uuid: UuidShort
data:
  [Milliseconds]:
    time_last: Milliseconds
    time_lived: Seconds
    banned: boolean
    stats:
    achievements:
    advancements:
  ...
```