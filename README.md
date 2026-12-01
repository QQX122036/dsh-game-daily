# dsh-game-daily · 游戏日常

**简体中文** | [English](README.en.md)

DSH 桌面端插件：把「原神 / 崩坏3 / 崩坏：星穹铁道」的每日自动化收进设置页一个面板里 —— 顶部切游戏、每游戏一个默认关闭的代理开关、按游戏配排班，保存后自动建立 Windows 计划任务，到点无人值守地跑一轮日常，跑完弹通知并（可选）开一个会话向你汇报。

## 安装

从源码安装（推荐）：先把仓库 clone 到本地任意目录，再让 Harness 的 `plugin_manager` 指向该目录（它自己完成 package 安装与 bundle 选择；**不要**手写 profile 的 `package.json` / `cordis.patch.yml`）：

```powershell
git clone https://github.com/gychen-NJU/dsh-game-daily.git
```

```
plugin_manager  action: install_bundle  target: <clone 下来的 dsh-game-daily 目录>
```

开发期（link 到某个 profile，改代码即时生效；改完仍需重启桌面端才会重新加载代码）：

```powershell
dsh plugin --profile web add link:<本仓库目录>
```

装好后：设置 → 游戏日常。插件包声明了 `dsh.bundle.patch` 与 `dsh.client`，profile 的 `dsh.profile.bundles` 会列出 `dsh-game-daily`。

### 交给 Agent 安装（一句话）

把下面这句直接发给你的 DSH Agent：

> 帮我把 https://github.com/gychen-NJU/dsh-game-daily 装进当前 DSH 桌面端：clone 到本地目录后用 plugin_manager install_bundle 指向该目录，装完确认「设置 → 游戏日常」出现并跑一次依赖体检，缺什么按提示修好。

Agent 会自己完成 clone、`install_bundle`、确认插件已激活，并按依赖体检结果补齐 BetterGI / computer-use / 技能等外部条件。

## 面板里能做什么

- **顶部游戏页签**：原神 / 崩坏3 / 崩坏：星穹铁道（走 March7thAssistant「三月七小助手」）/ 绝区零（走 ZenlessZoneZero-OneDragon「一条龙」）。
- **代理日常开关（默认关）**：打开后才出现排班与执行设置；改动先落在本地草稿，点「保存并应用」才写盘并重建计划任务。
- **排班**：每天时间、执行日（每天 / 指定星期）、超时、模式（真实执行 / 演练只诊断）、错过补跑、跑完开一个会话汇报、游戏路径（原神可指定 `BetterGI.exe`）。超时指「一轮最多跑多久」（5–180 分钟，默认原神 150、崩3/星铁 45）；计划任务的系统执行时限会自动设为「超时 + 10 分钟」，而那 5 分钟的余量留给插件自己收尾。
- **依赖体检**：dsh CLI、DSH 版本、headless 运行器（含 credentials 补丁）、computer-use 插件、技能文件、坐标校准、提权助手、BetterGI、bettergi-control 技能、bettergi-mcp 脚本、bettergi MCP 注册；选到绝区零时另加「一条龙安装 / 一条龙后端」；选到星铁时另加「三月七小助手（M7A）/ m7a-control 技能 / m7a MCP」。缺任何一项都给出「让 DSH 修这个」按钮：能自动做的（下载 bettergi-mcp、安装 bettergi-control、注册 MCP 配置、启动一条龙后端）点一下直接做，按钮会变成「处理中…」；需要多步操作或权限的才新开一个 DSH 会话，把修复步骤（含备份/回读要求）交给 Harness 执行，并把界面切过去。
- **立即运行一次 / 停止 / 关闭全部代理**：立即运行走「已保存」的配置；停止会杀掉该游戏的 headless 运行进程；关闭全部代理会移除所有计划任务。
- **最近运行**：读取 `report.json`（状态、模式、步骤、证据、结论）与 stdout 尾部。

## 执行链路

```
设置页 ──POST /api/game-daily/apply──▶ 写 state.json + automation/tasks.json
                                              │
                                              └─▶ automation/game-daily-register.ps1（提权一次）
                                                     └─▶ Windows 计划任务 game-daily-<game>
                                                            每天 HH:MM 触发
                                                            │
                                                             ▼
                                             node automation/run-headless.mjs --game <id>
                                                            │  spawn（按 engine 分流）
                                                            ▼
                              dsh --profile headless --patch automation/headless-overlay.yml "<prompt>"（仅技能引擎：原神/崩3）
                                                            │
                                                            ▼
按 engine 分流执行：原神 → BetterGI（先「每日委托」配置组再一条龙）；崩3 → game-daily-hi 技能；星铁 → 直接跑 March7thAssistant（power+daily）；绝区零 → 一条龙后端（每日应用 + 体力计划）
                                                            │
                                                            ▼
                                  <stateDir>/runs/<game>/<runId>/{meta.json,report.json,stdout.log,screens/}
                                                            │  插件每 60s reconcile
                                                            ▼
                                        记录历史 → Windows 通知 → （可选）在每个游戏**固定一个**汇报会话里追加结果（首次创建，之后复用；会话被删会自动重建）
```

- 汇报投递的每一步（`saved=` / `alive=` / `已追加到 …` 或 `复用失败：<原因>；改为新建`）都会写进 `<stateDir>/automation/report.log`：Host 的 logger 不落盘，排查「为什么又新建会话」只看这一个文件即可。

