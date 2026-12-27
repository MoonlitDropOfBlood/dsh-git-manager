# AGENTS.md — dsh-git-manager

面向 AI agent 与协作者的开发指南。**读这里再动手**，尤其"关键机制"和"重要注意事项"。

## 项目是什么

一个 **DeepSeek Harness（DSH）双面（Host + Client）插件**：在 DSH Web UI 中提供完整的 Git 工作区管理面板。

- 唯一入口在 composer 工具行「模式」（access-mode）选择器旁（`conversation.input.left` 槽），hero 空白会话与会话内都渲染这一行；**仅当目标目录是 git 仓库时显示**（probe 60s 轮询缓存，非仓库返回 null）。顶部无其他入口（头部徽章已按用户决策移除）。
- 弹窗尺寸/结构与「设置」面板完全一致：`width:800px; max-width:calc(100vw - 48px); height:min(800px,100vh - 48px); border-radius:24px; background:--dsw-alias-bg-layer-2; box-shadow:--dsw-shadow-lv3`；mask 层 `--dsw-alias-bg-mask-1 + --dsw-mask-blur`，mask 点击与 document 级 Esc 都关闭。
- 同一个 `shell.overlay` 全屏面板，六 Tab：变更 / 分支 / 历史 / 冲突 / Worktree / 设置（remote + config）。**子仓库支持（2026-10-13）**：变更 Tab 按仓库分组聚合（主仓库 + submodule + 嵌套独立仓库），其余五 Tab 顶部有仓库切换器（关键机制 §6，方案见 `docs/plans/2026-10-13-subrepo-support.md`）。v2 起功能全景与全部 Remote 方法契约见 `docs/plans/2026-09-29-full-git-manager-v2.md`（含 P3 候选清单）。
- 历史 Tab 的分支线由 Host 侧 `git-graph.mjs` 的 `computeGraph` 算好 layout，Client 纯 SVG 渲染；**列宽随车道数自适应**（≤8 车道 14px，更多时 `150/lanes` 且最小 5px），图形区封顶 ~170px，防止分支多时把提交内容挤变形。**渲染分层降噪**（设计见 `docs/plans/2026-09-01-history-graph-declutter.md`）：parent 竖线 opacity 0.45 当背景骨架、merge 斜线 0.7/1.25px、collapse 0.55；跨度 >24 行的边做三段式省略（两端实线 stub + 中段 `2 4` 虚线 + 窗口外父画底边 ▾）；悬停某提交时其祖先/后代边 opacity 0.95 加粗并最后绘制（置顶），无关边降到 0.25 倍透明度、无关节点 0.35。
- **diff 一律在独立弹窗（`.gm-diffwin`，Portal 落 body，z-index 1050）中查看**：变更 Tab 点文件、历史 Tab 点提交都会开窗；窗口 Esc/mask 点击只关自身不关面板。**弹层层级（v2 起）**：模块级 `modalStack`（`{close,kind,z}` 栈）替代旧 `modalDepth`——所有弹层（diffwin/Blame/确认框/表单弹窗/冲突编辑器）一律 `ReactDOM.createPortal` 落 body 并注册进栈，document 级 Esc 与 mask 点击只关**栈顶**，面板 Esc 仅栈空时关面板；z-index 阶梯 1000(面板) < 1050(diffwin) < 1100(弹窗，叠层每层 +10，`useModalLayer` 按栈内 dialog 数算 z)。历史提交的 diff 只读；变更 Tab 的 diff 支持 **hunk 级操作**（IDEA 式逐块）：未暂存 diff 每块「暂存此块」（stageHunk，无确认）+「撤销此块」（危险红，二次确认，**确认框必须浮在 diff 窗口之上**——曾因 ConfirmDialog 嵌在 JSX 树内被 stacking context 压住，是实测 bug），已暂存 diff 每块「取消暂存此块」（改动移回工作区不丢内容）。另有 stash 全家、tag、reset（hard 需打字 RESET）、revert、blame、reflog、范围对比、remote/config 管理。
- hunk 操作由 Host `hunkApply` 实现：`getDiff` 重取该文件当前 diff → `extractHunkPatch` 纯函数切出"文件头 + 单 hunk"最小补丁 → 写临时 patch 文件 → `git apply --reverse`（worktree 撤销）或 `git apply --reverse --cached`（取消暂存）；safeJoin 路径防护与 discard 同一道闸，且**必须在 probe.toplevel 跑**（patch 内是仓库根相对路径，cwd 为子目录会匹配不到）。
- **cherry-pick**：历史 Tab 提交 diff 窗口头部「Cherry-pick 到当前分支」按钮（非破坏操作，无二次确认）。Host `cherryPick` 与 merge 同款契约：干净拣选返回 `{picked:true,status}`；**冲突不抛错**，返回 `picked:false` + status，仓库进 CHERRY_PICK_HEAD 态 → 客户端关窗跳冲突页，解决后「继续」（`mergeContinue` = `git commit --no-edit`，MERGE_MSG 已备好原提交信息）完成 pick，「中止操作」走 `abortMerge` 的 `git cherry-pick --abort` 分支（也支持 REVERT_HEAD → `revert --abort`）。sha 入参白名单校验纯十六进制。
- 全屏面板用 `ReactDOM.createPortal(..., document.body)` 落到 body 层（z-index 1000），绕开 `shell.overlay` 槽位宿主 stacking context 的 z-index 锁死问题（详见注意事项 §1）。

