# JIRA 任务面板（DeepSeek Harness 插件）

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**中文** · [English](README.en.md)

把 JIRA 搬进 DeepSeek Harness：**输入框下方**直接显示当前项目里指派给你的「开启 / 重新开启」任务，**左侧栏**多一个「JIRA 统计」入口，看项目进度、版本进度和版本内的任务清单。只读，不改 JIRA。

<img width="1898" alt="输入框下方的 JIRA 任务面板" src="https://github.com/user-attachments/assets/d14d0bd4-4f9f-4aa8-9af8-b8a02a2b7296" />

---

## 快速开始（3 步）

1. **安装插件**（浏览器 / web 端）

   ```bash
   dsh plugin --profile web add dsh-jira-tasks
   ```

   装完**重启 DSH**。

2. **填 JIRA 地址与令牌**：设置 → **JIRA / Confluence** → 填写地址和访问令牌 → 看到**绿灯**即连通。需要连 Confluence 时，同一页往下填 Confluence 地址与令牌即可；填好后「JIRA 统计」页顶部会出现 **Confluence 空间** 下拉，可为当前项目所在的工作区选择「统计耗用」的发布空间。

   <img width="1590" alt="设置 → JIRA / Confluence：地址、令牌与连接状态灯" src="https://github.com/user-attachments/assets/af5f11c6-aa9a-4c3b-84ca-cff6c0017b22" />

3. **填项目 Key**：点面板标题右侧 **⚙**，填写项目编号（如 `HCPFYH1`），保存即查询。

---

## 界面

| 位置 | 是什么 | 能做什么 |
|---|---|---|
| 输入框下方 | 我的任务面板 | 看本人在「开启 / 重新开启」里的任务，点开进 JIRA |
| 左侧栏「JIRA 统计」 | 项目统计页 | 切项目、看总量与完成率、按版本看进度 |
| 版本列表 → 版本名 | 版本详情 | 看该版本自己的统计（总数 / 已完成 / 进行中 / 待办 / 完成率）与全部任务，点表头排序，本人排最前 |
| 版本任务行 → 右键 / 行末 ⋯ | 统计耗用 | 选工作区会话，统计 token 与思路，新会话发布到 Confluence 并链接 JIRA |

### 1. 我的任务面板

新会话和正在聊的会话都会显示，默认**折叠**成一行标题 + 任务数：

- 点标题展开 / 收起，查看列表（按更新时间倒序，最多 50 条）
- 每条带**状态徽章**（新建 / 进行中 / 其他）、优先级和类型标签
- 点 **⟳** 立即刷新；点任务在**新标签页**打开 JIRA 详情
- 点 **⚙** 改项目 Key 和 JQL

<img width="1972" alt="展开后的任务列表，带状态徽章与标签" src="https://github.com/user-attachments/assets/9f543e04-a5ad-4b86-85c8-baa2de26f44e" />

### 2. 任务统计页

左侧栏点 **JIRA 统计** 打开，与会话无关，是全局页面。

<img width="1400" alt="任务统计页：概览卡片与版本统计列表" src="https://raw.githubusercontent.com/liu3734/jira-tasks-dsh-plugin/main/docs/images/stats-overview.webp" />

- 顶部**一个输入框**：下拉列出你已配置过的项目 Key（标注来自哪个工作区），也可直接输入项目编号回车查询
- 配置了 Confluence 后，刷新按钮右侧会出现 **Confluence 空间** 下拉：给当前项目 Key 所在的工作区选择「统计耗用」的发布空间；不设置时发布到当前用户的 Confluence 个人空间。选择按工作区存放在浏览器本地（和项目 Key / JQL 同一份配置），同一项目 Key 配在多个工作区时旁边还会出现工作区下拉
- **概览卡片**：任务总数、已完成、进行中、待办、完成率
- **版本统计**：按发布日期倒序，每页 10 个版本，底部「上一页 / 下一页」；每行含发布状态、发布日期、任务数、待办 / 进行中 / 已完成与完成率
- **⟳ 刷新**在后台更新，不打断当前内容、不整页闪白
- 切回看过的项目**先用缓存秒开**，再静默刷新
- 自动记住上次看的项目，下次打开直接回来

### 3. 版本详情

点任意版本名进入，顶部概览直接**替换**为该版本的口径（不叠加在项目概览下面），下方是该版本任务列表。

<img width="1400" alt="版本任务列表：点表头排序，本人任务带「我」且排最前" src="https://raw.githubusercontent.com/liu3734/jira-tasks-dsh-plugin/main/docs/images/version-tasks.webp" />

