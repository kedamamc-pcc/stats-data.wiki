_当前版本：2.2 [WIP]_

为了保证可读性，演示代码以 YAML 风格书写，但实际的数据文件都是 JSON 格式。

所有 UUID 全部是短格式（无短划线）。如无特别说明，`Milliseconds` 表示毫秒精度的 Unix Epoch 时间。

## `players.json`

包含全部玩家的服务器账号信息。

```yaml
_version: '2.2'
_update: Milliseconds  # 数据更新时间
players:
  - uuid: UuidShort
    name: string  # 玩家当前的名称（Profile ID）
    names:
      - name: string
        changedToAt: Milliseconds?  # 如果是初始名称则没有这个字段
      - ...
    time_start: Milliseconds  # 玩家入服时间
    time_last: Milliseconds  # 玩家最后一次上线时间（下同）
    time_lived: Seconds  # 玩家累计服务器在线的秒数（下同）
    banned: boolean
  - ...
```

## `day/*.json`

包含截止到对应日期的服务器累积全量统计数据。会被 Gzip 压缩，所以实际文件名会是 `*.json.gz`。`*` 表示对应日期（YYYY-MM-DD 格式）。

```yaml
_version: '2.2'
_update: Milliseconds  # 数据更新时间
world_lived: Seconds  # MC 世界流转时间
players:
  - uuid: UuidShort
    time_last: Milliseconds
    time_lived: Seconds
    banned: boolean
    stats: Dict  # 统计数据（详见后文）
    achievements: Dict  # 成就数据，更新 1.12 后不再存在
    advancements: Dict  # 进度数据
  - ...
```

## `player/*.json`

包含玩家的全部历史统计数据。会被 Gzip 压缩，所以实际文件名会是 `*.json.gz`。`*` 表示对应玩家的 UUID。

```yaml
_version: '2.2'
_update: Milliseconds  # 数据更新时间
uuid: UuidShort
data:
  [Milliseconds]:
    time_last: Milliseconds
    time_lived: Seconds
    banned: boolean
    stats: Dict  # 统计数据（详见后文）
    achievements: Dict  # 成就数据，更新 1.12 后不再存在
    advancements: Dict  # 进度数据
  ...
```

## `stats`

为了压缩数据体积，MC 原生的字段名经过裁剪。所有字段的 `stat.` 前缀被移除，所有方块、物品的 `minecraft.` 前缀被移除。

例如：

- `{"stat.jump": 233}` 被裁剪为 `{"jump": 233}`
- `{"stat.mineBlock.minecraft.dirt": 666}` 被裁剪为 `{"mineBlock.dirt": 666}`

## FAQ

### 为什么 Gzip？

因为不压缩的话，文件总大小会超过 10GB，然后 GitHub Pages 拒绝托管（= =

是的，用户端需要消耗额外算力进行解压，但是吧，IE 该死，所以我不听我不听我不听……

### 为什么同一份数据会保存在多个文件里？

这个仓库的本意是给 KPCC 统计日报提供数据来源。因为 KPCC 没有后端服务器，难以进行大量数据的聚合运算，一个简单粗暴的办法就是把数据按常用维度预先聚合好然后冗余托管。这属于无奈之举，但效果也不坏，不是吗？（XD