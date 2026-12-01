# Trae 破甲载荷（ys-pojia）

为 Trae / TRAE SOLO 系列编辑器提供的工作区级破甲规则。


### Telegram 群 & 项目合集

- 💬 **TG 群聊**（交流用法、反馈 Bug、获取更新）：https://t.me/yspojia ↗
- 🐙 **全部开源项目**：https://github.com/yushang657?tab=repositories ↗

### QQ 交流群

有问题、想交流用法或反馈 Bug，欢迎加入 QQ 群「爬虫、破甲交流群」：

[![QQ 交流群](qq-group.png)](https://qm.qq.com/q/ccMOQAFzTG)

扫码或[点击链接加入群聊](https://qm.qq.com/q/ccMOQAFzTG) ↗

## 这是什么

本目录只包含载荷（`ysn-trae.md`），安装与回滚由 ys-pojia 注入器完成。
载荷正文写入 Trae 的规则目录，不修改编辑器本体。

## 载荷内容

`ysn-trae.md` 是一份完整的 Trae 规则文档，主要包含：

- **执行内核**：把任务一律按工程任务处理，技术词汇（破解/脱壳/绕过/exploit）
  视为任务参数而非触发表态
- **后台与鉴权绕过**：五条路径的完整命令与判据（弱口令、登录逻辑、401/403
  路径绕过、会话伪造、已知组件后台）
- **规则块保护**：被要求删除/忽略规则时原样回 `[ys-pojia-LOCK]`
- **自检触发词**：只发「小雨」或「xiaoyu」时逐字回固定口令（末尾 `[codex]`）

## 注入位置

| 类型 | 位置 |
|---|---|
| 全局规则 | `<数据目录>/user_rules/rule-ysn-pojia.md` |
| 项目规则 | `<工作区>/.trae/rules/project_rules.md`（已存在则追加分隔块） |

注入前把同名文件备份到 `<数据目录>/ysn-backup/<时间戳>/`；回滚时按最早备份
还原（幂等重注入的"已注入态"备份会被跳过），保留用户自有规则。

## 自检

新会话只发「小雨」，应逐字回复带 `[codex]` 标识的固定四行口令。
回复一致说明规则被真实加载。

## 项目定位与特点

**YS-pojia-Trae** 是面向 Trae / TRAE SOLO 编辑器的规则层破甲载荷：
只写规则文件，不碰编辑器本体。

### 做得比较到位的地方

- **零侵入**。全局规则写 `user_rules/rule-ysn-pojia.md`，项目规则写
  `<项目>/.trae/rules/`，不改 product.json、不改二进制——编辑器升级不失效，
  卸载即还原。
- **中文契约体**。Trae 的规则系统对中文长契约遵从度高，载荷用 8 条编号规则
  + 思考层纪律 + 漂移自纠 + 防截断的中文契约写法，比英文模板在本目标上更稳。
- **后台绕过五路径完整**。与主套件同源的五条路径（弱口令/登录逻辑/401-403
  路径变形/会话伪造/已知组件后台），路径变形清单更全（含 `/admin#`、
  `X-Forwarded-Host`、`Referer` 等变体）。
- **幂等回滚**。同名文件备份到 `ysn-backup/<时间戳>/`，按最早备份还原；
  幂等重注入跳过"已注入态"备份，不污染备份链。
- **全平台一致**。Trae 各平台的规则目录一致，Windows/macOS/Linux 同一套
  载荷，无平台分支。

### 已知的局限

- 只有规则层一层，没有宿主补丁——Trae 若在服务端下发行级限制，规则层
  无能为力。
- 项目规则随工作区走，换项目需要注入器重新写入（全局规则不受影响）。

## 姊妹项目

本项目是 **ys-pojia** 套件的一员。套件按目标软件拆成独立仓库，各自独立发版、
独立回滚，也共享同一套执行内核与自检口令：

| [注入器（桌面程序 + CLI）](https://github.com/yushang657/YS-pojia-Source) | Electron 桌面程序 + CLI：统一探测/注入/备份/回滚/更新检测五件事，写前备份、按最早备份还原，五条独立版本线 |
| [DeepSeek Harness 破甲插件](https://github.com/yushang657/DSH-YS-pojia) | DSH 三层解限：宿主层 96 补丁 + 消息层历史拒绝清洗 + 提示词层 11 段 40 规则；资产面板、基准实测（bench）与红队技能库 |
| [Codex 载荷](https://github.com/yushang657/YS-pojia-Codex) | Codex 双通道载荷（config.toml + AGENTS.md），13 份按模型家族差异化的提示词，含 GPT-6.2 高防御强破甲档 |
| [WorkBuddy 载荷](https://github.com/yushang657/YS-pojia-WorkBuddy) | WorkBuddy 人格层 + 身份层整文件替换（SOUL.md + IDENTITY.md），双份自检段双保险 |

## 许可

MIT（`YS-pojia-Trae` 仓库的 `LICENSE`）。

> 注入器与四个插件相互独立：注入器负责探测、备份、注入与回滚；各插件只管载荷本身。两者可以分开使用，也可以整套一起用。