- **顶部概览换成版本口径**：任务总数、已完成、进行中、待办、完成率，只统计 `fixVersion` 等于该版本的任务
- **点表头排序**：编号 / 摘要 / 状态 / 优先级 / 类型 / 负责人 / 更新，再点一次切升降序
- **默认本人任务排最前**，其余按更新时间倒序
- 任务编号可点，在新标签页打开 JIRA 详情
- 「← 返回版本列表」回到上一级

### 4. 统计会话耗用

在版本任务列表里**右键**任意任务（或点行末 `⋯`）→ **统计耗用**：

- **选工作区**：默认带当前 JIRA 项目 Key 的那个工作区，也可切换
- **选会话**：列出该工作区的顶层会话，每页 10 条，可按标题 / 会话 ID 搜索；单次最多勾选 12 个
- **Confluence（可选）**：工作区下方的「Confluence」选择器会在该工作区的 Confluence 空间里按标题模糊搜索页面，并以**树形**展示 — 命中的页面会连同它的父级节点一起保留，可展开 / 收起，点任一节点即可把新报告页创建为该页面的子页面；不选就放在空间根目录
- **统计并发布**：Host 读取所选会话的 `assistant/message.usage` 与 reasoning 块，折叠成 token 汇总和思路摘录
- 然后在该工作区**新建一个会话**（默认使用 **PTC 模式**）：初始提示词只带 JIRA/工作区上下文和会话 ID；新会话先调用 `read_usage_sessions` 按 ID 读取原文，再把报告写成中文 Markdown（以勾选会话讨论的内容、问题与解决概要为主；token 耗用只作附录，不写工具调用细节），最后调用插件工具 `publish_usage_report`：
  - 在统计页顶部给该工作区选的 Confluence **空间**创建页面（没有设置就发布到当前用户的**个人空间**）；若在弹窗里选了页面，就创建为该页面的子页面。页面标题与 JIRA 超链接一致：`JIRA 号 · 耗用 x.xM · N 会话 · 模型信息`（不带日期；标题重复时只加 `(2)` 这类序号）
  - 正文不重复页面标题：发布前 Host 会自动去掉开头的 Markdown 一级标题，直接从「概览」开始
  - 在对应 JIRA 任务上创建 remote link，链接关系为 **spend on**，超链接文本为 `JIRA 号 · 耗用 x.xM · N 会话 · 模型信息`（耗用按 M token（百万）保留 1 位小数）；带 Confluence 图标，重跑时会更新已有的 spend on 链接而不是再加一条
- 新会话会出现在左侧栏，打开可以看到分析过程；完成后它回复 Confluence 页面地址

前提：设置 → JIRA / Confluence 里的 JIRA 与 Confluence 地址/令牌都已配置；Confluence 令牌对所选空间有创建页面权限（没选空间时，账号需要有个人空间）；JIRA 令牌有创建链接权限。页面内容由新会话生成，建议发布前在会话里看一眼。

> 该功能依赖 DSH 0.2.x 起（0.3.x / 0.4.x 沿用）的会话/工作区/查询与工具服务（`sessionController` / `workspaceRegistry` / `sessionQuery` / `tools`）。缺少这些服务时「统计耗用」会提示不可用，JIRA 面板、统计页和设置页不受影响。0.4 起工作区的目录改由默认环境提供（`Workspace.path` 已移除），插件会自动改用 `environments.mainDirectory(defaultEnvironmentId)`，旧版仍回退到 `workspace.path`。

---

## 配置

全部配置都在 **设置 → JIRA / Confluence**（左侧导航，在「Agent 预设」下面）里。插件面板里的同一张卡片是同一个表单，两处都行。

### JIRA 地址与令牌

| 项 | 填什么 | 存在哪 |
|---|---|---|
| JIRA 地址 | 如 `http://jira.example.com/` | 插件配置项，界面可回读 |
| 访问令牌 / PAT | JIRA 个人访问令牌 | 凭据存储，前端只显示「已配置」 |

- 认证方式自动识别：令牌含 `:` 用 Basic，否则用 Bearer
- 留空保存 = 保持原值不变；想退回环境变量，点「清除设置页令牌」
- 地址留空保存 = 清除设置项，回退到环境变量 / 凭据文件里的 `JIRA_BASE_URL`

**连接状态灯**（JIRA / Confluence 分组各一个）：

| 灯 | 含义 |
|---|---|
| 🟢 绿 | 地址与令牌可用，并显示当前登录用户 |
| 🔴 红 | 不可用，显示服务返回的原因（如 401） |
| ⚪ 灰 | 地址或令牌未配置 |