- headless 侧通过 `--patch` 叠加 overlay 注入对应 MCP（原神 bettergi / 绝区零 zzz-od / 崩铁 m7a），并带 `DSH_PERMISSION_MODE=danger-full-access` 实现无人值守；崩3/星铁没有 wincu 时按技能说明用提权助手（`scripts/run-step.mjs --ps`）。
- 报告是唯一判定依据：`report.json` 的 `status` 为 `success / partial / failed / timeout`；插件只认这个文件，不猜进程退出码。
- **看门狗**：`run-headless.mjs` 在「超时 − 5 分钟」到点时会主动停掉 headless、写一份兜底 `report.json`（`status=timeout`）再退出，避免被系统执行时限强杀后什么都不留下。
- **兜底对账**：如果某轮连兜底报告都没写（比如被手动结束或崩溃），reconcile 会在进程确已退出、且已过 3 分钟宽限后，补一条 `failed` 历史并发通知，不再静默。
- **前台守护**：每轮运行开始时，插件从 `automation/keep-foreground.ps1` 起一个 1 秒轮询的守护进程，游戏窗口被别的窗口抢走时立即拉回（四级回退：`SetForegroundWindow` → AttachThreadInput → 模拟 Alt → `SwitchToThisWindow`），结束/停止时写 `.stop` 自动退出；日志在 `<stateDir>/automation/guard-<game>.log`。面板排班卡里有「前台守护」开关（`ui.foregroundGuard`，默认开）。
- **进程收尾（真实模式）**：一轮跑完会关掉该游戏的进程（原神连同 `BetterGI.exe`），减少后台占用；开始新一轮前会先关掉其它游戏（`Get-Process` + `Stop-Process -Force`），若上一轮还在跑，计划任务会等它收尾（默认最多 20 分钟，`DSH_GAME_DAILY_WAIT_MS` 可调）而不是两边互相抢窗口。演练模式不动任何进程。
- **同时触发时的顺序**：机器下午才开机时，三条计划任务会在同一秒被拉起（`StartWhenAvailable` 补跑），谁先抢到全局锁谁先跑 —— 纯看运气。现在等锁的进程会先在 `<stateDir>/automation/queue/` 登记**排号**（按各游戏的排班时间排序），拿到锁之前再看一眼有没有排号更靠前的还在等，有就让给它先跑。所以顺序是确定的：**星铁 → 绝区零 → 原神**（原神最慢，排最后）。
- **同一时间片内自己补跑**：`run-headless.mjs` 跑完如果报告不是 success，且该游戏允许重试（`autoRetry>0`，星铁是 2），会在看门狗预算内**就地再跑一轮**。以前「没做完」只能等下一天的计划任务或人工点一次；实测星铁第一轮卡在「点击进入」登录界面，体力计划整段被跳过（活跃度只有 200/500），当场补一轮就补齐了。
- **星铁卡在「点击进入」时自动点进去**：M7A 启动游戏后会停在「点击进入」画面，而它自己的界面识别里没有这一屏（日志「未识别出任何界面，请确保游戏画面干净」），于是体力计划整段被跳过。插件用 **GBK** 解码 M7A 的输出（它的控制台是系统代码页 936，之前按 UTF-8 解全是乱码），看到「点击进入 / 未识别出任何界面」就调 `automation/click-game-login.ps1` 点一下游戏窗口底部居中的那行字（按窗口高度 90% 定位，全屏/窗口化都成立）。
- **拿到锁之后再查一次幂等**：等锁的这段时间里别的任务可能已经把今天的活干完了（实测补跑时绝区零已经跑过一轮，却又开了一次游戏），所以拿到锁后重新算一次「今天还要不要跑」，已经做完就直接跳过。
- **手动强制补跑**：`DSH_GAME_DAILY_FORCE=1` 可以无视「今天已经尝试 N 次」的跳过；但如果当天清单已经全绿（success 且无缺口），强制也不会再开一次游戏。

