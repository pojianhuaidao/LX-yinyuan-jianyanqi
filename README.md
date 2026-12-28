# LXSourceForge

洛雪音乐（LX Music）音源一体化工具：导入 → 判定 → 去重 → 诊断存活 → 合并输出。

本仓库原先的 Python 版「洛雪音源检验器」已作废（功能重复、未完成），代码已从仓库移除，仅保留在 git 历史中。现在这里只做 LXSourceForge 的分发与远程更新。

## 下载

| 文件 | 地址 |
| --- | --- |
| 主程序 | [LXSourceForge/LXSourceForge.exe](LXSourceForge/LXSourceForge.exe) |
| 运行库（与 exe 同目录） | [LXSourceForge/libwinpthread-1.dll](LXSourceForge/libwinpthread-1.dll) |
| 判定库 | [LXSourceForge/library.json](LXSourceForge/library.json) |
| 自身更新清单 | [LXSourceForge/manifest.json](LXSourceForge/manifest.json) |
| 合并音源（去更新版） | [LXSourceForge/merged-source-v1.6.2-lite.js](LXSourceForge/merged-source-v1.6.2-lite.js) |

程序内已内置本仓库的库地址与清单地址（raw 与 jsDelivr 双源），装好即可直接点「更新库」「检查更新」，无需配置。

## 功能

- 导入单个/整目录音源脚本，自动分段识别
- 判定：SHA-256、体积、行数、平台覆盖、端点数、更新检查/上报（含停用态识别）、高危特征
- 去重：同 SHA、同名同版本、同名多版本保留最高版
- 诊断存活：按取链特征打分抽样，多线程并发探活
- 合并输出：生成头 + 组成清单 + UTF-8 BOM
- 库与自身更新：GitHub raw / jsDelivr 多源回退，SHA-256 校验后才替换

## 洛雪在线音源导入

```
https://raw.githubusercontent.com/pojianhuaidao/LX-yinyuan-jianyanqi/main/LXSourceForge/merged-source-v1.6.2-lite.js
```

## 说明

- `libwinpthread-1.dll` 必须与 exe 放在同一目录，否则启动报 0xc0000135。
- 音源来自第三方公开接口，可用性随上游变化；工具只做校验与合并，不托管任何音频内容。
- 下载与使用第三方音源前请自行确认许可并遵守所在地法律法规。

## 许可证

[MIT License](LICENSE)
