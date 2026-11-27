# 快拍智造 · 桌面端安装包（公开下载）

这个仓库只做一件事：**放已经打好包的 Windows 安装包和配套说明**。源码不在公开仓。

## 当前版本：1.0.13（2026-11-27）

| 文件 | 内容 |
| --- | --- |
| [KuaipaiSetup-1.0.13.exe](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/KuaipaiSetup-1.0.13.exe) | 安装包本体，1,451,248,157 字节（1384.0 MB） |
| [09-SHA256.txt](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/09-SHA256.txt) | 校验值，装前自查用 |
| [00-.md](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/00-.md) | 先看这里：三步装完 + 目录导读（**先看这个**） |
| [01-.txt](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/01-.txt) | 使用说明（3 分钟版） |
| [02-.md](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/02-.md) | 功能使用手册（全功能逐页） |
| [03-.md](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/03-.md) | 更新说明（1.0.13 及历史版本） |
| [04-.md](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/04-.md) | 下载与升级／版本记录 |
| [05-.md](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/05-.md) | 授权与交付说明 |
| [06-.md](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/06-.md) | 数据说明（存在哪、怎么备份、怎么迁机） |
| [07-.md](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/07-.md) | 责任边界说明 |
| [08-.md](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/08-.md) | 打包与开箱自检 |

发布页（一处看全部资产）：<https://github.com/intp41455/kuaipai-releases/releases/tag/v1.0.13>

> 说明文档资产名按编号 `00`–`09` 排列（内容与上表一一对应）。需要按中文文件名保存的，看 `00-.md` 里第二步的自查清单。

SHA256：`8C0BC3C0B37F18DD2B85502A107BF7D0E92E79A2480D6722B917A27E96E531E6`

```bat
certutil -hashfile KuaipaiSetup-1.0.13.exe SHA256
```

## 安装

1. 双击安装包；提示「未知发布者」→「更多信息」→「仍要运行」（未做代码签名，属正常提示）
2. 装到 `%LOCALAPPDATA%\KuaipaiDesktop`，不需要管理员密码
3. 升级＝覆盖安装；`data\`（素材、模板、成片、本机账号）全部保留，卸载也不删

## 说明

- 安装包内置模型通道、OCR、ASR、剪辑组件，装完即用，不需要另装 Python / Node / ffmpeg。
- 拆片、配音、混剪、导出全在本机跑；只有主动使用「AI 对话 / 对标拆解」时，文本才走模型接口。