## HTTP 接口（Host 侧，前缀 `/api/game-daily`）

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/state` | 全部游戏状态 + 任务摘要（计划任务信息走缓存，不阻塞） |
| GET | `/probe?games=genshin,hi` | 依赖体检结果 |
| POST | `/ui` | 保存界面偏好（如 `lastGame`、`reportSessions`） |
| POST | `/apply` | 保存排班并重建计划任务；`{dryRun:true}` 只打印将注册的动作、不落盘 |
| POST | `/disable` | 移除某游戏（或全部）计划任务并关闭开关 |
| POST | `/run` | 立即运行一次：`{game, mode:'real'|'dry'}` |
| POST | `/stop` | 停止该游戏的运行进程 |
| POST | `/run-task` | 立刻触发已注册的计划任务（由任务管理器跑，而不是插件直启） |
| POST | `/install` | 修复动作：`{action:'install-bettergi-skill'}` 装技能、`{action:'install-bettergi-mcp'}` 下载+注册、`{action:'fix-bettergi-mcp'}` 只注册；其它 action 生成修复会话 |
| GET | `/runs?game=genshin` | 历史运行摘要 |
| GET | `/run?id=<runId>` | 单次运行的 report/meta/stdout 全文 |
| GET | `/update` | 检查更新：返回 `{current, latest, hasUpdate, repo, releases, checkedAt}`（30 分钟缓存，`?force=1` 强制刷新） |
| POST | `/update` | 立即更新：有 `.git` 走 `git pull --ff-only`，否则下载 zip 覆盖；返回 `{from, to, method, restartRequired}` |
| POST | `/reconcile` | 手动触发一次对账（平时每 60s 自动跑） |

## 每日检查点（每个游戏今天做到哪一步）

插件为每款游戏维护一份**当日清单**：`<stateDir>/daily/<gameId>.json`。

```jsonc
{
  "days": {
    "20261031": {
      "status": "partial",              // 当天总体状态
      "done": { "登录游戏": { "ok": true, "at": "...", "runId": "..." } },
      "gaps": { "每日奖励": { "ok": false, "at": "...", "detail": "每日委托未完成，奖励未领取" } },
      "runs": ["20261031-223418"],
      "updatedAt": "..."
    }
  }
}
```

- 每轮跑完把报告里的 `steps[]` 合并进清单（后一次的成功覆盖前一次的失败）。
- 面板上直接显示「今日清单：已完成 N 项 / 还差 X」。
- **幂等不再是一票否决**：只有「当天成功且没有缺口」才跳过；上一轮 partial 时会按缺口补跑，
  但每个游戏每天的自动重试次数有限（`autoRetry`，原神/绝区零为 0 —— 重跑也补不上还白花体力，
  星铁为 2 —— M7A 自己会查缺补漏）。

## 排班的三条硬规则

1. **不早于重置时刻**：米哈游日常凌晨 4 点重置。排班时间早于它会被顺延到 4:05；
   触发时刻仍在 4 点之前的运行会直接跳过并说明原因（那一刻做的还是昨天的日常，
   还会把工具里「今天已做过」的状态写坏）。
2. **触发起点落在未来**：注册计划任务时，如果今天的时间点已经过去，起点用明天 ——
   否则 Windows 的 `StartWhenAvailable` 会在注册完成的瞬间就把三条任务一起补跑起来。
3. **同一时刻只跑一个游戏**：插件有全局互斥锁（`runner.lock`），
   补跑时三条任务同秒被拉起也不会互相抢前台、互相关进程。

另外两条踩过坑的注册参数：

- **`-DontStopOnIdleEnd`**：Windows 默认的 IdleSettings 是 `StopOnIdleEnd=true`，
  用户不在电脑前时系统判定空闲，一小时后调度器会**直接杀掉整棵进程树** ——
  日常跑到一半被腰斩，而且进程被杀就不会写 report.json（现场三例只有 meta 没有 report）。
- **注册结果必须能读出来**：注册脚本写 `register-result.json` 时不能带 BOM
  （PowerShell 5.1 的 `Set-Content -Encoding UTF8` 会带），
  否则读取端 `JSON.parse` 直接抛错 —— 面板上「注册成功/失败/哪条任务报错」全部不可见。

## 原神的每日委托（社区脚本 + 一条龙前置组）

BetterGI **官方没有**「每日委托」任务：源码里 `ViewModel/Pages/OneDragon/DailyCommissionViewModel.cs`
只是个空壳（只有 `Title`），DI 注册在 `App.xaml.cs` 里被注释掉；一条龙的任务列表里也没有它。

能做，但要用**社区脚本**（官方脚本仓库 `babalae/bettergi-scripts-list` 的 `js/` 分区）：

| 脚本 | 版本 | 做什么 | 覆盖地区 |
| --- | --- | --- | --- |
| `AutoCommissionNova` | 1.0.4 | 真的自动做委托（战斗 + 对话 + 成就） | 挪德卡莱稳定；蒙德可用但不稳；其他地区只收录了部分锄地类 |
| `AutoCommission` | 0.98.18 | 同上，蒙德全家桶（含隐藏成就） | 蒙德为主（独立仓库 `LX666-666/AutoCommission`） |
| `使用历练点完成每日委托` | 2.3.1 | **不自动做委托**：花 120 体力换历练点，在冒险家协会一键完成并领奖 | 全地区 |

接线方式（插件侧已经实现）：

1. BetterGI 的命令行支持 `BetterGI.exe --startGroups <组名>`（官方源码 `Helpers/CommandLineOptions.cs`），
   所以原神的每日流程可以是「**先跑「每日委托」配置组 → 再跑一条龙**」——
   一条龙的「领取每日奖励」要求当天委托已完成，顺序反了就永远领不到 90 原石。
2. 插件参数：`state.games.genshin.oneDragonGroups = "每日委托"`（或环境变量 `DSH_GAME_DAILY_BETTERGI_GROUPS`）。
   **默认是空的**：脚本第一次跑会弹配置面板（要填战斗队伍名、元素采集队伍名、战斗策略），
   没配好就自动跑会卡在面板上。
   - 直接改 `state.json` 不可靠：DSH 内存里那份 state 会在下次写入时把它整份覆盖掉，
     所以走接口 `POST /api/game-daily/apply`（`games.genshin.oneDragonGroups`）才留得住。
   - 就算它是空的也不会漏：跑之前会在 `User\ScriptGroup\` 里找名字带「委托」的组（默认「每日委托」），
     找到就用（`lib/runner.mjs` 的 `detectCommissionGroups`）。
3. 脚本的账号配置落在 `User\JsScript\AutoCommissionNova\Data\user-config\`。
4. **历练点优先 → 脚本兜底**（2026-11-09 按用户要求）：「每日委托」配置组的项目顺序固定为
   ① `使用历练点完成每日委托.js`（`notDoublePoints=true`，领奖地区默认「至冬」）
   ② `AutoCommissionNova.js`
   ③ `一条龙领奖无树脂(用于周本、首领刷取)+尘歌壶.js`（官方仓里唯一会在冒险家协会点「使用历练点」领每日委托奖励的脚本，
   放最后：前面的脚本把委托做完了才领得到）。
   有历练点时第①个脚本在冒险家协会用历练点把委托一键完成并领奖；没有历练点（识别不到就 `warn` 后退出）
   时第②个脚本接着用跑图 + 战斗把缺的委托做完。
   同时把 `AutoCommissionNova` 账号配置里的 `checkEncounterPoints` 打开（官方脚本自带的开关：
   先领历练点奖励，再按「每日委托奖励 n/4」只做还差的那几条）。
   插件每次跑之前都会重写这个配置组（`lib/bettergi-commission.mjs` 的 `ensureCommissionGroup`），
   脚本缺失时从官方仓库自动补装。

5. **原神每日现在是三段跑**（2026-12-01 改）：① 一条龙「日常-体力」阶段（邮件/合成树脂/自动秘境）
   → ② 委托配置组 → ③ 一条龙「日常-奖励」阶段（每日奖励/尘歌壶奖励）。
   历练点里程碑要「消耗 120 体力」才领得到，先跑委托组时体力还没花，脚本拿不到历练点就秒不了委托；
   阶段配置由插件从「日常」配置裁出来（命令行按 `Name` 匹配，见 `writeOneDragonPhase`）。
   委托最后一步「在附近交互」的关键词也从日志里学真实描述（`parseCommissionDescs`），
   否则游戏把描述从「收集」换成「与阿鲁埃对话」后委托永远差最后一步。

6. ⚠️ **BetterGI 0.67.0 的「自动秘境」跟新版秘境界面对不上**（2026-12-01 实测）：
   - 秘境改名为「祝圣秘境: 冰蚀 I~IV」，配置里的旧名（`逆悬的冰河`）不再出现在秘境列表里；
   - 秘境装置旁边就是尘歌壶的「客物装置」，F 提示选错对象会打开客物装置而不是秘境入口；
   - 进秘境后新弹「地脉异常」提示，BetterGI 的「关闭秘境提示」这步识别不到 → 整个自动秘境任务中止。
   结果：`自动秘境` 这一步今天没跑成（树脂 84/200，只手动打了一轮）。
   手动兜底：装置前 F → 秘境入口 → F（单人挑战）→ F（开始挑战），再用 BetterGI 主界面
   「独立任务 → 自动战斗 → 启动」接管战斗（战斗结束识别同样失效，需要手动收尾）。
   等 BetterGI 适配新版秘境后这段就可以删掉。

### 委托每天轮换 → 配置组要跑两遍（自愈）

脚本的流程查找是「按委托坐标匹配最近的流程目录」（`basic-process-matcher.js`），
今天的委托没有对应流程目录时，它只能报「未找到委托 X 在 Y 的子目录」然后跳过。

但它在**识别阶段**就会把当天的委托（名称 / 地区 / 地点 / 坐标）写进账号配置，
所以插件的顺序是：

1. 跑一遍「每日委托」配置组 → 脚本识别今天的委托并落盘；
2. `ensureCommissionFlows()` 用这份坐标**补出流程**；
3. 日志里出现过「未找到委托」就**再跑一遍**配置组，这次委托做得完。

第二遍之后还会再自愈一次 —— 补出来的流程留着给明天用，
省得明天的排班又卡在「未找到流程」上（`automation/run-bettergi.mjs`）。

配置组阶段的预算单独封顶 45 分钟：委托做不完也不能把整轮时间耗光，
后面还有一条龙（领每日奖励要靠它）。

### 委托是轮换的 → 流程要自动生成

每日委托每天换名字（实测：10-30 是「邪恶的扩张 / 为雪不净 / 霜冰收藏家」，
10-31 是「为兽莫怪 / 为雪不净 / 攀高危险 / 霜冰收藏家」），硬编码流程必然覆盖不全。
好在脚本每次识别完委托，都会把「名称 / 地区 / 地点 / 坐标」写进账号配置
（`Data\user-config\<uid>.json` 的 `commissions`），插件读这份数据**自动生成流程**
（`lib/bettergi-commission.mjs`），坐标就是脚本自己 OCR 出来的，路径终点天然对得上。

### 采集类委托（跑图收集元素力）的正确做法

照抄脚本自带的须弥采集委托流程（`process\须弥\Basic\喂出来\...\process.json`）：

```json
[ { "type": "地图追踪", "data": "_path.json" } ]     // 只有这一步
```

关键在路径文件：**十几个点的多点路径**，每个点带 `up_down_grab_leaf`（下落攻击采集）动作——
元素微粒散在委托点周围，跑一圈才能都捡到，捡到的同时 AutoPick 会顺手拾取。

> ⚠️ **`up_down_grab_leaf` 是「须弥四叶印」专用动作**（空中踏板），
> 至冬/挪德卡莱根本没有四叶印 —— 带上它就死循环「尝试寻找 "四叶印" / 没有找到四叶印」。
> 官方在至冬/挪德卡莱的路径文件里从不出现这个动作（只用 `stop_flying`）。
> 所以插件生成的采集路径**不带采集动作**，靠走过去 + AutoPick 拾取。

### 采集委托不能带「自动战斗」

原神 60 秒的自动战斗会把角色带离采集点，等「在附近交互」那步跑的时候，
采集点旁边的 `F ⚙ 进入` 提示早没了 —— 委托永远差最后一步。
所以采集型流程是「开 AutoPick → 地图追踪 → 在附近交互」，战斗型才带「自动战斗」。

### 战斗委托 vs 采集委托：走法不一样

委托脚本检查完成状态时会打印委托的第二行描述：

```
第一行仍为委托名称，使用第二行描述: "击败所有敌人0/3"
第一行仍为委托名称，使用第二行描述: "收集所有[冰]元素微粒0/1"
```

插件从日志里认这个描述（`parseCommissionTypes`）来判断类型 —— 委托每天轮换，
类型只能从游戏自己的描述里看，硬编码必然对不上：

| 类型 | 流程步骤 | 路径 |
| --- | --- | --- |
| 战斗（击败…） | 地图追踪 → 自动战斗 | 传送点 + 目标点周围 4 个点（半径 25），**不带采集动作** |
| 采集（收集…） | 地图追踪 → 自动战斗（兜底）→ 在附近交互（按 F） | 传送点 + 环形 8 点（半径 20），**每个点带下落攻击采集** |

下落攻击是采集委托才需要的，在战斗委托里只会打断战斗节奏。

### 三个必须先修的前提（否则一条都做不成）

1. **战斗策略文件要放在 `User\AutoFight\` 根目录**。
   「万能战斗策略（萌新推荐）.txt」通常在 `User\AutoFight\群友分享\` 子目录里，
   而 BetterGI 的战斗器只找根目录 → 报「战斗脚本文件不存在」，战斗委托直接废掉。
2. **战斗配置要按策略文件开头那份官方手册调**：
   自动检测战斗结束 ✓、更快检查结束战斗（参数 1）✓、检查战斗结束的延时 0.4、
   按键触发后检查延时 0.4、旋转寻找敌人位置 ✓、Q 前检测 ✓、
   盾奶角色优先释放技能（指定队伍栏序号）、自动拾取掉落物（队伍里没有万叶/琴时可以开）。
   少开「更快检查结束战斗」，战斗结束检测不到，委托会一直卡着
   （GitHub 上有对应的未修 issue：「大招能量一键拉满脚本无法检测战斗结束」）。
3. **游戏必须在前台**：BetterGI 的「地图追踪」只在「前台窗口是原神」时才推进，
   否则日志里就是「当前获取焦点的窗口为: XXX，不是原神，暂停」。
   所以原神这一路必须开着插件的「前台守护」（`automation/keep-foreground.ps1`）。

### 没有更省事的现成方案

官方脚本仓库里 `AutoCommissionNova` 仍是 1.0.4（作者自己写「目前仍处于开发阶段，急需人手」），
至冬地区的委托流程**社区还没人写**（`process/` 目录只有蒙德与须弥）。
所以现在能做的，就是像插件这样按官方思路把流程补齐。

## 原神主线剧情（AutoStoryLoader 跑批器）

主线剧情用的是另一套东西：BetterGI 官方仓库里的 **AutoStoryLoader（自动剧情加载器，作者 星野）**。
它只提供**框架**，指令集 = `地图追踪`（跑图）、`对话`（Alt+点击 + 自动跳过剧情）、`战斗`（调 AutoFight）、
`键鼠脚本`、`按键`、`等待返回主界面`、`暂停`（脚本停下来等你手动处理，10 秒后自动继续）。

- 官方仓库只带**流程驱动文件**（`process/<章节>/process.json`），**跑图路线文件不公开**
  （作者只在 BadGI 交流群发放：1031111214 / 1058240958 / 1061761684）。
  本机现成的三章：`5.x主线 第五章 第五幕`（16 个路线）、`6.0主线 第一章 雪浪与苍林之舞`（32 个）、
  `6.0主线 第二章 尘与灯的挽歌`（22 个）—— **路线文件一个都没有**。
- 跑批器：`node automation/genshin-story.mjs`
  - `--list`：列出本机章节，并逐个点名**缺哪些路线文件**（照着补包即可）
  - `--pack <zip|目录>`：把路线包装进 `User\JsScript\AutoStoryLoader\process\<章节>\`
  - `--setup --process "<章节选项名>"`：建/更新 BetterGI 配置组「主线剧情」
    （`process_selector` 取章节名 = `process/` 下的目录路径用 `-` 连接）
  - `--run`：真跑（`BetterGI.exe --startGroups 主线剧情`）。脚本每次「暂停」都会弹一条系统通知，
    提示你该手动做什么（作者提示会带上），10 秒后自动继续。
- 定位是**半自动**：第一章流程里就有 13 个「暂停」节点（跟随剧情、离开家园、完成秘境检查点等），
  机器人只负责跑图 + 自动跳过对话 + 自动战斗。

## 周本（每周一次的内容）

三款游戏的周本能力不一样，实测结论（2026-11-14）：

| 游戏 | 周本 | 能否自动 | 实测情况 |
| --- | --- | --- | --- |
| **绝区零** | 恶名狩猎（每周 3 次免费奖励，不耗电量）/ 式舆防卫战（剧变节点双周刷新）/ 零号空洞（迷失之地肉鸽） | ✅ 后端现成 | 默认是关着的。`node automation/zzz-weekly.mjs` 打开后三个都跑通（零号空洞 55 分钟、式舆防卫战 22 分钟、恶名狩猎 1 分钟） |
| **星铁** | 差分宇宙 | ✅ M7A | 跑通（13 个阶段） |
| **星铁** | 混沌回忆 / 虚构叙事 / 末日幻影（三深渊）、货币战争 | ⚠️ M7A 有任务，但当前版本跑不通 | 队伍配置界面**识别不到角色**（"Tingyun未找到"，连默认角色都找不到）、末日幻影「普通关点击下一步失败」、货币战争「无法切换到指定游戏界面」→ 像是 M7A v2026.11.7 与当前游戏版本 UI 不匹配。队伍已按账号真实角色配好（`node automation/m7a-teams.mjs`，用 `m7a.exe character_export` 导出的 roster 选人），等小助手更新到 v2026.11.8 再试 |
| **原神** | 每周限定首领 + 深境螺旋 | ⚠️ BetterGI 只支持首领讨伐 | BetterGI 的 8 个一条龙任务里**没有深境螺旋**，只能手动；首领讨伐要 60 原粹树脂，而当天树脂被自动秘境刷光（只剩 11），账号也没有可用的脆弱树脂/魔缘树脂 → 当天做不了。配置在 `User\OneDragon\周本.json`（`AutoBossName=魔偶剑鬼`，已开「用脆弱树脂/魔缘树脂」+「指定讨伐次数」） |

**为什么 M7A 的周本队伍要自己配**：M7A 自带的默认队伍是给毕业账号写的（景元/符玄/佩拉/青雀…），账号里没有的角色会直接让「配置队伍失败 → 挑战失败」。`automation/m7a-teams.mjs` 会读角色导出文件，按「账号拥有 ∩ M7A 认识」重配，幂等。

## 报告与通知
- 计划任务跑完会**直接弹一条 Windows 通知**，不依赖 DSH 开着 ——
  否则「人不在电脑前、DSH 没启动」的那天就完全没人知道结果。
- 通知只会有一条：跑完的报告里带 `notifiedAt`，DSH 侧的 reconcile 见到就不再重复弹，
  也不会重复开汇报会话（每个会话都要烧一次模型）。
- 退出码区分：`0`=成功、`1`=失败、`2`=部分完成、`3`=超时，任务计划器里能一眼分辨。
- 「演练模式」**不会**真的启动游戏或执行一条龙 —— 只做环境自检。

## 数据位置

- 状态与运行产物：`$DSH_HOME/game-daily/`（默认 `%USERPROFILE%\.dsh\game-daily`）
  - `state.json`（原子写）、`daily/<gameId>.json`（每日检查点）、
    `runs/<game>/<runId>/`、
    `automation/{tasks.json,game-daily-register.ps1,register-result.json,headless-overlay.yml,run-headless.log}`、
    `notifications.log`

## 环境变量

| 变量 | 默认 | 用途 |
| --- | --- | --- |
| `DSH_HOME` | `%USERPROFILE%\.dsh` | DSH 主目录 |
| `DSH_PROFILE` | `desktop` | 用来检查 headless / 插件的 profile 名 |
| `DSH_SKILLS_ROOT` | `%USERPROFILE%\.agents\skills` | 技能目录（game-daily 家族） |
| `DSH_GAME_DAILY_DEV` | — | `1` = 开发隔离：状态目录加 `/dev`、任务前缀 `game-daily-dev-` |
| `DSH_GAME_DAILY_STATE_DIR` | `$DSH_HOME/game-daily` | 覆盖状态目录 |
| `DSH_GAME_DAILY_TASK_PREFIX` | `game-daily-` | 覆盖计划任务名前缀 |
| `DSH_GAME_DAILY_BETTERGI_MCP` | 自动解析（见下） | bettergi MCP 服务器脚本的显式路径（优先级最高） |
| `DSH_GAME_DAILY_BETTERGI` | `D:\software\BetterGI\BetterGI.exe` | BetterGI 位置（体检用；也是原神一条龙的执行入口） |
| `DSH_GAME_DAILY_BETTERGI_ONEDRAGON` | `日常` | 原神要跑的一条龙配置名（BetterGI `User\OneDragon\<名>.json`） |
| `DSH_GAME_DAILY_M7A` | 自动解析（见下） | March7th Assistant.exe 的位置（指到 exe 或目录都行），优先级最高 |
| `DSH_GAME_DAILY_M7A_TASK` | `main` | 星铁这一轮跑 M7A 的哪个任务（`main`=完整运行 / `daily`=每日实训 / `power`=清体力 / `routine` …） |
| `DSH_GAME_DAILY_M7A_POWER_PLAN` | `侵蚀隧洞,睿治之径,3` | 体力计划（3 次睿治之径 = 120 开拓力，正好凑满每日实训那条 100 活跃度） |

## 随插件自带的工具（bettergi-mcp / bettergi-control）

为了让「装好插件 = 工具齐全」，两份原神配套工具**直接打进插件包**，安装插件时就已经在：

| 位置 | 内容 |
| --- | --- |
| `tools/bettergi-mcp/bettergi-mcp.mjs` | 原神 `bgi_*` 工具的 MCP 服务器（单文件、零依赖，约 100KB，29 个工具） |
| `tools/bettergi-control/` | bettergi-control 技能（`SKILL.md` + `references/` + 15 个 `bgi-*.ps1`） |

- **bettergi-mcp**：面板体检直接判「已就位（插件自带）」；点「注册 bettergi MCP」只是把一条 `dsh-mcp-client` 配置追加到当前 profile 的 `cordis.patch.yml`（先备份成 `cordis.patch.yml.bak-gd-<时间戳>`，写后回读校验，已存在则不重复写），重启 DSH 生效——**不需要联网**。
- **bettergi-control**：体检发现 `%USERPROFILE%\.agents\skills\bettergi-control\SKILL.md` 缺失（或脚本不足 10 个）时，面板给出「安装 bettergi-control（插件自带）」按钮；点一下就是**纯本地目录拷贝**（旧目录备份成 `bettergi-control.bak-<时间戳>`），**不联网**。技能目录可用 `DSH_SKILLS_ROOT` 覆盖。
- 远程仓库 [`gychen-NJU/bettergi-mcp`](https://github.com/gychen-NJU/bettergi-mcp) 与 [`gychen-NJU/bettergi-control`](https://github.com/gychen-NJU/bettergi-control) 只作为**上游来源/更新通道**：只有当插件内的自带副本缺失（安装不完整）时，插件才会去 GitHub 取单文件（mcp）或 zip（skill）兜底。
- 解析优先级（bettergi-mcp）：`DSH_GAME_DAILY_BETTERGI_MCP` 环境变量 → 状态目录 `vendor/`（手动覆盖/更新）→ **插件自带副本** → 同级 `dsh-betterGI` 工作区（开发机布局）。
- 想自己 clone 更新也可以：`git clone https://github.com/gychen-NJU/bettergi-mcp`，然后 `DSH_GAME_DAILY_BETTERGI_MCP=<clone 目录>\bettergi-mcp.mjs`。

