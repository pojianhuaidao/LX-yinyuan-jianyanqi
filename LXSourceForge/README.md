---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 67425aee6b41b6be2f991b4754092804_9616ad0b027111f2b7a2525400f8a581
    ReservedCode1: cQCDfFVzb0hGShtmgnFwCYdLWtMi2MxPlWC76Z14Lqi0zxH5ZpUxTgxa0zQxIDyJxTsrsN9jocW4Mj63tv7QgA/jQfw/0cCf8eNU9GsTb7/zgFXFMzT8ZSSzZR4xpALIfXK+X3HfpZIhGgC5qsP+5DIWltMmW4Ok9cvPLOlzCLVjMGt73vP1xT9xllY=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 67425aee6b41b6be2f991b4754092804_9616ad0b027111f2b7a2525400f8a581
    ReservedCode2: cQCDfFVzb0hGShtmgnFwCYdLWtMi2MxPlWC76Z14Lqi0zxH5ZpUxTgxa0zQxIDyJxTsrsN9jocW4Mj63tv7QgA/jQfw/0cCf8eNU9GsTb7/zgFXFMzT8ZSSzZR4xpALIfXK+X3HfpZIhGgC5qsP+5DIWltMmW4Ok9cvPLOlzCLVjMGt73vP1xT9xllY=
---

# LXSourceForge 托管目录

本目录供 LXSourceForge.exe（洛雪音源合并/判定/去重/诊断工具）做**库更新**与**自身更新**使用。

| 文件 | 用途 | 程序内引用 |
| --- | --- | --- |
| `library.json` | 判定口径库（音源条目 / 端点条目 / 判定关键词） | 设置 → 库更新地址 |
| `manifest.json` | 自身更新清单（version / url / sha256） | 设置 → 自身更新地址 |
| `LXSourceForge.exe` | 主程序 | manifest 的 `url` 指向它 |
| `libwinpthread-1.dll` | 运行库，必须与 exe 同目录 | — |
| `merged-source-v1.6.3-lite.js` | **当前推荐**：去更新版合并音源，7 源聚合五平台，含出口短片段门禁 | 洛雪「自定义源」导入 |
| `merged-source-v1.6.2-lite.js` | 旧版（无出口门禁，酷我 320k 可能出 11 秒试听链） | 仅供回退 |

## 直接可用的地址

库（已内置进 exe，开箱即用）：

```
https://raw.githubusercontent.com/pojianhuaidao/LX-yinyuan-jianyanqi/main/LXSourceForge/library.json
```

自身更新清单：

```
https://raw.githubusercontent.com/pojianhuaidao/LX-yinyuan-jianyanqi/main/LXSourceForge/manifest.json
```

洛雪在线音源导入链接（v1.6.3，推荐）：

```
https://raw.githubusercontent.com/pojianhuaidao/LX-yinyuan-jianyanqi/main/LXSourceForge/merged-source-v1.6.3-lite.js
```

国内 raw 打不开时，把域名前缀换成 jsDelivr：

```
https://cdn.jsdelivr.net/gh/pojianhuaidao/LX-yinyuan-jianyanqi@main/LXSourceForge/library.json
```

exe 内的库地址与自身更新地址已按 `raw|jsDelivr` 双源写死，第一个失败会自动换第二个。

## 更新流程

**改判定规则**：编辑 `library.json` 的 `libraryVersion`（如 `2026.12.29.1`）→ 提交 → exe 点「更新库」。
**出新版本**：上传新 exe → `(Get-FileHash .\LXSourceForge.exe -Algorithm SHA256).Hash.ToLower()` → 填进 `manifest.json` 的 `sha256`，同时改 `version` → 提交 → exe 点「检查更新」。

程序会校验 SHA-256，不匹配直接放弃替换，不会装坏文件。

## 使用步骤（v1.0.3）

1. 双击 `LXSourceForge.exe`（`libwinpthread-1.dll` 必须同目录）。
2. 点「导入文件」选单个 `.js`，或「导入目录」批量；也可以直接把 `.js` 拖到 exe 图标上，或用命令行 `LXSourceForge.exe "D:\xxx.js"`，程序会启动后自动导入并判定。
3. 点「判定」：结果不在弹窗，而在列表中列（状态 / 端点 / 平台 / 备注）和上方详情框、右侧日志框。判定后会自动选中第 1 块并在详情框展开。
4. 点「诊断存活」：未勾选任何块时会自动全选；结果看列表「存活」列（2xx/206 = 可达，403 = 需鉴权，超时 = 不可达）。
5. 想一步跑完判定 + 去重 + 诊断，直接点「一键处理」。
6. 要合并成可用音源文件，点「合并输出」，生成**标准洛雪头部**（`/**` + `@name/@description/@version/@author/@homepage`）且**不带 UTF-8 BOM** 的 `.js`，再到洛雪「自定义源」本地导入。

v1.0.2 变更：未导入时点判定/诊断会明确提示到日志；诊断未勾选自动全选；判定后自动定位详情；新增「一键处理」；单文件源自测不再误报「系统段 0 段」；支持启动参数/拖放自动导入。

v1.0.3 变更：**合并输出改为洛雪规范**——头部由 `/*!` 改为 `/**`，补齐 `@description/@author/@homepage`，`@version` 取所并音源的真实版本号（不再是 `lsf-0`），并**去掉 UTF-8 BOM**。原先带 BOM + 头部字段不全的产物，导入洛雪会提示「无效」；此版产物实测可正常导入并初始化。同时修正合并块计数（此前统计会多 1）。

自测校验项已同步升级：输出无 BOM、头部五字段齐全、头部为标准块注释，三项任一不满足即 FAIL。

## 合并音源 v1.6.3-lite（洛雪兼容版）

文件：`merged-source-v1.6.3-lite.js`

- 头部为 `/**` 五字段、**无 UTF-8 BOM**，洛雪可正常导入初始化。
- 新增**出口短片段门禁**：所有 musicUrl 出链统一按 `max(128KB, 时长秒数 × 3000)` 复核长度，HEAD 无长度时用 `Range: bytes=0-15` 取 `Content-Range` 总长；判定为试听片段即拒绝，交洛雪按分档降级。修复酷我 320k 返回 `car-*.kuwo.cn` 11 秒 / 0.18MB 试听链的问题。
- 实测（同一首歌，真实 ID 取链 + Range 校验魔数与总长）：网易 FLAC 30.17MB / 320k 10.64MB；QQ FLAC 52.83MB / 320k 10.29MB / 128k 4.12MB；酷我 FLAC 52.83MB / 128k OGG 9.85MB，320k 被门禁拒绝；酷狗 FLAC 30.17MB / 320k 10.29MB / 128k 4.12MB。
- 已知边界：酷我 320k 上游目前只发试听，故该档会失败并由洛雪降级，属接口能力问题。

## 注意

- jsDelivr 的 `@main` 有约 12 小时缓存，改完库想立即生效就把 `@main` 换成提交哈希或 tag。
- raw 路径大小写敏感，目录名保持 `LXSourceForge`。
- 本目录与仓库根目录的 Python 项目（洛雪音源检验器）互不影响，可独立更新。
*（内容由AI生成，仅供参考）*