## 目录结构

```
dsh-git-manager/
├── package.json
├── index.js              # Host 半：GitManagerService（TypertRemoteService 子类）
├── client.js             # Client 半：__ModuleLoader__ bundle（composer 入口按钮 + 弹窗面板）
├── typert.host.js        # Typert manifest：gitManager 全方法的 zod schema
├── git-core.mjs          # 零依赖：runGit 封装 + 全部查询/变更函数 + 解析器
├── git-graph.mjs         # 零依赖：computeGraph 分支线布局（纯函数）
├── cordis.patch.yml
├── scripts/self-test.mjs # 解析器 fixture + 临时仓库 live 集成测试
├── .github/workflows/release.yml
├── AGENTS.md
├── README.md
└── LICENSE
```

## 关键机制

### 1. DSH 正式插件 = 三件套（Host / Client / Typert）

| 文件 | 作用 |
|---|---|
| `index.js` | Host half：Cordis **类插件**，导出 `GitManagerService`，服务键 `gitManager` |
| `client.js` | Client half：浏览器 UI bundle |
| `typert.host.js` | Host manifest：描述 `gitManager` 服务的 Remote 方法 wire schema |

**关键名字必须一致**：类名 `GitManagerService`、服务键 `gitManager`、invocation id `dsh-git-manager#gitManager/<method>`、`package.json` exports 含 `./package.json`。

### 2. Host 半：类插件 + Remote 方法

```js
export class GitManagerService extends TypertRemoteService {
  static inject = [];
  constructor(ctx, config) { super(ctx, "gitManager"); }
  [Service.init]() {
    markRemoteMethod(this, "probe", "probe");
    // ...全部 58 个方法（v1 30 + v2 21 + P3-A 5：rebasePlan/rebaseRun/fixupCommit/rebaseBranch/lineApply + 子仓库 repoTree/revExists，与 typert.host.js METHODS 同名同序）
  }
  async probe(request) { /* runGit + 解析 → 返回 ok:true,value */ }
}
```

Node ESM 不支持装饰器，`markRemoteMethod(instance, method, exportName)` 手动驱动 `Remote(name)` 装饰器（在 `[Service.init]()` 调用）。

### 3. Client 半：bundle 格式 + 自挂载 Remote + Portal 渲染

```js
window.__ModuleLoader__.load({
  id: "@duke-dsh-plugins/dsh-git-manager",
  factory: (require) => {
    var module = { exports: {} };
    const React = require("react");
    const ReactDOM = require("react-dom");
    const ui = require("@deepseek-ai/dsh-client-ui-primitives");
    // ...
    const passthrough = () => ({ parse: (v) => v });
    const method = (m) => ({ /* ...typeSymbol: dsh-git-manager#GitManager<m>Request */ });
    const CLIENT_REMOTE = { package: "dsh-git-manager", descriptors: ["probe","overview",...].map(method) };
    async function apply(ctx) {
      await ctx.remote.$mount(CLIENT_REMOTE);
      // 挂样式、CSS
      // 注册两个槽：conversation.input.left（composer 工具行唯一入口）+ shell.overlay（面板宿主）
      // shell.overlay 注册的组件里用 ReactDOM.createPortal(panelContent, document.body)
      // 让面板 DOM 落在 body 层（z-index 1000），避开 shell.overlay 的 stacking context 锁死
    }
    exports.apply = apply;
    exports.inject = ["slots", "remote"];
    return module.exports;
  },
});
```

### 4. git-core.mjs 核心约束

- 所有 git 调用走 `runGit(cwd, args, opts)`：`execFile("git", argv, { cwd, windowsHide:true, encoding:"utf8", timeout, maxBuffer, env })`，env 强制加 `GIT_TERMINAL_PROMPT=0` 与 `GIT_EDITOR=true`，BASE_ARGS 前置 `-c core.quotepath=false -c color.ui=false -c i18n.logoutputencoding=UTF-8`。
- **绝不** 拼接 shell 字符串。
- 路径防护（discard 未跟踪 / resolveConflict custom）：`resolve(toplevel, rel)` 后必须以前缀 `toplevel` 开头，否则抛 `GitError("exit", ...)`。
- 错误分类：`GitError.kind` ∈ `missing | timeout | too-large | exit`；`exit` 在 Host 入口再细分（`not-a-repo` / `dubious-ownership` / `auth-failed` / `git-failed`）。

