# KOBE 回放播放器地形资源（kobe-assets-2）

KOBE 回放播放器使用的地形文件，由 GitHub Pages 发布，播放器按分段（Range）读取。每个文件的地址、字节数和 SHA-256 见播放器仓库的 `assets/manifest.json`。

## 资源文件

| 文件 | 内容 | 来源 |
| --- | --- | --- |
| `air_grand_canyon.kvt.gz` | 地图 air_grand_canyon 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `korea.kvt.gz` | 地图 korea 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `avg_eastern_europe.kvt.gz` | 地图 avg_eastern_europe 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `kursk.kvt.gz` | 地图 kursk 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `avn_peleliu.kvt.gz` | 地图 avn_peleliu 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `arcade_canyon_snow.kvt.gz` | 地图 arcade_canyon_snow 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `arcade_phiphi_crater.kvt.gz` | 地图 arcade_phiphi_crater 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `norway.kvt.gz` | 地图 norway 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `avg_red_desert.kvt.gz` | 地图 avg_red_desert 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `avn_japan.kvt.gz` | 地图 avn_japan 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `air_equatorial_island.kvt.gz` | 地图 air_equatorial_island 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `avg_korea_lake.kvt.gz` | 地图 avg_korea_lake 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `avn_norway_islands.kvt.gz` | 地图 avn_norway_islands 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `mozdok.kvt.gz` | 地图 mozdok 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `arcade_rice_terraces.kvt.gz` | 地图 arcade_rice_terraces 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `korsun.kvt.gz` | 地图 korsun 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `avg_rheinland.kvt.gz` | 地图 avg_rheinland 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `normandy.kvt.gz` | 地图 normandy 的高程和卫星底图 | 由 DCS World 游戏文件转换 |

`.gz` 结尾的文件**不是 gzip 压缩文件**，内容是原始的 KVT1 地形字节，不要解压。使用 `.gz` 扩展名，是为了让 GitHub Pages 按原始字节发送，并正确响应分段（Range）请求。

## 数据来源和权利声明

- War Thunder 及其模型和地图数据归 Gaijin Entertainment 所有。
- DCS World 及其地形数据归 Eagle Dynamics SA 所有。
- ACMI 是 Tacview（Raia Software）的文件格式。
- 本项目是非官方的玩家项目，与上述公司没有关联，也没有得到它们的认可或授权。
- 权利人如要求移除相关文件，请在本仓库提交 issue。

## English summary

Terrain files of the KOBE replay viewer, served by GitHub Pages and read with HTTP range requests. The data were converted from War Thunder (Gaijin Entertainment) and DCS World (Eagle Dynamics SA) game files; all rights remain with their owners. This is an unofficial fan project, not affiliated with or endorsed by Gaijin Entertainment, Eagle Dynamics or Raia Software (Tacview). Rights holders can request removal by opening an issue. The `.gz` files hold raw KVT1 terrain bytes, not gzip data.