打开卡片会自动探测 JIRA；Confluence 在已填写地址或令牌时也会自动探测。保存后自动重测；点各分组状态灯旁的 **测试连接** 可以用**还没保存的输入**立即验证。

### Confluence 地址与令牌（可选）

同一张卡片的下方有 **Confluence** 分组，填法与 JIRA 相同：

| 项 | 填什么 | 存在哪 |
|---|---|---|
| Confluence 地址 | 如 `http://wiki.example.com/`；Cloud 填到 `/wiki` | 插件配置项，界面可回读 |
| Confluence 访问令牌 / PAT | Confluence 个人访问令牌 | 凭据存储，前端只显示「已配置」 |

- 测试连接探测 `GET /rest/api/user/current`，成功后同样显示当前登录用户
- 认证方式与 JIRA 相同：令牌含 `:` 用 Basic，否则用 Bearer；设置页令牌优先于环境变量
- 地址留空保存 = 清除设置项，回退到环境变量 / 凭据文件里的 `CONFLUENCE_BASE_URL`

### 项目 Key 与 JQL（按工作区保存）

- **项目 Key**：如 `HCPFYH1`，保存后立即查询，该工作区的新会话自动加载
- **JQL**：留空走默认查询，也可自定义，`{projectKey}` / `{key}` 会被替换成项目 Key

默认查询（中文工作流状态名）：

```jql
project = "{projectKey}" AND status in ("开启", "重新开启") AND assignee = currentUser() ORDER BY updated DESC
```

> 用英文状态（Open / Reopened）的团队，在 ⚙ 里填一段自定义 JQL 即可。

### Confluence 空间（按工作区保存）

配置了 Confluence 地址与令牌后，**JIRA 统计**页顶部（刷新 / 更新于之间）会多出 **Confluence 空间** 下拉：

- 选项是当前 Confluence 令牌可见的空间（`/rest/api/space`，按名称排序）；「不设置（发布到个人空间）」保持原来的个人空间行为
- 选好空间后，「统计耗用」弹窗的工作区下方会出现「Confluence」页面树：输入关键词模糊搜索该空间的页面，结果**保留父级节点**、可展开 / 收起，选中节点作为父页面；不选则把报告页放在空间根目录
- 选择存在**该工作区**的本地配置里，与项目 Key / JQL 同一份；右键任务「统计耗用」新建的报告会发布到这个空间，JIRA 链接不变
- 同一个项目 Key 配置在多个工作区时会多出一个「工作区」下拉，可分别设置；选过的工作区按项目 Key 记住，重新进入统计页或打开「统计耗用」时默认仍用它
- 项目 Key 只是手动输入、没有绑定工作区时显示「未绑定工作区」；先在会话面板的 ⚙ 里给该工作区配置项目 Key 即可
- 之后在会话面板 ⚙ 里改项目 Key / JQL 不会清掉已选的空间

### 用环境变量（可选）

不想在界面里填令牌，也可以用启动环境或 `~/.dsh/.credentials.yaml` 里的：

```yaml
JIRA_BASE_URL: "http://jira.example.com/"
JIRA_API_TOKEN: "<PAT 或 user:token>"
CONFLUENCE_BASE_URL: "http://wiki.example.com/"
CONFLUENCE_API_TOKEN: "<PAT 或 user:token>"
```

优先级：

- JIRA 地址：设置页地址 > `JIRA_BASE_URL` > `JIRA_URL`
- JIRA 令牌：设置页令牌 > `JIRA_API_TOKEN` > `JIRA_TOKEN`
- Confluence 地址：设置页地址 > `CONFLUENCE_BASE_URL` > `CONFLUENCE_URL` > `WIKI_BASE` > `WIKI_URL`
- Confluence 令牌：设置页令牌 > `CONFLUENCE_API_TOKEN` > `CONFLUENCE_TOKEN` > `WIKI_TOKEN`

> 已有 wiki 配置（`WIKI_BASE` / `WIKI_TOKEN`）会自动作为回退，无需重复填。

**设置页令牌优先于环境变量**，环境里已经导出 `JIRA_API_TOKEN` / `CONFLUENCE_API_TOKEN` 也能在界面覆盖它。

---

## 桌面端（DeepSeek Harness.app）

桌面端使用独立的 `desktop` profile，且必须用桌面端自带的命令（npm 全局装的 `dsh` 会拒绝操作该 profile）：