### 5. git-graph.mjs computeGraph

纯函数，输入 `[{sha, parents:string[]}]`（`git log --all --date-order` 顺序），输出 `{ nodes, links, laneCount }`。

`--date-order` 保证父提交晚于子提交出现；toRow > fromRow 恒成立（单测断言）。

Client 渲染时：固定 `ROW_H=32`，`COL_W` 随车道数自适应（≤8 车道 14px，更多时 `150/lanes` 且最小 5px，图形区封顶 ~170px），调色板 12 色写死；同列用竖线、跨列用 cubic bezier 曲线、`toRow=null`（窗口外父）画到 SVG 底部、节点圆 `fill=PALETTE[color]`。

### 6. 子仓库（submodule + 嵌套独立仓库，2026-10-13）

- **发现层 `listSubRepos(rootToplevel)` → `{repos: RepoNode[]}`**（git-core.mjs，Remote 方法 `repoTree({path})`）：两路合并去重——① `git submodule status --recursive`（前缀 ` `=ok / `-`=未初始化 / `+`=指针不符 / `U`=冲突）+ `.gitmodules` 取 name/url（`git config -f .gitmodules --get-regexp`）；② `git ls-files --others --directory --exclude-standard -z` 折叠的未跟踪目录逐个 `probeRepo` 验证是独立仓库（toplevel 必须等于目录自身，普通未跟踪目录不误报；更深层的仓库折叠在同一目录里只发现最外层）。root 恒在 `[0]`，其余按 relPath 字典序；每节点 2-3 个 git 进程、4 并发（自实现 `mapLimit`），单节点失败挂 `error` 不炸整体。
- **RepoNode 契约（strict schema `repoNodeSchema`；JSON-safe：可选字段有值才挂 key）**：`{id=relPath, path(绝对), relPath(posix), name, kind:"root"|"submodule"|"nested", depth, initialized, branch(无则""), detached, unborn, headShort(无则""), dirty{staged,unstaged,untracked,conflicted 恒数字}, error?, submodule?{state:"ok"|"pointer-mismatch"|"conflict", sha(12), recordedSha(12), url}}`；未初始化 submodule 连 `submodule` key 都不挂。Host 侧先 probeRepo 取 toplevel 再发现（client 传子目录也能拿到主仓库视角的树）。
- **porcelain v2 `<sub>` 字段是 4 字符位置型标志（实测解码，勿猜文档字面）**：pos1 `S`=子模块有状态差异（恒 S）、pos2 `C`=子仓库 HEAD≠index 记录指针（未暂存漂移）、pos3 `M`=已跟踪内容脏、pos4 `U`=有未跟踪内容；实测样本 `S..U`/`S.M.`/`SC..`/`SCM.`/`S...`；普通文件恒 `N...`。`attachSubFields`：非 `N` 开头才挂 `entry.subState`（原样）；`entry.gitlink{fromSha,toSha}`（40 位完整 sha，from=hH 旧 / to=hI 新）**仅当指针变更已暂存**（hH≠hI），未暂存漂移只有 subState。
- **嵌套仓库意外 gitlink 陷阱（实测复现）**：`git add` 未跟踪的嵌套独立仓库目录会折成 mode 160000 gitlink（且不在 `.gitmodules`，即 embedded repo）。防护两层：① client「暂存全部」带 `stage {all:true, exclude:[nestedRelPath...]}`（Host 端 `add -A -- . ':(exclude)p'`；**exclude 只在 all 模式生效，且暂存全部必须传仓库 toplevel**）；② 「删除全部未跟踪」由 `discardFiles` 的 `containsGitDir`（有界扫描 ≤6 层/≤2000 项，`.git` 文件也算——P1 递归删除后漏检代价=删库，预算已放宽）跳过含 .git 的路径，index.js 把 `skipped` 从 status 提升为 `{status, skipped?}` envelope，UI 出 warn 提示。
- **containment**：`validateRepoPath(root, p)` 与 safeJoin 同一套 resolve 归一化教训，win32 额外 `toLowerCase()` 比较；子仓库 path 只从 `repoTree` 下发，各操作的路径防护仍走各自现有 safeJoin 闸。
- **Client 模型**：GitPanel 以 `repoSel{root,id}` 派生 `activeRepoId`/`scopedRepoPath`，六 Tab 的 `repoPath` 全部换源为 scoped（切仓库先清 status 防串仓；Host 未上线 repoTree 时整体回落旧行为）；变更 Tab 按仓库分组聚合（root 组复用面板级 status 不双拉，其余 initialized 节点并行拉取 + 30s 轮询），组内操作传该组自己的 toplevel；`RepoSwitcher` 仅 `tab!=="changes"` 时渲染；提交框带仓库 select。
- **submodule 管理五方法（P2，2026-10-13）**：`submoduleInit/Update/Sync/Deinit/Add`（git-core.mjs 段尾）——参数一律 **`subPath`**（相对 toplevel 路径，过 safeJoin；仅 add 的 `--name` 才是注册名）；update/add 走 runGitNet（clone 可能联网 180s）；本地路径 url 自动前置 `-c protocol.file.allow=always`（显式用户操作，权衡见代码注释）；**`submoduleAdd` 捕获 `A git directory ... is found locally` 残留错误后以 `--force` 重试一次**（卸载后重加必现，勿退化）；deinit subPath 必填（不带 `--` 会清全部），UI 侧必须 `force:true` 与弹窗文案对齐；**`git submodule status` 的 `-` 前缀 = 工作副本未 populate（非未注册），init 后仍为 `-`，UI 必须 init+update 成对调用**（F2 实测）。设置 Tab「子仓库」管理区 + 变更 Tab 组头「初始化」+ 头部「Fetch 全部 / Pull 全部」的 e2e 见 `scripts/cdp-e2e-p2.mjs`（27/27，含 Portal 输入 `Input.insertText`、多行同名按钮按行定位等踩坑记录，方案 §11）。

