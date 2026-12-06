# GTA6（Xbox v1.0.2.1 泄露构建）RPF9 工具链调研与验证记录

> 记录时间：2026-12-06  
> 样本：`GTA6.Xbox.v1.0.2.1-CYBERLEEK`（223.88 GB / 108 文件，P0 已下 81.63 GB）  
> 目标：把城市几何/贴图取出，做成 Minecraft 地图

---

## 一、结论速览

| 问题 | 答案 |
|---|---|
| 网上有没有能开 RPF9 的工具 | **有，而且不止一个** |
| 能不能只靠 rpf 文件打开 | **不能**。RPF9 的目录表（TOC）是 AES 加密的 |
| 需要什么 | 一份**对应构建**的 `game_scarlett_master.exe`，工具从里面读密钥 |
| 有了 exe 能否解开 | **能，已实测通过**（见第三节） |
| 条目名是否可读 | 目录可读，但条目以 **64 位哈希**命名，需名字字典反查 |

---

## 二、工具清单

### 2.1 需要 exe 提供密钥（能读完整目录表）

| 工具 | 语言/平台 | 许可 | 说明 |
|---|---|---|---|
| [openrage](https://github.com/ragetools/openrage) | Rust / 跨平台 | MIT | 多游戏 RAGE 资产编辑器 + CLI，支持 GTA6 Xbox/PS5、GTA5、RDR2；从自有 exe 读密钥 |
| [OpenVI](https://github.com/TheoBIET/OpenVI) | Rust + Tauri / 跨平台 | GPL-3.0 | OpenIV 风格浏览器，CodeWalker 式 3D 世界视图；可雕刻无 TOC 资源 |
| [forge9](https://github.com/nineforge0/forge9) | Rust / CLI | MIT | 解密 TOC、列目录、搜索、导出、重打包 |
| [SixNG](https://github.com/holdmysocks/SixNG) | Rust / CLI+GUI | GPL-3.0 | **能力最全**：地图摆放（2.25M 实体）、模型 GLB/OBJ、贴图 PNG/DDS、地形、水、导航、载具、角色 |
| [PercyStar](https://github.com/rpatty-dev/PercyStar) | Rust / 桌面 | — | 快速浏览器，3D 世界视图，Bink/ADAT/AWC，地图页签 |
| [6to5m](https://github.com/DesignWithTommy/6to5m) | Rust / CLI | GPL-3.0 | **GTA6 → GTA5/FiveM 转换器**（地图区域、碰撞、LOD、MLO、navmesh） |
| [6stars](https://github.com/meetox80/6stars) | Swift+Metal / macOS | 无 | 直接从 RPF9 流式渲染世界，含 `rpftool` CLI |

### 2.2 无需 TOC（靠 zlib 特征雕刻）

| 工具 | 语言/平台 | 许可 | 说明 |
|---|---|---|---|
| [vice-lens](https://github.com/Librett0/vice-lens) | Rust / Win+Linux | MIT | 扫描 zlib 流定位资源；导出 glTF/PNG/Opus/MP4；3D 世界视图 |
| [gta6-explorer](https://github.com/HolyRoses/gta6-explorer) | **Python 纯标准库** / CLI | MIT | RPF9 目录（有 exe 时解密）、TTPF→DDS/PNG（BC1–BC7 + BCPack）、Bink/AWC 雕刻、PSIN/shader；模型导出需 SixNG |
| [OpenRPF9](https://github.com/shrewbrewsh/OpenRPF9) | C# WinForms / Windows | MIT | 雕刻压缩流，hex/text/XML 预览；`.ttpf` 直接解 BC1–BC7 |
| [rpf9-explorer](https://github.com/breadbbbb/rpf9-explorer) | C# / Win（1.4 起 mac/Linux） | — | 归档浏览器 + 模型/贴图/音频/视频预览 + 导出 |
| [gta6-explorer 索引](https://github.com/Ahmet-Dedeler/awesome-gta6-reverse-engineering) | 文档 | CC0 | **总索引**：RPF9 工具、TTPF/ADAT 解码器、格式文档、Xbox→PC 兼容层 |

### 2.3 其他相关

- [RageForge](https://github.com/) —— 开源 3D 地图查看器（媒体有报道）
- `Chomp`、`ViceViewerVI`、`vicerpf`、`leonida-forge` —— 同属密钥型工具，未逐一验证

---

## 三、本机验证记录（已跑通）

### 3.1 环境

```
样本目录 : E:\GTA6.Xbox.v1.0.2.1-CYBERLEEK\
  common.rpf      6.33 MB
  data.rpf       459.24 MB
  textures.rpf   183.66 MB
  packs.rpf        4.80 GB
  levels.rpf      76.16 GB
exe      : game_scarlett_master.exe  114.6 MB
工具     : gta6-explorer (Python 3.12, 纯标准库)
```

### 3.2 exe 指纹校验（关键）

工具只认特定构建，通过加密表指纹比对：

```
table offset : 100,883,760    length : 0x5000
sha256       : 39dff6172873bac1b93b0aa26d2e31146404f3f40c2261492c9c45b313f1e38e
结果         : 命中（与工具内置 TABLE_FINGERPRINT 完全一致）
密钥区偏移   : 0x066E4940
```

### 3.3 目录读取结果

```bash
python -m gta6x rpf9 <archive.rpf> --exe <game_scarlett_master.exe> --max 10
```

| 归档 | 条目数 | 耗时 |
|---|---:|---|
| common.rpf | **418** | ~16 s |
| levels.rpf | **2078** | ~16.5 s |

条目数为独立印证：与文件头 `0x24` 字段推出的一致。

### 3.4 RPF9 头部字段（自研比对，供参考）

| 偏移 | 含义（推断） | common | data | textures | packs | levels |
|---|---|---:|---:|---:|---:|---:|
| 0x00 | magic `RPF9` | 0x52504639 | 同 | 同 | 同 | 同 |
| 0x18 | 常量 | 0x47a00 | 同 | 同 | 同 | 同 |
| 0x1C | 常量 | 0x150 | 同 | 同 | 同 | 同 |
| 0x20 | 平台/版本 | 0x10006 | 0x10007 | 0x10006 | 0x10006 | 0x10006 |
| **0x24** | **条目数** | 418 | 699 | 22 | 172 | 2078 |
| 0x2C | 构建标记 | 0x90f02 | 0x90f02 | 0x90f01 | 0x90f01 | 0x90f02 |
| 0x30 | 条目大小 | 16 | 16 | 16 | 16 | 16 |

---

## 四、踩坑记录

### 4.1 Windows 兼容 bug（已打补丁）

`gta6x/rpf9_crypto.py` 的防篡改检查比较 `os.stat` 与 `os.fstat` 的 `st_ctime_ns`，
Windows 上两者对同一文件返回不同值（CPython 已知行为），导致误报：

```
RPF9 directory refused: executable source changed while opening
```

补丁：从 `_source_identity()` 比较字段中去掉 `st_ctime_ns`。

### 4.2 网络

- `raw.githubusercontent.com`、`cdn.jsdelivr.net` 在本机解析失败；
  `api.github.com`、`codeload.github.com` 可用。
- GitHub Release 直链（`github.com/.../releases/download/...`）会卡死；
  走镜像 `https://ghproxy.net/` 或 `https://gh-proxy.com/` 前缀。
- 但镜像对 **20 MB 以上文件会截断**（SixNG 25.8 MB 只拿到 5.45 MB），
  需要校验 zip 中央目录，失败要重试或换源。

---

## 五、时间估算：1000 m × 1000 m、1:1 转 Minecraft 投影

| 阶段 | 首次 | 熟练后 |
|---|---|---|
| placements（全城 2.25M 实体 / 30,785 地图文件） | 10–30 min | 0（有缓存） |
| bbox 筛选 1000×1000 | 秒级 | 秒级 |
| 导出框内模型 + 贴图 | 20–40 min | 20–40 min |
| 网格体素化（1 格 = 1 m） | 30–60 min | 10–15 min |
| 生成 + 校验 `.litematic` | 5–10 min | 5 min |
| **合计** | **4–6 h** | **1–1.5 h / 街区** |

风险：模型导出链路尚未验证（只验证到目录级），若不顺可能延长到 2–3 天。

观感限制：1 m 方块无法还原幕墙/招牌/PBR 材质，只能"认得出是哪个街区"。
体量：1 km² 表面体素化约 200–500 万方块，litematic 数十至百余 MB。

---

## 六、下一步

1. 补齐 SixNG 完整包（校验 zip 完整性）或改用 vice-lens；
2. `placements` 出坐标表 → 按 bbox 筛一个 200×200 m 样片；
3. 导出模型 + 贴图，体素化，出 `.litematic` 验证观感；
4. 观感可接受再放大到 1000×1000。

---

## 七、合规提醒

素材版权归 Rockstar 所有；泄露构建仅供个人研究，不要分发资源包或公开地图。
`game_scarlett_master.exe` 不要运行，工具只读取其中的密钥字节。
