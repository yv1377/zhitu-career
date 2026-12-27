# 职途引航 · AI 求职助手

**[下载完整版 v1.2.0](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/zhitu-desktop.zip)**　[WorkBuddy 技能包](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/zhitu-skill.zip)　[DSH 插件](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/dsh-plugin-zhitu.tgz)　[Claude 扩展](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/zhitu.mcpb)

在你常用的 AI 客户端里比较岗位、改简历、练面试。使用当前模型和已有额度，查岗无需注册，也不用再填 API Key。内置 780 份离线岗位样本，薪资来自样本，无法确认岗位仍在招聘。

> 用职途引航找广州的 Java 岗位。我会 Java、Spring 和 MySQL，帮我比较前三个岗位，再围绕第一个岗位做模拟面试，每次问一题。

## 第一次使用

1. 下载上方**完整版**并解压。若通过 GitHub 的 Code → Download ZIP 获取仓库，请再解压里面的 `zhitu-desktop.zip`。
2. Windows 双击 `start-windows.cmd`。macOS 和 Linux 在解压目录执行 `node desktop.mjs`。桌面助手需要 [Node.js 20.19 或以上版本](https://nodejs.org/)，无需安装 npm 依赖。
3. 选择客户端，按提示启用插件，重启客户端并新建对话，试试上面的提问。

**不装软件也能试。** 双击完整版里的 `start.html`，选「复制给模型」，可跨城市选择 2 到 4 个岗位，编辑问题、复制给任意聊天模型或导出 Markdown。此模式不自动调用外部工具。

## 按客户端安装

| 客户端 | 操作 |
| --- | --- |
| WorkBuddy | 在「技能 → 添加技能 → 上传技能」选择 [zhitu-skill.zip](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/zhitu-skill.zip)，无需解压。也可用桌面助手安装本机技能。 |
| DSH Desktop / NEXT | 使用桌面助手安装技能，或者从托盘打开 DSH 终端安装下方原生插件，二选一即可。 |
| Claude Desktop | 在支持扩展的版本打开 [zhitu.mcpb](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/zhitu.mcpb)。 |
| Codex | 在完整版目录运行 `.\install-codex.ps1` 或按安装页给出的命令安装。 |
| Cherry Studio、Cursor、VS Code、OpenCode、Gemini CLI | 在完整版打开 `start.html`，选择客户端，复制对应配置并保留已有服务。 |
| 其他本地 MCP 客户端 | 选择 stdio，执行 `node config.mjs` 获取当前机器的绝对路径。也可克隆本仓库，直接用 node 运行根目录的 `server.mjs`。 |

### DSH 原生插件

在 DSH 终端执行，再重启客户端。若网络限制 GitHub 下载，可使用 [本地安装包](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/dsh-plugin-zhitu.tgz)，把地址替换成带引号的文件绝对路径。

```sh
dsh plugin add https://raw.githubusercontent.com/yv1377/zhitu-career/main/dsh-plugin-zhitu.tgz
```

### 更新和隐私

- 各下载链接指向 main 的当前版本。下载后重新导入对应包。直接从克隆目录运行的用户可执行 `git pull --ff-only`，然后重启服务。
- 桌面助手只监听本机地址，启动时自检，收到操作后才安装、更新或卸载本机技能。遇到用户改动会保留原文件。可点「退出助手」，15 分钟无操作也会退出。
- 求职工具支持岗位检索、详情、技能对比和辅导。完整 MCP 另有可选的 ChatGPT 身份授权，仅管理本机收藏，不同步网站历史。插件不读取客户端密钥。请先脱敏再向客户端提交简历。
- [版本清单](./latest.json) · [SHA-256 校验值](./SHA256SUMS.txt) · [标准插件包](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/zhitu-plugin.zip) · [完整源码与测试](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/zhitu-source.zip)

开发者解压源码后进入 `source`，依次运行 `npm ci`、`npm run build` 和 `npm test`。
