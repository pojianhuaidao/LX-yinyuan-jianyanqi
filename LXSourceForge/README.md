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
| `merged-source-v1.6.2-lite.js` | 去更新版合并音源（8 个子源合并） | 洛雪「自定义源」导入 |

## 直接可用的地址

库（已内置进 exe，开箱即用）：

```
https://raw.githubusercontent.com/pojianhuaidao/LX-yinyuan-jianyanqi/main/LXSourceForge/library.json
```

自身更新清单：

```
https://raw.githubusercontent.com/pojianhuaidao/LX-yinyuan-jianyanqi/main/LXSourceForge/manifest.json
```

洛雪在线音源导入链接：

```
https://raw.githubusercontent.com/pojianhuaidao/LX-yinyuan-jianyanqi/main/LXSourceForge/merged-source-v1.6.2-lite.js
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

## 注意

- jsDelivr 的 `@main` 有约 12 小时缓存，改完库想立即生效就把 `@main` 换成提交哈希或 tag。
- raw 路径大小写敏感，目录名保持 `LXSourceForge`。
- 本目录与仓库根目录的 Python 项目（洛雪音源检验器）互不影响，可独立更新。
*（内容由AI生成，仅供参考）*