## 绝区零从哪来（一条龙）

绝区零的画面识别与点击交给 [ZenlessZoneZero-OneDragon](https://github.com/OneDragon-Anything/ZenlessZoneZero-OneDragon)（下称「一条龙」）。它在本机跑一个 HTTP 后端（默认 `http://127.0.0.1:23001`），插件自带一个**零依赖 MCP 服务器** `tools/zzz-od-mcp/zzz-od-mcp.mjs`，把这个后端包装成 agent 可调用的工具（`mcp__zzz-od__*`，12 个：health/status/window/applications/operations/enter/run_one_dragon/run_app/wait/stop/close_game/server）。

- **随插件分发**：MCP 服务器、`automation/zzz-server.ps1`（提权启动/停止后端）、技能说明 `skills/zzz-od-control/SKILL.md` 都在插件包里，不需要额外从别的仓库拉取。
- **一条龙本体可一键自动安装**：体检里「绝区零一条龙」缺失时，点「让 DSH 修复」会自动 `git clone`（没有 git 就下 zip）+ `uv sync` + 写基础配置（`config/01/game.yml`、`game_account.yml`）。默认装到 `D:\software\ZenlessZoneZero-OneDragon`，**不会装进系统盘**；可用 `DSH_GAME_DAILY_ZZZ_ROOT` 指定别的位置（同样拒绝 C 盘）。首次安装要下几百 MB、耗时几分钟，按钮会一直显示「处理中…」。装完位置会记录到 `<stateDir>/zzz-root.txt`，后续体检与运行都以它为准。
- **权限**：绝区零以管理员运行，切窗口/发输入需要**提权的一条龙后端**。体检里「一条龙后端」不在跑时给「启动一条龙后端（会弹一次 UAC）」按钮；真实运行前 runner 也会自动尝试启动。
- **流程**：`zzz_health → zzz_window →（窗口无效时 zzz_enter）→ zzz_run_one_dragon → 循环 zzz_wait → zzz_status`；跑完插件自动关游戏、停后端。已知坑：游戏停在标题界面直接跑一条龙，第一个应用（邮件）会报「未能识别当前画面」，所以必须先 `zzz_enter` 进到「大世界-普通」。
- **清体力（电量全刷驱动盘）**：插件在**每次真实运行前**把 `config/<实例>/one_dragon/charge_plan.yml` 的 `plan_list` 改写成「区域巡防」驱动盘计划清单——每个副本类型一条、每个 60 电量，`loop: true` 让它一直刷到电量不够；`restore_charge: 不使用` 保证不碰储蓄电量/以太电池。默认清单按**目标角色的套装需求**排好：

  | 顺序 | 区域巡防副本 | 掉的套装 | 谁要用 |
  |---|---|---|---|
  | 1 | 锐牙与钝斧 | 自由蓝调 / 极地重金属 | 菲欧妮 4 件套、蕾米埃尔 2 件套 |
  | 2 | 迅脊与裂爪 | 谶羽之誓 / 荆棘玫瑰 | 蕾米埃尔 4 件套 |
  | 3 | 游侠与守卫 | 如影相随 / 法厄同之歌 | 菲欧妮 2 件套 |
  | 4 | 猎手与凶兽 | 混沌爵士 / 原始朋克 | 蕾米埃尔 2 件套（备选） |
  | 5 | 疯子与追随者 | 河豚电音 / 炎狱重金属 | 菲欧妮 备选 4 件套 |

  目标角色：**蕾米埃尔**（流明属性·异常，wiki 3.1：4 件套谶羽之誓 + 2 件套自由蓝调/混沌爵士）、**菲欧妮**（火属性·异常，米游社/3DM：4 件套自由蓝调 + 2 件套法厄同之歌）。登记在 `lib/zzz.mjs` 的 `ZZZ_DISC_CHARACTER_TARGETS`。
  - 换清单：`<stateDir>/zzz-fallback.json` 里写 `{"missionTypeNames":["锐牙与钝斧","迅脊与裂爪"]}`，或 `node automation/zzz-fallback.mjs --missions 锐牙与钝斧,迅脊与裂爪`；`--list` 可看 15 个副本、对应套装与目标角色。
  - 只预览不改：`node automation/zzz-fallback.mjs --dry-run`；查看当前配置与文件位置：`--config`。
  - 改写前自动备份成 `charge_plan.yml.bak-gd-disc-<时间戳>`；一条龙每轮开跑前会重读配置，所以改完**下一次运行即生效**，不需要重启后端。

## 星穹铁道：走 March7thAssistant（m7a 引擎）

星铁不再走「截图 → 认屏 → 坐标点击」那一套，而是直接调用本机的 **March7thAssistant（三月七小助手，M7A）**：

```
engine: m7a   →   "March7th Assistant.exe" main
```

- M7A 自带 OCR 与战斗识别，`main`（完整运行）一条就能覆盖「启动游戏 / 每日实训 / 清体力 / 领奖励」，比逐屏手推稳得多，也不需要坐标校准。
- M7A 收尾会「按回车键关闭窗口」：插件给它的 stdin 是 pipe 并定期递回车，否则它会读到 EOF 抛异常、以退出码 1 结束（已修）。
- 插件侧只做调度与记账：spawn M7A → 收它的 stdout → 按日志小节写 `report.json`（`generatedBy: runner-m7a`），面板、通知、历史照旧。
- **权限**：M7A 是 `requireAdministrator`。普通权限下连启动都会被 Windows 拒绝（EACCES），所以要从**计划任务（最高权限）**跑；手动「立即运行一次」需要 DSH 本身以管理员身份运行。这种情况下报告会明确写出「需要管理员权限」。
- 体检里会多一项「March7thAssistant」；找不到程序时可用 `DSH_GAME_DAILY_M7A` 指到 exe 或目录。
- **体力计划会被插件补回去**：M7A 的 `power_plan_keep: false` 表示「跑完删掉已完成条目」，
  于是每天跑完计划，次日就只剩「清体力」（把 300 开拓力全砸进拟造花萼，30 轮 ≈ 40 分钟）。
  插件在每次跑之前把 `power_plan` 写回 `[["侵蚀隧洞","睿治之径",3]]` 并打开 `power_plan_keep`（写前自动备份 `config.yaml.bak-<时间戳>`）。

## 「今天跑过没有」按**业务日**算（凌晨 4 点重置）

米哈游的日常在**凌晨 4 点**重置。插件判断「今天是否已经跑过」时，用的是**业务日**而不是运行日期：

```
10-31 00:28 跑的那一轮  → 业务日 10-30   （游戏还没重置，做的仍是昨天的日常）
10-31 10:30 跑的那一轮  → 业务日 10-31
```

踩过的坑：机器晚上关机，第二天 0:28 开机触发补跑，M7A 发现「活跃度已满」（因为做的还是昨天的内容），
插件却按运行日期记了一笔 success；于是当天 10:30 的排班全被幂等挡掉——**那一天的日常一次都没做**。

现在三条规则一起生效：

1. 幂等只认**同一业务日**里的运行（`lib/dailycycle.mjs`）；
2. 「幂等跳过」生成的假报告**不算数**（它根本没拉起游戏）；
3. 报告里会写明「本轮在凌晨 4 点重置点之前开始，做的是上一日的日常」，避免看报告时误判。
## 三款游戏都是「直连」：没有 agent 参与

插件不再让 headless agent 去转述专业工具的调用。三款游戏各自有专门的自动化程序，
它们自己的识别、寻路、战斗比 LLM 可靠得多；插件退回到只做三件事：**起进程 → 收日志 → 写报告**。

```
原神    engine=bettergi    →  BetterGI.exe startOneDragon <配置>
                              （先确保游戏在跑，再释放单实例，最后跑一条龙；报告解析 BetterGI 日志）
星铁    engine=m7a         →  March7th Assistant.exe power + daily
                              （先刷体力再领奖；报告解析 M7A 日志）
绝区零  engine=zzz-direct  →  一条龙后端 POST /game/run/one-dragon
                              （报告解析后端状态与各应用执行记录）
```

执行脚本各自打印一行 `##REPORT {json}`，runner 直接采用它写 `report.json`——面板、通知、历史与
headless 时代完全一致。崩3 仍走 skill 引擎（headless agent + game-daily 技能），因为没有更合适的现成工具。

**权限**：原神 / 星铁 / 绝区零都是提权进程，所以这三项必须以最高权限运行。计划任务注册时就是
`RunLevel=Highest`，因此**定时执行不会弹 UAC**；手动点「立即运行一次」时，若 DSH 本身不是管理员，
会明确报「需要管理员权限」，改用「触发计划任务」即可。
## 自动更新

设置页顶部有一条版本栏：**打开面板时会自动去 GitHub 读最新的 `package.json`**，和本地版本比对。

- 远端更新时，版本栏变黄并显示「发现新版本 vX.Y.Z」，右侧出现 **立即更新** / 稍后 / 查看更新说明；点「立即更新」直接升级（有 `.git` 的安装走 `git pull --ff-only`，没有 git 则下载 zip 覆盖，只覆盖插件文件，不动 `node_modules` 与用户数据）。
- 已是最新时只显示「版本 vX.Y.Z · 已是最新版本」，右边是「检查更新」（30 分钟缓存，点一下强制刷新）。
- 更新写盘后需要**重启 DSH 桌面端**才会加载新代码（计划任务每轮新起 node 进程，不受影响）。
- 版本比较支持 `x.y.z` 与 `x.y.z-pre`（prerelease 视为更小）；检查失败不弹错，只在版本栏提示「检查更新失败」。

## 依赖与边界

- 原神：BetterGI（默认 `D:\software\BetterGI`，可在面板里改）+ **随插件自带**的 bettergi-control 技能与 bettergi-mcp（见上）；BetterGI 没有 HTTP API，只能命令行/配置组驱动。
- 崩坏3：`game-daily` 家族技能 + 提权助手（坐标点击被拦时按技能说明改用 computer-use）。
- 崩坏：星穹铁道：三月七小助手（March7thAssistant，默认 `%USERPROFILE%\Games\March7thAssistant`，非默认目录时把路径写进 state 目录的 m7a-root.txt，或设 DSH_GAME_DAILY_M7A_ROOT）+ 插件自带的 `tools/m7a-control` 技能与 `tools/m7a-mcp`；M7A 负责全部画面识别与点击，Agent 只值守、异常介入和汇报。体检缺依赖时点「让 DSH 协助安装」由 Agent 下载、配置并引导用户本人确认免责声明；**安装目录一定先问你**，默认不装 C 盘（解压后约 1.5GB）。 体力用途固定为「培养目标」（角色突破/行迹材料、遗器与位面饰品）：`build_target_enable=true`，`instance_type` 与 `activity_gardenofplenty_instance_type` 都是「拟造花萼（赤）」，不打拟造花萼（金）的信用点与角色经验；要改这个口径只能由用户明确要求。
- 绝区零：ZenlessZoneZero-OneDragon（默认 `D:\software\ZenlessZoneZero-OneDragon`，缺失可一键自动安装）+ 提权的一条龙后端；插件自带 MCP 与技能，游戏本体仍需自己安装。
- 没有「后台挂机」：原神必须可见且前台、16:9 ≥1920×1080；锁屏会失败。
- 注册计划任务、跑 BetterGI 需要一次 UAC；面板会在按钮旁说明。
- 账号风险由使用方式决定：官方条款把第三方软件/模拟操作列为封号理由之一，低调使用。

## 发布（npm）

插件可以直接用 GitHub 源码安装；如果想出现在插件市场的下载排行里、并让 `dsh plugin add dsh-game-daily` 走 npm，可以发布到 npm：

- 工作流：`.github/workflows/publish.yml` —— 建 Release（Tag `vX.Y.Z`）自动发布；手动触发默认只做 dry-run。
- 一次性准备：仓库 **Settings → Secrets and variables → Actions** 添加 `NPM_TOKEN` —— 在 npmjs.com 建 **Granular Access Token** 时权限必须选 **Read and write**，**不要**选 `Read and write (stage only)`（stage-only 只能进暂存队列，`npm publish` 会报 `E_STAGE_REQUIRED`）；Packages 选 All packages 并勾 Bypass 2FA。若改用 npm 的 Trusted Publishing（OIDC），可以不加 secret，工作流里的 `id-token: write` 会提供来源证明。
- 已发布：dsh-game-daily@0.3.4（https://www.npmjs.com/package/dsh-game-daily ，带 provenance 证明）。
pm i dsh-game-daily 或 dsh plugin add dsh-game-daily 即可。0.3.2 起值守提示词补上崩三的 **R10 保险操作**（误入子页/弹窗先按「确定→返回→主菜单」归位，再从被打断步骤的第 1 条动作重跑）。
- 发版：`npm version patch`（或 minor / major）→ `git push --follow-tags` → 在 GitHub 用同一个 Tag 建 Release。
- 工作流会先跑 `node test/smoke.mjs` 和 `npm publish --dry-run`，再 `npm publish --provenance`；`prepublishOnly` 也会跑一遍 smoke，坏包不会发出去。
- 想让条目出现在 [插件市场目录](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)，往该仓库提一个 `data/plugins/<owner>__<repo>.yml` 的 PR 即可（本插件已据此提交）。
## 开发

```powershell
node test/smoke.mjs          # 纯 Node 冒烟（不触网、不弹 UAC）
node --check index.js        # 语法自检
```

`lib/` 全部是纯 Node 模块（无第三方依赖）；`client.js` 是 Harness 的 lazy client 工厂（`window.__ModuleLoader__.load`），只注册 `settings.section` 一个 slot。

## 许可

[MIT](LICENSE) © 2026 gychen-NJU

