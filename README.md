# 快拍智造 · 桌面端安装包（公开下载）

这个仓库只做一件事：**放已经打好包的 Windows 安装包和配套说明**。源码不在公开仓。

## 当前版本：1.0.13（2026-11-27）

| 下载 | 说明 |
| --- | --- |
| [KuaipaiSetup-1.0.13.exe](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/KuaipaiSetup-1.0.13.exe) | 安装包本体，1,451,248,157 字节（1384.0 MB） |
| [00-先看这里.md](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/00-先看这里.md) | 三步装完 + 目录导读，**先看这个** |
| [09-SHA256校验值.txt](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/09-SHA256%E6%A0%A1%E9%AA%8C%E5%80%BC.txt) | 装前自查用 |
| [发布页（全部资产）](https://github.com/intp41455/kuaipai-releases/releases/tag/v1.0.13) | 其余说明书、授权/数据/边界说明都在这里 |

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
- 版本记录见 [`04-下载与升级.md`](https://github.com/intp41455/kuaipai-releases/releases/download/v1.0.13/04-%E4%B8%8B%E8%BD%BD%E4%B8%8E%E5%8D%87%E7%BA%A7.md)。