### 7. Worktree 作用域与行内状态（2026-10-20，方案 `docs/plans/2026-10-20-worktree-review-scope.md`）

- **动机**：linked worktree 在工作区外、`repoTree` 不发现它，变更 Tab 看不到其改动；且 Host 全部方法本就以 `probeRepo(path).toplevel` 运行，对 worktree 目录天然可用——缺的只是 client 作用域与入口。
- **作用域优先级 `worktree > 子仓库 > 主仓库`**：GitPanel 级 `wtScope{root,path,branch}`（root 不匹配即整体失效，面板重开自动回主仓库）；`enterWorktree` 同时清空 `repoSel`（与子仓库作用域互斥）并切到变更 Tab；`.gm-wt-scope` 作用域条给「返回主仓库」。作用域期间：RepoSwitcher / Fetch-Pull 全部批量按钮隐藏、六 Tab 徽标改按作用域仓库 status（不再聚合主仓库树）、**变更 Tab 退化为单组视图**（`repos` 置 null + `rootIsScoped` 视为 true，组状态复用面板级 status，组内操作照常走该组 toplevel = worktree 目录）。
- **探活 effect deps 必须是 `scopedRepoPath`**（曾只挂恒定的 `repoPath`，作用域变化不重探——注释与行为不符的存量 bug，本次修正）；作用域目标不可用（被删/外部 remove）时自动 `setWtScope(null)` 回主仓库重探，面板不会停在「不是 git 仓库」死态。
- **行内状态（B）**：`getWorktrees` 对非 bare 条目限 4 并发（`WORKTREE_CONCURRENCY`，mapLimit）跑 `getStatus` 富化——`dirty`=statusSummary 四数字恒挂、`ahead/behind` 仅有 upstream 才挂、`headShort`=headSha 前 12 位非空才挂、失败只挂 `error`；bare 跳过。`worktreeSchema` 同名 optional 字段，**无新增 Remote 方法**。client 行渲染 `2+ 1~ 3?` 计数串 / 冲突红点 / `↑n ↓n` chip；WorktreesTab 15s 轮询，add/remove/prune 的返回值就是最新列表（含富化）直接采用。

## 开发 / 验证

```bash
npm run check            # 全部 JS 语法检查
npm test                 # 自测（解析器 fixture + live 集成）
dsh plugin --profile web add D:\ai-projects\dsh\dsh-git-manager   # 本地安装/重装
```

改插件后**必须重启 DSH** 生效。手动验证清单见 `docs/plans/2026-08-23-dsh-git-manager.md` §9。

## 常规注意事项

