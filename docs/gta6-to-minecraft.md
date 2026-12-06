# GTA6 → Minecraft 移植方案

> 源：`GTA6.Xbox.v1.0.2.1-CYBERLEEK`（223.88 GB / 108 文件）
> 目标：把一个街区取出，1:1 转成 Minecraft 投影（`.litematic` / `.schem`）
> 状态：容器层已验证可解；模型导出链路未验证

---

## 1. 可选规模

| 规模 | 面积 | 落地时间 | 建议 |
|---|---|---|---|
| 样片 | 200 × 200 m | 1–2 h | **先做这个，验证观感** |
| 街区 | 1000 × 1000 m | 4–6 h（首次）/ 1–1.5 h（熟练） | 主目标 |
| 全城 | 数十 km² | 数周，数百 GB 中间产物 | 不现实 |

---

## 2. 需要哪些文件

### P0 必须（81.63 GB，已下载）

| 文件 | 大小 | 作用 |
|---|---:|---|
| `levels.rpf` | 76.16 GB | 世界几何、`.ytyp`、碰撞、地图摆放（2078 条目） |
| `textures.rpf` | 183.66 MB | 全局贴图字典 |
| `data.rpf` | 459.24 MB | 元数据、材质绑定 |
| `packs.rpf` | 4.80 GB | 包索引 |
| `common.rpf` | 6.33 MB | 共享资源、时间天气、高度图 |

### P1 建议（+22.41 GB）

`pack/story000/story000.rpf`（20.02 GB，室内/剧情建筑）、`pack/core_restofworld/*`（1.37 GB）、`pack/story000_restofworld`、`pack/shared_minigame000`。

### P2 按需

`data/ttdb/maps/*.ttpf`（14.25 GB，摆放表）、`data/ttdb/terrain/*.ttpf`（25.78 GB，地形高程与地表贴图；MC 可用自带地形替代）。

### 不要下（省 57.21 GB）

`audio.rpf`、`movies.rpf`、`navmeshes.rpf`、`anim.rpf`、`pack/core_bvh4`、`script.rpf`、24 个 GDK `.dll` / `.xvd`。

---

## 3. 容器现状（已验证）

| 项 | 结果 |
|---|---|
| 容器格式 | **RPF9**（magic `0x52504639`，GTA5 为 RPF7、RDR2 为 RPF8） |
| 目录表 | AES 加密，需构建对应的 `game_scarlett_master.exe` 提供密钥 |
| exe 指纹 | SHA-256 `39dff617…e38e` **命中**工具内置 profile |
| common.rpf | 418 条目可列 |
| levels.rpf | **2078 条目可列** |
| 条目命名 | 64 位哈希，需名字字典反查（不阻塞流程） |
| 读取耗时 | 单归档约 16 s（多数花在 exe 密钥扫描） |

头部字段（自研比对）：

| 偏移 | 含义 | 值 |
|---|---|---|
| 0x00 | magic | `RPF9` |
| 0x24 | 条目数 | 418 / 699 / 22 / 172 / 2078 |
| 0x30 | 条目大小 | 16 |

---

## 4. 数据在哪

| 内容 | 容器 |
|---|---|
| 建筑/道路/道具几何 | `levels.rpf` |
| 剧情区室内、部分主城区建筑 | `pack/story000/story000.rpf` |
| 全局共享贴图 | `textures.rpf` |
| 模型同包贴图 | 各 `pack/*.rpf` 内嵌 `.ytd` |
| 建筑摆放坐标/朝向/缩放 | `levels.rpf` 内 `.ymap` 等价资源（2.25M 实体 / 30,785 文件） |
| 地形网格与地表贴图 | `data/ttdb/terrain/*.ttpf` |

---

## 5. 工具链

| 环节 | 工具 | 说明 |
|---|---|---|
| 读 RPF9 目录、解成员 | gta6-explorer（Python） | 已跑通；无需编译 |
| 密钥提取 | 需 `game_scarlett_master.exe` | 只读取字节，不执行 |
| 地图摆放（placements） | SixNG | 2.25M 实体，含坐标/旋转/缩放/LOD |
| 模型导出 | SixNG / vice-lens | GLB / OBJ + PNG/DDS |
| 贴图解包（TTPF/BCPack） | gta6-explorer / SixNG | BC1–BC7，Xbox tiling 需反解 |
| 体素化 + 出投影 | 自写脚本 | 本仓库需实现的唯一一步 |

详情见 [`docs/gta6-rpf9-toolchain.md`](gta6-rpf9-toolchain.md)。

---

## 6. 处理管线

```
levels.rpf
   │  (exe 密钥)
   ├─ 目录表 → 条目哈希/偏移/大小
   ├─ placements → 2.25M 实体坐标表
   │        └─ bbox 筛选 1000×1000
   ├─ 导出框内 GLB + 贴图 PNG
   └─ 体素化（1 格 = 1 m，只做外壳）
            └─ .litematic（建议 4 × 500×500 分块）
```

---

## 7. 时间估算（1000 × 1000 m，1:1）

| 阶段 | 首次 | 熟练后 |
|---|---|---|
| placements 全量 | 10–30 min | 0（缓存） |
| bbox 筛选 | 秒级 | 秒级 |
| 模型 + 贴图导出 | 20–40 min | 20–40 min |
| 体素化 | 30–60 min | 10–15 min |
| 生成/校验 `.litematic` | 5–10 min | 5 min |
| **合计** | **4–6 h** | **1–1.5 h / 街区** |

风险：模型导出未验证；若不顺，延长到 2–3 天。

---

## 8. 体量与限制

| 项 | 数量级 |
|---|---|
| 1 km² 表面体素化 | 200–500 万方块 |
| `.litematic` 体积 | 数十至百余 MB |
| Litematica 内存 | 4–8 GB 起 |
| MC 世界高度 | 384，须按比例或裁高层 |

观感上限：1 m 方块只能表达体块与色块，幕墙、招牌、线脚、PBR 材质全部丢失；结论是"认得出是哪个街区"，不是"还原照片"。

---

## 9. 风险与回退

| 风险 | 回退 |
|---|---|
| SixNG 不认该构建 | vice-lens（雕刻导出 glTF） |
| GitHub 直链不通 / 镜像截断 | 走 `api.github.com` 或校验 zip 中央目录 |
| 条目名只有哈希 | 按内容类型识别模型/贴图，不依赖名字 |
| 贴图 Xbox tiling | SixNG 已实现反 tiling（BC1–BC7） |

---

## 10. 下一步

1. 补齐 SixNG 完整包并校验；
2. 跑 `placements`，按 bbox 切 200×200 m 样片；
3. 导出模型 + 贴图，体素化，出 `.litematic`；
4. 观感确认后再放到 1000×1000。

---

## 11. 合规

素材版权归 Rockstar；泄露构建仅供个人研究，不分发资源包或公开地图。
`game_scarlett_master.exe` 不执行，工具仅读取其密钥字节。
