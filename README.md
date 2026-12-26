[![SandboxHub · 云沙箱与代码评测](sandboxhub.png)](https://sandboxhub.cn/)

[官网](https://sandboxhub.cn/)　·　[开发文档](https://sandboxhub.cn/docs)　·　[环境目录](https://sandboxhub.cn/environments)　·　[评测榜单](https://sandboxhub.cn/leaderboards)　·　[English](#english)

## 在独立环境中运行代码，用测试用例检查结果

SandboxHub 让你在云端运行 Python 程序，或将任务交给自己的 Docker 节点。你可以在网页上查看运行日志，也可以用 CLI 和 HTTP API 把评测接入开发流程。

| 你想做什么 | 从这里开始 |
| :--- | :--- |
| 运行一段 Python，避免改动本机环境 | [云沙箱](https://sandboxhub.cn/guides/python-sandbox) · 使用云端环境，按运行时长计费 |
| 检查程序是否满足预期 | [自定义评测](https://sandboxhub.cn/docs#eval) · 提交程序和输入输出用例，查看逐条结果 |
| 为 Agent 挑选任务 | [环境目录](https://sandboxhub.cn/environments) · 浏览镜像、任务和验证状态 |
| 比较不同模型的表现 | [评测榜单](https://sandboxhub.cn/leaderboards) · 查看公开成绩，自测结果不会自动上榜 |
| 接入自己的计算资源 | [服务商接入](https://sandboxhub.cn/providers) · 连接 Docker 节点，查看在线状态和使用情况 |

## 第一次运行

在 macOS 或 Linux 上安装 SandboxHub CLI，需要 Python 3.9 或更高版本。

```sh
curl -fsSL https://sandboxhub.cn/install-cli.sh | sh
```

登录后，先搜索终端类评测环境。

```sh
sandbox login --base https://sandboxhub.cn
sandbox envs terminal
```

准备好[沙箱额度](https://sandboxhub.cn/account#resource-credit)后，运行示例评测。它会在云端执行两条用例并等待结果，消耗沙箱额度。

```sh
sandbox eval submit --demo --wait
```

要测试自己的程序？用 `sandbox eval example > eval.json` 生成模板，修改程序和用例后，按[评测指南](https://sandboxhub.cn/docs#eval)提交。

## everythingGO

电脑上启动 Agent，手机上继续对话。比如让 Codex 在项目中运行测试，离开电脑后，你可以用手机查看进度、回复问题、审批操作。

| 设备 | 使用方式 |
| :--- | :--- |
| Mac · Apple Silicon | 在客户端选择项目和 Agent，开启手机同步 |
| Linux · x86_64 / ARM64 | 在终端或 JupyterLab Terminal 中启动会话 |
| Android | 配对后查看消息、发送任务、处理审批 |

支持 Codex、Claude Code、Cursor、Antigravity、Pi 和 DeepSeek Harness。Agent 在原电脑上运行，需保持主机在线。只在自己的设备间配对。

**[下载 everythingGO 或安装 ego CLI →](https://sandboxhub.cn/everythinggo)**

## English

**SandboxHub** runs Python in isolated cloud environments and checks outputs against your test cases. Browse [environments](https://sandboxhub.cn/environments), explore the [leaderboards](https://sandboxhub.cn/leaderboards), or connect your own [Docker nodes](https://sandboxhub.cn/providers). Use the [CLI and HTTP API](https://sandboxhub.cn/docs) to automate evaluations.

[**everythingGO**](https://sandboxhub.cn/everythinggo) lets you follow coding sessions and approve actions from your phone while the agent runs on your Mac or Linux machine.

---

本仓库仅用于产品介绍。欢迎通过 [Issues](https://github.com/xlands/SandboxHub/issues) 提交建议，请勿公开账号凭据、配对链接或私有项目内容。
