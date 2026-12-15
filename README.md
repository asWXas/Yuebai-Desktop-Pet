# 月白 · Ubuntu 桌宠

一条会抱着月亮打盹的小白龙。右键点她，可以换表情、打开聊天框，或让她陪你工作。

**[下载预览版 2 · Ubuntu 26.04 amd64](https://github.com/asWXas/Yuebai-Desktop-Pet/releases/download/v0.9.2-preview2/yuebai_0.9.2-preview2_amd64.deb)**　·　[历史版本](https://github.com/asWXas/Yuebai-Desktop-Pet/releases)

仅提供编译版和使用说明。请选择 Releases 里的 `.deb` 文件。GitHub 自动生成的 Source code 压缩包只包含仓库文档。

## 预览版 2 更新

挥手时袖口跟随手腕，切换动作时减少重影。右键打开「桌面探索」试试爬窗和趴窗，空间不足时月白会抱月小睡。[查看补丁说明与测试结果](https://github.com/asWXas/Yuebai-Desktop-Pet/releases/tag/v0.9.2-preview2)

## 安装与升级

升级前请先右键退出月白。下载上方的 `yuebai_0.9.2-preview2_amd64.deb`。适用于 Ubuntu 26.04 的 Intel / AMD 64 位桌面系统，需要系统 Python 3.14 和 Universe 软件源。

在下载目录打开终端，安装时 APT 会一并处理依赖。

```sh
sudo apt install ./yuebai_0.9.2-preview2_amd64.deb
```

在应用列表搜索「月白」启动。右键选择「和月白聊天」，试试「先转两个圈，然后跳舞，最后给我鞠个躬」。默认离线，在线模型需自行配置。Wayland 下窗口定位和停靠可能受限。

SHA-256  `83139a0b20e06d7494baec5f042025bd914fd86c2ad73423089a170d438ef7b3`

## 试着和她说

- 「月白，你今天真可爱」
- 「叫我小林」「记住我喜欢雨天」「你记得什么」
- 「陪我工作」「我忙完了」
- 「暂停」「继续」「再来一次」

右键可切换抱月形态。在「桌面探索」里关闭重力，松手后她就能停在原处。

## 数据与卸载

启用在线模型后会把对话上下文发送到所选服务。请勿在反馈里附带密钥或私人聊天记录。

默认存档位置为 `~/.local/share/yuebai/`，自定义 XDG_DATA_HOME 时存放在该目录下的 `yuebai/`。可通过右键「记忆本」管理记录。退出月白后执行 `sudo apt remove yuebai` 卸载，个人存档会保留。
