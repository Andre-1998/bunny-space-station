# Bunny空间站

Bunny 空间站：一个**只读指挥台** Mini App（MiniMax Code 插件包）。

面板直接读 Bunny 自己的任务库、会话库与事项镜像，不写 Bunny 任何数据。概览只给「待处理 / 进行中 / 已处理 / 卡住」四个宏观口径，搜索框就在概览里，结果开在二级页。交付物可在面板里预览、在右侧面板打开、在文件夹里定位，或交给系统程序打开；任务能定位到 Bunny 主对话里的原回复，原话可一键带进对话框；任务与事项都能复制 Bunny 原生链接。

设置里可选工作空间目录，面板只体检现状（空目录 / 有内容但乱 / 现成可用），建结构与归纳一律交给 Bunny 在对话里做。首次打开有入驻引导。另附一条记账通道（MCP），供 Bunny 自己往记录区追加交办、事实与交付物。

- 版本：3.4.0
- 形态：MiniMax Code 插件包（`.minimax-plugin/plugin.json` + Mini App + MCP + Skill）
- 运行要求：`mcode >= 3.1.20`，Node.js 18+

## 介绍视频

68 秒介绍片（1920×1080，9.8 MB）：[bunny-station-intro.mp4](./bunny-station-intro.mp4)。在 GitHub 页面上点开后可直接播放。

## 面板怎么把话送到 Bunny 面前

面板自己什么都不干，只负责把这句话送到 Bunny 面前。能送到哪一步，看宿主给不给通道：
1. **这个窗口绑着对话** → 话放进对话输入框，你自己确认后发送（首选，人一直握着发送键）。
2. **这个窗口没绑对话**（面板开在独立窗口里就是这种，宿主会回 `target_unavailable`）→ 面板自己在本地跑一轮 Agent；Bunny 要用工具时，面板上弹一张卡片让你点头，**只放行这一次**，不改你的全局规则。
3. **宿主连 Agent 都不给** → 把这句话原样摆出来，配一个复制按钮，你自己贴到任意对话里。

面板不再把 `target_unavailable` 这种宿主错误码甩给你；任何一条路失败，给到的都是一句人话。把任务或事项「引用」到输入框也是同一套：没绑对话时改成复制，不假装放进去了。

**这一轮用哪个模型，比走哪条路更要紧。** 同一个模型名可以挂在多条 provider 上：一条走套餐额度，一条用你自己的 key。面板开在没绑对话的窗口里时，宿主只能给它运行时默认模型；那个默认落在套餐那条、而套餐额度用满时，每一轮都会失败 —— 宿主只回一句 `The Agent turn failed.`，看起来像面板坏了，其实不是。所以面板先问 `agent.models()`，按「上次跑通的 → 这个对话正在用的 → 运行时默认 → 目录里其它的」顺序试，最多四个，跑通一个就记进偏好，下次直接从它开始。额度真的用完时，面板照实说「额度用完了」，并告诉你怎么办。跑完还可以**在侧栏打开这次对话**接着聊。

## 数据从哪来

面板**先读宿主的公开会话 API**（`session.list()` / `session.get(id)` / `session.observe()`），
公开 API 给不了的才回退到宿主内部结构。每条数据都带「从哪来」，设置页把同一张表摆在明面上。

**公开 API 能给的**：对话名册（标题 / 状态 / agent / 工作目录 / 时间）、单个对话的最新一条回复、
实时事件流。

**公开 API 目前没有暴露、只能读内部结构兜底的**：消息历史与工具调用、交付物清单、待答问卷、
交办任务、我的事项。

内部结构是宿主自己的东西，版本一变就可能读不到，所以公开 API 能给的地方一律不碰内部表 ——
**「对话」这一页一行内部数据都没读**。回退时那条数据会标成「内部结构」，面板不会把内部数据
冒充成公开数据。

## 结构

```
.minimax-plugin/plugin.json     插件描述（名称、图标、示例查询）
bunny-station.mcp.json          MCP 服务声明：记账通道 bunny-station
catalog.json                    目录条目（中英双语）
LICENSE                         MIT
icon.png                        插件图标
package.json                    指向 miniapp/miniapp.json
README.md                       仓库说明（中文，含介绍视频）
README.zh-CN.md                 插件完整说明（中文版）
miniapp/
  miniapp.json                  Mini App 声明（进程运行时、/dashboard 面板）
  client/                       前端：index.html、app.js、ask.js、views.js、app.css
  node/                         后端：server.mjs 及 tasks / pods / facts / files 等模块
skills/
  bunny-space-station/SKILL.md  记账通道的使用规矩（Bunny 侧）
test/                           140 个用例，覆盖只读边界、审计链、路径逃逸、路由、同步、静态资源
```

## 只读边界

- 面板对 Bunny 的任务库、会话库、事项镜像**只读**：`test/*.test.mjs` 里有专门用例，跑完全部接口后库与镜像逐字节不变。
- 记账通道只往工作空间的记录区（`.空间站/`）**追加**写，不写工作空间其它文件，不碰 `bunny.sqlite` 与 `spaces/` 镜像。
- 读取工作空间时只允许 `space.json` 与文件名含「台账」的文件。

## 本地跑测试

```bash
node --test test/*.test.mjs
```

## 安装

把本目录作为插件包加入 MiniMax Code 的本地插件目录（`<dataDir>/plugins/`）后加载，首次打开面板会走入驻引导。
