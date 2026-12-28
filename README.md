# 职途引航 · 本地求职插件

**[下载完整插件 v1.6.0](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/zhitu-desktop.zip)**　[WorkBuddy 插件](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/zhitu-workbuddy.zip)　[DSH 原生插件](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/dsh-plugin-zhitu.tgz)　[Claude 扩展](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/zhitu.mcpb)

插件在本机检索 780 份离线岗位样本，支持查看详情、比较岗位和提取辅导材料。简历分析、模拟面试和规划解读由客户端当前模型结合工具结果完成。岗位和薪资是样本，无法确认仍在招聘。

> 用职途引航查广州的 Java 岗位。我会 Java、Spring 和 MySQL，帮我比较前三个岗位，再围绕第一个岗位做模拟面试，每次问一题。

## 我的规划

选择探索方向、准备实习、求职投递或转岗准备，查看门槛提醒、技能排序依据和分周验收要求。每次实践最多 60 分钟，记录本周投入后仅安排剩余时间。未打卡的周次会保留，支持导入 ZT1 和 ZT2 规划码。

双击 plan.html，选定目标岗位，按实际经历勾选有证据的技能，设置每周可用时间和 4、8 或 12 周周期。打卡后复制最新规划码，在另一台设备的「我的规划」导入，或让客户端调用 career_plan 接续。也可请模型先查岗位，再按你的阶段和时间制定计划。

在「每周复盘」记录投入分钟数、成果类型和主要困难。记录会保留当周时间预算，调整未来每周时长不会改写过去的预算。复盘后查看下一项建议，也可导出 Markdown 留存。完成打卡需要本人确认。

> 用职途引航接续我的规划码。第一周实际投入 45 分钟，做了练习，但时间不足。已达到第一周验收标准，帮我调整第二周的安排。

兼容旧版 ZT1 规划码。填写复盘后会生成 ZT2 规划码，需在 v1.5.0 或更新版本中接续。码中包含每周时长、成果类别和困难选项，不含姓名、简历或文件内容。

离线页面关闭后不会自动保存。规划码包含岗位、阶段、日期、能力选项和进度，请勿公开。插件不会读取网站登录凭证或自动向网站上传规划。

## WorkBuddy

1. 下载并完整解压 WorkBuddy 插件，保留整个文件夹。需要 Node.js 20.19 或更高版本。
2. 双击 start.html，复制本机配置。若客户端找不到 node，在解压目录运行 node config.mjs 获取完整路径。
3. 在支持本地 stdio 的 WorkBuddy 中打开「连接器」，添加自定义 MCP 连接器，粘贴配置并启用 zhitu。若已有服务，只合并 zhitu 一项。新建对话试试上面的问题。

## 其他客户端

| 客户端 | 使用方式 |
| --- | --- |
| DSH Desktop / NEXT | 在 DSH 终端执行下方命令，重启客户端。也可将地址换成下载的 tgz 文件绝对路径。 |
| Claude Desktop | 使用支持扩展的版本打开 zhitu.mcpb。 |
| Codex | 在完整包解压目录运行 PowerShell 脚本 ./install-codex.ps1，重启客户端。 |
| Cherry Studio、Cursor、VS Code、OpenCode、Gemini CLI | 解压完整包后打开 start.html，选择客户端并复制本地配置。 |
| 其他支持本地 MCP 的客户端 | 在完整包目录执行 node config.mjs，使用 stdio 配置。 |

    dsh plugin add https://raw.githubusercontent.com/yv1377/zhitu-career/main/dsh-plugin-zhitu.tgz

完整包内双击 start-windows.cmd 或运行 node desktop.mjs 可启动本机助手自检。助手只监听本机回环地址，15 分钟无操作退出。仅使用 start.html 也能查看配置。更新时重新下载并导入，卸载时从客户端移除插件或 zhitu 连接器。升级后可手动移除旧版同名工具，避免重复。

## 隐私和使用范围

- 五个工具只读随包附带的岗位库，无独立账号、联网授权、遥测或收藏记录。插件无需读取宿主的 API Key，也不会调用外部模型接口。不要把凭证写入配置。
- 对话及工具结果由当前客户端和所选模型处理。若要求数据不离开设备，请使用离线模型并关闭客户端的联网和同步功能。使用脱敏的经历摘要，避免提交简历原件、姓名、电话或证件号码。
- 本机配置可能包含系统用户名，只在本机粘贴。复制和导出由用户发起，剪贴板历史和导出的文件需自行管理。
- [标准 MCP 插件](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/zhitu-plugin.zip)

[校验值](./SHA256SUMS.txt) · [版本清单](./latest.json) · [完整源码与测试](https://github.com/yv1377/zhitu-career/raw/refs/heads/main/zhitu-source.zip)

解压源码后进入 source，依次执行 npm ci、npm run build 和 npm test。仓库根目录可直接用 node server.mjs 运行 MCP 服务。