- **index.js 必须 `export default GitManagerService`（大坑，实测）**：cordis loader 的 `unwrapExports` 取 `exports.default ?? exports`——ESM 命名空间对象（只有命名导出、无 default）不是合法 plugin，registry 直接抛 `invalid plugin, expect function or object with an "apply" method, received object`，**整个 DSH 起不来**。memory-manager / archive-manager 都有 `export default <Service>`；方案文档最初漏了这行。**node --check 与 self-test 都发现不了**（都不校验模块形状），只有真实 boot 才暴露。
- **typert.host.js 必须导出 `TYPERT` 对象且 shape 严格（实测）**：dsh-typert-loader 的 `validateTypertManifest` 要求 `export const TYPERT = { package, face:"host", schemas:[], invocations:[...], model:{services:[...], events:[], objects:[]} }`。service 需 `key/exportName/members(数组, 每项 kind∈{method,property,...}+name+signature)/types(数组)/tags+description+summary+jsDoc`。缺 `model.events`/`model.objects` 数组、或只导出 model/invocations 而不导出 TYPERT，boot 报 `no TYPERT manifest object` / `TYPERT.model.events must be an array`。invocation 的 parameters/result codec 必须 `mode:"strict"` 且 **`schema`（zod v4 实例）与 `create: () => schema` 双形态并存**（见下方 0.1.7 跨版本条目）。
- **profile package.json 绝不能写 BOM（大坑，实测）**：DSH 的 `readProfileManifest` 直接 `JSON.parse` profile 的 `package.json`；任何 UTF-8 BOM 都会让它抛 `Unexpected token '﻿'` 崩溃——**整个 profile 起不来**（dump-config 和真实启动都崩）。Windows PowerShell 的 `Set-Content -Encoding UTF8` 默认写 BOM；改 `~/.dsh/profiles/web/package.json` 必须用无 BOM 编码（`.NET WriteAllText + UTF8Encoding(false)`，或 `dsh plugin add` 官方路径）。
- **本地装完必须验证 boot manifest，而不是只信 `dsh plugin add` 成功**：`dsh --profile web --dump-config | findstr git-manager` 确认 entry 进组合树 → 起独立端口实例 → 抓 HTML 的 `__DSH_BOOT__` 看 `id:"@duke-dsh-plugins/dsh-git-manager"` 是否出现 → 按下方 0.2.0 条目抓 `__DSH_BOOT__` entry 里的 combo URL 验证 client bundle 200。loader import 失败（如缺 default 导出）会**静默剔除 client bundle**（`processOne` 对 fiber 未挂载的 entry 直接 `table.delete`，不报错），表现为"Host 不崩但入口消失"。
- **弹窗层级**：本插件**不**直接用 `shell.overlay` 渲染 DOM——因为该槽宿主在 AppFrame 的 `.overlayLayer`（`position:absolute; z-index:20`）内，子元素 z-index 被 stacking context 锁死，dsh-better-sidebar（z-index:25）会把面板盖住。**修复**：面板用 `ReactDOM.createPortal(..., document.body)` 渲染到 body 层（`position:fixed; z-index:1000`），赢过一切页面层。注意 React 树仍属于 `shell.overlay` 槽（props / 生命周期完整），只是 DOM 出口换了。**绝不要**手动 `appendChild` 把 React 管理的 DOM 挪到 body（会偷走 React 节点导致下次调和 NotFoundError）——portal 才是官方逃生口。
- **颜色一律走 dsw token，禁止硬编码 hex/rgba（用户实测反馈）**：亮/暗主题下硬编码色必有一边翻车。映射规则：警示横幅 `state-warn-tertiary`/`state-warn-label`，错误 `state-error-primary`+`interactive-bg-hover-danger`，成功 `state-success-primary`，**主按钮用 `button-info-fill`/`button-info-hover`+`#fff`（与 composer 发送按钮完全一致，实测取自 InputBar.primary；`button-primary-fill` 是黑白反色对比风格，曾用错被用户指出）**，选中态 `specific-sidebar-nav-item-active`（与设置导航一致），次要文字 `label-secondary/tertiary`。需要"某颜色的 15% 透明底"时用 `color-mix(in srgb, var(--dsw-...) 15%, transparent)`（WebView2/Chromium ≥111 支持）。图标不依赖 ui-primitives 的 Icon 导出（共享模块表不保证有），一律内联 SVG（stroke=currentColor）。
- **会话头部槽位 kit**：`conversation.session.header.actions` 是 session-scope 槽，owner props 是空对象 `{}`，只有 framework 注入的 `sessionId`/`useSession`/`useProjection`——**没有** `useSessions`/`useWorkspaces`（那是 root-scope 槽才有）。要拿会话 cwd 用 `props.sessionId` + `ctx.sessions.list`（ObservableSnapshot: getSnapshot + subscribe，可直接喂 useSyncExternalStore）。
- **composer 工具行入口槽 `conversation.input.left`（实测）**：session-scope list 槽，位于 composer 卡片内工具行左端、紧跟常驻 chrome（access-mode/plan/attach）——即"模式选择器旁边"的正确挂载点（右下角 FAB 会与其他插件冲突，已废弃）。标准 kit **含** `useSessions`/`useWorkspaces`/`useInput`/`inputActions`，比 header.actions 全；hero 空白会话的 composer 同样渲染这一行，一个槽位覆盖两种上下文。同类还有 `conversation.input.right`（send 按钮左侧）。
- **factory 作用域没有 `remote`（实测踩坑）**：组件都定义在 bundle factory 作用域，而 `remote = ctx.get("remote.gitManager")` 是 `apply()` 的局部变量——组件里裸引用 `remote` 会 ReferenceError。若抛在**异步 effect** 里则不崩 React 树、组件只是静默永不渲染（曾有组件因此长期不可见且无任何报错）。规则：组件一律从 `props.remote` 取，由 apply 内 wrapper（`ComposerGitButtonSlot`）注入；self-test 有静态守卫。
- **路径归一化（review 教训）**：`safeJoin` 接收 `git rev-parse --show-toplevel` 输出的 toplevel；Windows git 输出**正斜杠**（如 `D:/repo`），而 `node:path.resolve` 归一为**反斜杠**（`D:\repo`）。如果直接 `startsWith(toplevel + sep)` 会永远 false，所有合法路径被误判越界。正确做法：`const root = resolve(toplevel)`，再用 `startsWith(root + sep)`。
- **MERGE_HEAD 路径（review 教训）**：`git rev-parse --git-dir` 在 cwd=toplevel 时返回相对路径 `.git`；`existsSync(join(gitDir, "MERGE_HEAD"))` 必须先 `resolve(cwd, gitDir)` 归一化到绝对路径，否则 MERGE_HEAD 检测落到 DSH 进程 cwd 上、永远 false，合并进行中 banner 不会出现。
- **continueMerge 守门**：MERGE_HEAD / CHERRY_PICK_HEAD / REVERT_HEAD / rebase-merge / rebase-apply 全部不存在时**必须抛错**——否则 `git commit --no-edit` 会提交 staged 内容，得到一个意外的"空 commit"。`git-core.mjs:continueMerge` 已加守卫（cherry-pick/revert 冲突解决后同样由此完成，commit 成功自动清状态文件）。
- **不要直接编辑 `~/.dsh/profiles/web/cordis.yml`**（生成文件，patch 覆盖在 `cordis.patch.yml`）。
- `cordis.patch.yml` 顶层是 patch 数组：`- insert:` 新增、`- id:` 覆盖。
- `client.js` 用 `require("react")` 与 `require("react-dom")`（bundle 模块表提供），**不要** `import`；不用动态插件的 styles/host 全局。
- 组件类型全部 bundle 作用域定义一次（内联创建会导致 React 每次 remount 丢输入态）。
- typert result schema 是 strict：Host 返回结构与 schema 逐字段一致。
- 危险操作全部 UI 二次确认；force push 只用 `--force-with-lease`。
- **skip-live 不算 PASS**：`scripts/self-test.mjs` 在 git 不可用时跳过 live 测试并以 exit 1 退出——把"绿"误读为通过会让静默跳过的 bug 上线。CI 跑测试必须用真实 git。
- **子仓库暂存/删除双重防护不许绕过（2026-10-13）**：未跟踪的嵌套独立仓库被 `git add` 会变成意外 gitlink（embedded repo）、被删除会连历史一起没——`stage` 的 exclude 与 `discard` 的 skipped 是硬防护，UI 与测试都不得提供/断言「直接暂存/删除嵌套仓库目录」的路径；详见关键机制 §6。新版 git 做 file 协议 `submodule add` 测试 fixture 必须 `-c protocol.file.allow=always`。
- **gitlink 冲突解决禁止用 `checkout --ours/--theirs`（P1 实测推翻契约，勿退化）**：这两个选项对 mode 160000 未合并条目是**静默空操作**（exit 0、三阶段原样保留），随后的 `git add` 记的是子模块工作副本 HEAD——ours/theirs 会产出同一指针。正确机制是 `resolveGitlinkConflict`（git-core.mjs）：`update-index --add --cacheinfo 160000,<stage sha>,<file>` 直接写 stage0（选中侧为删除时 `--force-remove`），随后仅当子仓库干净时 best-effort `checkout --detach` 同步工作区。另：**两侧指针互为祖先时 git 会 fast-forward 指针自动和解**，冲突 fixture 必须在 submodule 内造分叉提交（self-test 与 scripts/cdp-e2e-p1.mjs 注释都有记录）。
- **`git apply` 会按 smudge 过滤器重写行尾（实测）**：在 `core.autocrlf=true` 的机器上，`git apply --reverse` 还原 hunk 后整个文件变 CRLF（git status 因归一化不显示差异，行为同 `git restore`，属正常 git 语义）——但自测里对文件内容做逐行断言必须先 `.replace(/\r\n/g, "\n")` 归一化，否则在这类机器上必挂。
- **Remote 返回值必须「网关 JSON-safe」（大坑，实测）**：dsh-api-gateway 的 `decode()` 在 zod parse **之后**还跑 `assertJsonValue`——显式 `undefined` 的 own key（zod `.optional()` 会原样放行 parse 输出里的 undefined！）、schema 声明外的 `null`（如 `union(boolean,string)` 里塞 null）、非 plain object、循环引用，一律抛 `business result failed boundary validation`，**客户端 RPC 永久 pending、无任何报错，UI 静默无数据**（实测症状：入口按钮在真仓库里也不出现，因为 probe 响应被网关吞了）。规则：可选字段**有值才挂 key**（`if (x !== undefined) out.x = x`），union 里的空值用 `false`/`""` 不要用 `null`。self-test 的 `wire:` 守卫会用真实 git 仓库的返回值跑 strict schema + 等价 assertJsonSafe 复刻——**新增/修改 Remote 方法的返回结构必须过它**。
- **headless `--dump-dom` 抓不到"RPC 回来才渲染"的组件（实测）**：Edge headless 在 virtual-time 耗尽时 dump，不等真实 fetch 往返——像 ComposerGitButton 这种 probe 门控的组件在 dump 里永远缺席，stderr console 也有截断/丢失。验证这类 UI 用 CDP：`--remote-debugging-port=9223` 起 headless Edge，然后 `node scripts/cdp-e2e.mjs <pageUrl> 9223 8000`（Node 内置 fetch/WebSocket 连 `/json/list` 拿 target，真实 sleep 后 `Runtime.evaluate` 读 DOM 与 console）。**e2e 的层级断言（撤销此块→确认框>diff 窗口）需要目标仓库有未暂存文件**，而 hero 页工作区=持久化的 defaultWorkspaceId（真实 profile 里是用户常用目录，不能弄脏）——受控跑法（2026-09-29 实测）：临时 `DSH_HOME`（工作区注册表在其 `storages\workspace.json`，新 home 即全新状态）+ `profiles\web` 用 **junction** 指回真实 profile（删除连接必须 `cmd /c rmdir <junction>`，**绝不** `Remove-Item -Recurse` 连接目录，会穿进真实 profile 删库）→ 全新状态时 `initializeDefault` 把默认工作区建在固定的 `<Documents>/deepseek-harness/default-workspace`（Host 拥有，不随进程 cwd）→ 预置该目录为含未暂存改动的 git 仓库再跑 e2e。跑完删 fixture 与临时 home，恢复一切。**测试会话排障（2026-09-29 实测）**：多个 Edge 实例残留或复用 user-data-dir 会串会话，症状=页面 `unauthorized`、console 刷 `[connection] connection lost`、probe 门控按钮不渲染（看起来像插件坏了）；判别法=curl `/api` 带 cookie 一切正常而页面内 fetch 返回 unauthorized → 是测试会话问题不是插件 bug。清理必须按 `Win32_Process.CommandLine` 匹配测试 profile 名精确杀进程，**绝不盲杀 msedge.exe**（用户正开着浏览器）。
- **worktreeAdd 成功后会自动把新 worktree 注册为 DSH 工作区**（client 侧 `ctx.get("workspaces").create({path})`，host 侧 `createCanonical` 按 canonical 路径去重，重复注册安全）。动机：DSH 文件沙盒 `writableRoots` = `workspaceRoot + /tmp + tmpdir()`（`dsh-sandbox` 纯路径前缀判定，**无 git/worktree 感知、无注入点**），worktree 建在工作区外时 agent 在 workspace-write 下不可写；注册为工作区后开会话即成为 workspaceRoot。UI 反馈：Worktree tab 顶部 `.gm-notice` 绿色提示。服务不可用时静默跳过（不报错）。
- **Remote RPC 可脱离浏览器直接 curl 测（实测）**：`POST http://127.0.0.1:<port>/api/<namespace>/<method>`，body `{"type":"client-request","rpcId":"<uuid>","method":"<namespace>/<method>","payload":{"args":{"request":{...}}}}`，返回 `{"type":"server-response","rpcId":...,"result":{"ok":true,"value":<方法返回值>}}`——注意 result.value 里还套着方法自己的 `{ok,value}` 包络（client 侧 `unwrap` 就是处理这个）。分层排障时先 curl 证明 Host 链路通，再查浏览器侧。
- **strict codec 必须「双形态」：`schema`（zod 实例）与 `create: () => schema` 并存（2026-09-24 实测 21 个 typert-loader 版本矩阵）**：DSH ≤0.1.6-alpha.1 的 typert-loader / typert-registry / api-gateway 校验并使用 `codec.schema.parse`；≥0.1.6-alpha.2（含 0.1.6-alpha.2…0.1.7-rc.2）改为校验 `codec.create()` 工厂、网关解码走 `codec.create().parse(...)`，**完全不认 `schema`**。两代各看一个键、互不检查对方，两键并存才能跨版本——只写 `schema`，0.1.6+ 上 `ctx.remote.$mount(CLIENT_REMOTE)` 注册时抛 `strict codec has no create() factory`，client `apply()` 整体失败、槽位不注册、**入口按钮不出现（症状=「插件加载不上」）**；Host 侧 typert manifest 同样被 0.1.6+ 的 typert-loader 拒绝。`typert.host.js` 的 `invocationOf` 与 `client.js` 的 `method()` 两处都要双形态，self-test 有静态守卫；`node scripts/check-typert-loader.mjs <dsh-typert-loader/lib/index.js 绝对路径>` 可对任意版本 loader 校验 manifest（0.1.7 需 `npm pack @deepseek-ai/dsh-typert-loader@0.1.7-rc.1` 解包，并在其 package/node_modules/@deepseek-ai 下挂 schemastery 链接才能 import）。
- **宿主版本声明（dshmarket 显示/筛选/安装阻断的数据源）**：`package.json` **顶层 `engines.dsh` 与 `dsh.engines.dsh` 双位置同值声明**（dshmarket 两处都读、顶层优先；#577 注释说生态两个位置都发），当前为**单一区间** `>=0.1.0-rc.7 <0.5`（v1.7.3）——与 peer `@deepseek-ai/dsh-typert-protocol` 保持同 range，因为 dshmarket 显示的是全部声明的**交集**，同值才显示成单条而非 `A ∩ B`；market 以 `includePrerelease` 求值 → 卡片显示"宿主要求"、通过"适配本机 DSH 版本"筛选、不触发安装阻断。改 engines 必须同步改 peer。`<0.5` 归一为 `<0.5.0-0`：放行 0.1.x/0.2.x/0.3.x 与 0.4.0-alpha/rc/0.4.0/0.4.9，拒 0.5.0-alpha.1/0.5.0；旧的多段 caret 写法（`^0.1.0-rc.7 || ^0.1.1-rc.0 || ^0.2.0-rc.1 || ^0.2.1-rc.0 || ^0.3.0-rc.1`）已按「单一区间」约定换掉，self-test 的静态守卫改成区间语义判定（上下界 + 预发布比较）。`client.js` 取 remote 服务改 `ctx.get("remote:gitManager") || ctx.get("remote.gitManager")`。
- **dshmarket 的 peer 诊断按 npm 默认预发布准入求值，同 tuple 候选缺失即告警（2026-10-19 实测，v1.6.1 修复）**：市场「检查」里的 `peer range … does not match resolved X` 警告出自 dshmarket `src/check.ts satisfiesRange`（**不带** includePrerelease）——带预发布标签的版本只会被「同 [major,minor,patch] tuple 且自身带预发布」的候选接纳。多段 caret 时代靠补同 tuple 候选（`^0.1.1-rc.0`）消警，resolved 取 `插件嵌套 node_modules ?? profile 提升 ?? host 安装`（本机实测曾被解析进插件自己的嵌套 node_modules `0.1.1-rc.2`）。**改成单一区间后这条告警可能回归**（区间里没有 0.3.0/0.4.0 同 tuple 的预发布比较子）：它是市场诊断的警告口径，不影响 boot 硬门（硬门用 `includePrerelease:true`）；self-test 里对应的 `npmAdmits` 守卫已随区间语义移除。
- **0.2.0 起 DSH 有「运行时兼容硬门」，不覆盖即拒装/跳过加载（实测，0.2.0-rc.1）**：`dsh-app-boot.evaluatePluginCompatibility` 对 `peerDependencies` 里**每个** `@deepseek-ai/dsh` / `@deepseek-ai/dsh-*` 做 `semver.satisfies(runtime, range, {includePrerelease:true})`，不满足 → 安装被 plugin-manager 拒绝（`installation rejected`，带 `allow-version` 豁免出口）、已装的在 boot 组合树里被跳过。0.2.0-rc.1 无法加载的根因就是 peer 只写 `^0.1.0-rc.7`。**0.3/0.4 起门禁改为「有顶层 `engines.dsh` 就只看它」**（peer 只在没有 engines.dsh 时才逐条评估），所以三处必须同串：`engines.dsh`、`dsh.engines.dsh`（市场读）与 `@deepseek-ai/dsh-typert-protocol` peer。其余链路 0.1.7 → 0.2.0-rc.1 实测全兼容：TYPERT manifest 校验、codec `create()` 工厂、网关 `create().parse`+`assertJsonValue`、`__ModuleLoader__.load`、`conversation.input.left`/`shell.overlay` 槽位、`/api` RPC 包络都不变。
- **0.2.0 起插件 client bundle 不再走 `/plugins/<pkg>/client.js` 单文件路由（实测，0.2.0-rc.1）**：改为 combo 端点 `plugins/??<pkg>/client.js&rev=<10位hash>`，每个 bundle 的准确 URL 在 boot 页 HTML 的 `__DSH_BOOT__` JSON 里（entry `{id,url,rev,inject}`），直接抓该 entry 的 `url` 拼 `http://127.0.0.1:<port>/<url>` 验证 200；`/api` RPC 需要 cookie——先 `GET /?token=<启动打印的token>`（会 set-cookie 并 302 到 `./`）再带 `-WebSession` POST。boot 页里搜到 bundle id 不代表渲染 OK，最终以 CDP e2e（`scripts/cdp-e2e.mjs`，v2 起验证 apply 冒烟行 + 入口按钮 + 面板六 Tab + 提交框 + **P0 层级断言（确认框 z-index>diff 窗口 + elementFromPoint 遮挡 + Esc 三级逐层）** + stash/tag/设置主路径）为准。
- 发布 npm 必须 `--registry=https://registry.npmjs.org`（本机默认 registry 被 npmmirror 覆盖）。
