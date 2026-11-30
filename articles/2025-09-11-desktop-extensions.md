# Desktop Extensions: One-click MCP server installation for Claude Desktop（把 MCP server 装成"双击即装"的扩展包）

- **日期**：2025-09-11（补充收录，2026-11-30）
- **链接**：https://www.anthropic.com/research/desktop-extensions
- **分类**：Engineering（MCP / 分发与打包）
- **作者**：Anthropic MCP / Product Engineering 团队（后续更新：2025-09-11 文件扩展名从 .dxt 改为 .mcpb）

## 【讲了什么】

MCP 协议解决的是"Agent 怎么连接本地能力"，但安装环节一直是摩擦重灾区：装 Node.js 或 Python 运行时、手改 JSON 配置、处理依赖冲突、没有发现机制、更新要手动重装。这篇文章推出 Desktop Extensions：一个 `.mcpb` 打包格式（zip 压缩包），把 MCP server 及其全部依赖打成一个文件，用户在 Claude Desktop 里点一次"Install"就完成安装。

包里唯一必须的文件是 `manifest.json`，其余按 server 类型（node / python / binary）组织。Anthropic 把复杂性收进了宿主：内置 Node.js 运行时、自动更新、敏感配置（API key 类）存进操作系统 keychain。manifest 里可以声明 `user_config`，比如要求用户填 api_key 并标记 `sensitive: true`，宿主就会在启用前向用户收集、存入系统密钥库、启动时把 `${user_config.api_key}` 模板替换成真实值；`${__dirname}` 则替换为扩展解压目录的绝对路径。作者还给了 Node.js 和 Python 两种完整示例，以及含 repository、homepage、documentation 等字段的全量 manifest。

## 【关键洞察】

1. **摩擦成本决定了生态的边界。** 文章反复强调的现象是"能力很强但用户装不上"。从分发学角度看，一个协议的普及瓶颈往往不在协议本身，而在安装链条上每一步的失败率相乘：npm install 成功率 × 手动改配置成功率 × 依赖解析成功率，每多一步，非技术用户的到达率指数级下降。`.mcpb` 把链条压缩到"下载 + 双击 + 点安装"三步，本质是把安装问题从"用户环境"转移到"打包者环境"——依赖问题在安装前就解决掉了，而不是留给用户现场调试。

2. **打包格式的核心是 manifest，manifest 的核心是"声明式依赖清单"。** 这和 apt/dpkg、npm、Android APK 的设计同构：包本身不执行安装逻辑，宿主按 manifest 声明执行。值得注意的两个声明：一是 `sensitive: true` 的 user_config，把密钥管理从"让用户自己写配置文件"升级为"宿主托管进 OS keychain"，秘密的存储位置由平台保证而非用户自律；二是 `${__dirname}` 这类模板变量，把"解压到哪"这种运行时信息变成包内可解析的符号，使包在任意机器上都可安装而无需硬编码路径。这两点其实是所有本地扩展生态都会撞上的问题。

3. **"内置运行时"是用宿主体积换用户零依赖。** Claude Desktop 直接捆绑 Node.js，代价是宿主 App 变重，收益是用户不再需要装任何运行时。这个 tradeoff 只有在"安装体验优先于二进制体积"的消费级场景才成立。对开发者工具链，同样的思路就是 nix、devbox、uv 这类"环境即声明"的方案。本质原理：当安装者的技术水平不可控时，唯一的解是把运行时确定性从用户侧移到分发侧。

4. **自动更新 + 版本化 manifest（mcpb_version）是长期兼容的地基。** 扩展会在新版本可用时自动更新，说明分发通道不只是安装，还是持续供给。`mcpb_version: 0.1` 的 spec 版本号意味着 Anthropic 预留了破坏性变更的升级路径，而不是把格式焊死。格式设计留版本号，和 API 留版本路径是同一件事：都承认"第一版一定会错"。

## 【落到你手上】

1. **给 HanaAgent 的 MCP 能力对标一遍 `.mcpb` 的 manifest 设计。** HanaAgent 现在装 MCP 还是手动配 JSON。可以当天动手：按文章字段抄一个最小 manifest 规范（name/version/server.type/entry_point/user_config），把你在用的一两个 MCP server 打包成 zip，看 HanaAgent 的配置层能不能吃"manifest 驱动安装"。不急着做产品，先把"secret 托管进 keychain + user_config 收集"这两个环节想清楚，这是最容易被手写配置搞砸的地方。

2. **114 服务器上的 Qwen 推理服务打包成"一键安装脚本 + manifest"。** 你的推理服务现在部署依赖手动操作。仿照扩展包思路：写一个 manifest（依赖清单 + 需要用户提供的项，比如模型路径、端口、API key）+ 一个安装脚本，目标是从空机器到服务跑起来只跑一条命令。这是把"我自己能装"变成"我明天不记得细节也能装"，对你这种靠记忆维护多台机器的玩家是刚需。

3. **验证一下 Tailscale 内网分发扩展包的路径。** 如果 HanaAgent 未来有扩展包机制，分发天然可以走你已有的 tailnet：包放 NAS，客户端从内网拉，不经过公网。今天可以先手工做一次端到端：在 Mac 上把某个 MCP server 打成 zip 放 NAS，让 114 上的服务或另一台设备拉下来解压跑起来，验证"内网包分发"这条链是否顺畅。零成本，半天内可验证。

## 【原文摘录】

> We kept hearing the same feedback: installation was too complex. Users needed developer tools, had to manually edit configuration files, and often got stuck on dependency issues.

> The only required file in a Desktop Extension is a manifest.json. Claude Desktop handles all the complexity.

> Sensitive configuration like API keys are stored in the OS keychain.
