# Bunny空间站

Bunny 空间站：一个**只读指挥台** Mini App（MiniMax Code 插件包）。

面板直接读 Bunny 自己的任务库、会话库与事项镜像，不写 Bunny 任何数据。概览只给「待处理 / 进行中 / 已处理 / 卡住」四个宏观口径，搜索框就在概览里，结果开在二级页。交付物可在面板里预览、在右侧面板打开、在文件夹里定位，或交给系统程序打开；任务能定位到 Bunny 主对话里的原回复，原话可一键带进对话框；任务与事项都能复制 Bunny 原生链接。

设置里可选工作空间目录，面板只体检现状（空目录 / 有内容但乱 / 现成可用），建结构与归纳一律交给 Bunny 在对话里做。首次打开有入驻引导。另附一条记账通道（MCP），供 Bunny 自己往记录区追加交办、事实与交付物。

- 版本：3.4.0
- 形态：MiniMax Code 插件包（`.minimax-plugin/plugin.json` + Mini App + MCP + Skill）
- 运行要求：`mcode >= 3.1.20`，Node.js 18+

## 介绍视频

68 秒介绍片（1920×1080，9.8 MB）：[bunny-station-intro.mp4](./bunny-station-intro.mp4)。在 GitHub 页面上点开后可直接播放。

## 结构

```
.minimax-plugin/plugin.json     插件描述（名称、图标、示例查询）
bunny-station.mcp.json          MCP 服务声明：记账通道 bunny-station
icon.png                        插件图标
package.json                    指向 miniapp/miniapp.json
miniapp/
  miniapp.json                  Mini App 声明（进程运行时、/dashboard 面板）
  client/                       前端：index.html、app.js、views.js、app.css
  node/                         后端：server.mjs 及 tasks / pods / facts / files 等模块
skills/
  bunny-space-station/SKILL.md  记账通道的使用规矩（Bunny 侧）
test/                           103 个用例，覆盖只读边界、审计链、路径逃逸、路由、同步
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