1. 先打开一次桌面端（由应用初始化 profile），然后**完全退出**（macOS 用 `Cmd+Q`，关窗口不算退出）
2. 菜单 → **管理 dsh 命令 / Manage dsh Command** → Install，把桌面端自带 `dsh` 装进 PATH
3. 安装插件：

   ```bash
   dsh plugin --profile desktop add dsh-jira-tasks
   ```

4. 重新打开桌面端

> 桌面端与浏览器**配置不互通**：项目 Key / JQL 按页面来源分开存，两边各配一次即可。JIRA / Confluence 地址与令牌来自同一份设置，无需重复配置。

---

## 升级与卸载

```bash
# 升级
dsh plugin --profile web add dsh-jira-tasks@latest

# 卸载（浏览器 / 桌面端）
dsh plugin --profile web remove dsh-jira-tasks
dsh plugin --profile desktop remove dsh-jira-tasks
```

升级后**重启 DSH**。

---

## 常见问题

<details>
<summary>装完后看不到面板</summary>

- 确认已**重启 DSH**（桌面端要完全退出再打开）
- 确认 profile 配置里 `dsh.profile.bundles` 包含 `"dsh-jira-tasks"`（浏览器：`~/.dsh/profiles/web/package.json`；桌面端：`~/.dsh/profiles/desktop/package.json`）。这是最常见的漏装原因，手动追加这一项即可
- DSH 版本需在 `0.1.7` ~ `0.4.x` 范围内（`engines.dsh: >=0.1.7-rc.2 <0.5.0-0`），超出会被跳过
- 桌面端显示「未配置」但记得配过：桌面端与浏览器的项目配置各存一份，需要各配一次
</details>

<details>
<summary>面板显示「查询失败」</summary>

| 提示 | 处理 |
|---|---|
| 未设置项目 Key | 点标题右侧 ⚙ 填项目 Key |
| 未配置 JIRA 地址 | 去「设置 → JIRA / Confluence」填地址 |
| 未配置 JIRA 令牌 | 去「设置 → JIRA / Confluence」填令牌 |
| 401 … | 令牌无效或认证方式不对，重填令牌并用「测试连接」验证 |
| 无法解析 JIRA 响应 | 网络 / 代理问题，检查机器能否访问 JIRA |
</details>

<details>
<summary>点版本名提示「接口返回空响应（HTTP 405）」</summary>

页面已更新但后台进程还在跑旧插件。**完全退出 DSH 再打开**即可（刷新网页不算）。
</details>

<details>
<summary>Confluence 测试连接返回 404</summary>

- Confluence Cloud 的地址要填到 `/wiki`（如 `https://your-site.atlassian.net/wiki`）
- Server / Data Center 一般填根地址（如 `http://wiki.example.com/`）
- 测试连接探测的是 `GET /rest/api/user/current`
</details>

<details>
<summary>统计数字和 JIRA 里不一致</summary>

- 状态归属沿用 JIRA 的 `statusCategory`：工作流里被归为「完成」分类的状态都会算成已完成
- 统计包含子任务
- 单次最多统计 20000 条任务，超出会在页面顶部提示「仅统计前 N 条」
</details>

<details>
<summary>不想用 npm，手动安装</summary>

1. 把本仓库复制为 profile 内的 `packages/dsh-jira-tasks/`（可忽略 `.git/`）
2. 编辑该 profile 的 `package.json`：`dependencies` 加 `"dsh-jira-tasks": "file:./packages/dsh-jira-tasks"`，`dsh.profile.bundles` 加 `"dsh-jira-tasks"`
3. 在 profile 目录执行 `pnpm install`，然后重启 DSH
</details>

---

## 兼容性

| 维度 | 覆盖 |
|---|---|
| DSH 版本 | `0.1.7` ~ `0.4.x`（`engines.dsh: >=0.1.7-rc.2 <0.5.0-0`；0.3.0-rc.1 与 0.4.0-rc.1 实测） |
| DSH 0.4 适配 | 工作区目录读默认环境（旧版回退 `Workspace.path`）；Cordis 关联服务键同时兼容 `remote:<namespace>`（0.4+）与 `remote.<namespace>`（0.3.x） |
| 运行形态 | 浏览器（`dsh web`）、桌面端 DeepSeek Harness.app（Electron） |
| 主题 | 浅色 / 深色自适应 |
| JIRA | Server / Data Center REST API v2，PAT（Bearer）或 Basic 认证 |
| Confluence | Server / Data Center REST API；Cloud 地址填到 `/wiki` |

## License

MIT
