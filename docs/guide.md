# 使用指南

面向使用者。查参数请去 [reference.md](reference.md)；
改代码前请看 [dev-notes.md](dev-notes.md)。

---

## 1. 环境准备

Python 3.8+。用仓库根目录的 `venv`（`D:\Code\Python\多线程\venv`）即可，
已装好 PySide6 + openpyxl。依赖清单见 `requirements.txt`。

**关于本地配置 `config.ini`**：

`config.ini` **不进版本库**（含 Redis/SSH 明文密码与各人的绝对路径），
所以仓库里没有它。**首次使用不需要手动创建**，两种方式任选：

* **用 GUI（推荐）**：右栏「连接设置」填好地址/密码 → 退出时自动写入 `config.ini`
* **用命令行**：每次带 `--host` / `--db` / `--pwd` 即可，不建文件也能跑

> 代码有内置默认值，命令行参数优先级最高，所以 `config.ini` 缺失不影响使用。
> 想手动建就照 `config.py` 的 `DEFAULTS` 写（段落：`[redis]` `[strategy]`
> `[test]` `[gui]`）。

下文命令都假设已经 `cd strategy_test`；不想 `cd` 就把
`..\venv\Scripts\python.exe` 换成绝对路径
`D:\Code\Python\多线程\venv\Scripts\python.exe`。

---

## 2. 图形界面（推荐）

```powershell
cd strategy_test
..\venv\Scripts\python.exe gui_test.py
```

**首次跑起来的三步**：

1. **右栏 → 服务管理 → 「启动 Mock 策略平台」**
   （默认「自应答编号」勾着，它会自己占编号 1，即下发流 = `ST-1`）
2. **左栏 → 1. 测试数据**：勾 `create`
   （这里**不会**读 Excel，勾选是瞬时的；条数在点发送时才统计）
3. **左栏 → 2. 发送参数 → 发送范围**：用例类型选 `normal`
4. **左栏 → 2. 发送参数 → 规模与速率**：并发 8、总条数 2000
5. **底部 → 「开始发送」**

### 界面布局

* **左栏**管「发什么」，从上到下一条主流程：
  * **1. 测试数据** —— 管**磁盘上的数据**：勾接口（读哪个 `data/*.xlsx`）、
    批量账号数、Ref 回填、**行情代码**、生成压测数据。只写文件，不发送。
  * **2. 发送参数** —— 管**这一批怎么发**，内含四个分区：
    发送范围（`--type` / `--cases`）→ 规模与速率 → 回复处理 → 稳定性测试。
* **右栏**管「连哪儿、以谁身份、结果存哪」＋服务管理
* **下栏**是运行日志 / 统计汇总

> 「用例类型」「指定用例」是**发送时的筛选器**（`send_test.py` 的
> `--type` / `--cases`），不改任何数据，所以归在「2. 发送参数 → 发送范围」，
> 与 `datahub_test` 的摆法一致。而「接口勾选」虽然也是 `--interface`，
> 但它决定**读哪张表**，所以留在「1. 测试数据」。

实时日志在「运行日志」页，跑完自动切到「统计汇总」，可一键导出 Excel。
界面参数会记忆到 `config.ini`。

### 日志页工具条

| 控件 | 作用 |
|---|---|
| **清空日志** | 只清窗口显示，**不动** `out/logs/` 下的文件；任务运行中会先确认 |
| **每次发送前自动清空** | 勾上后每次发送/预览先清空，只看本次输出 |

> 日志缓冲区有上限，超了丢最旧的；完整日志始终在 `out/logs/{label}.log`。

### 底部按钮

| 按钮 | 作用 |
|---|---|
| 预览报文（不发） | 只打印将要 XADD 的内容，不写 Redis |
| 运行稳定性测试 | 对勾选的接口依次跑 `soak_test.py`，见 §7 |
| 开始发送 | 按「用例类型」下拉框 + 当前筛选发送（normal / error / destroy / all） |
| 停止 | 中止正在跑的发送任务 |

「统计汇总」页上方还有「刷新统计汇总」（扫 `out/performance/*_stats.json`
汇总成表）和「导出汇总 Excel」。

---

## 3. 命令行

开**两个**终端，都先 `cd strategy_test`：

```powershell
# 终端 1：模拟策略平台（占编号 1，即下发流 = ST-1）
..\venv\Scripts\python.exe mock_strategy.py --host 192.168.1.137 --db 0 --assign-id 1

# 终端 2：手动 XADD 发报文（8 线程发 2000 条正常单，并测真实 RTT）
..\venv\Scripts\python.exe send_test.py --host 192.168.1.137 --db 0 --assign-id 1 `
    --interface create --type normal --workers 8 --max 2000 --wait 8 --sync-probe 20
```

跑完终端 2 打印统计表，并在 `out/` 下留三份产物：

```
out/logs/quickstart.log                      # 完整日志
out/performance/quickstart_stats.json        # 汇总指标
out/performance/quickstart.xlsx              # 汇总 + 按秒 + 错误（3 个 sheet）
```

### 常用变体

```powershell
# 破坏测试（畸形报文）：类型选 destroy
... send_test.py --assign-id 1 --type destroy --workers 8 --max 1000 --wait 8

# 只发不收回包（纯压发送端）
... send_test.py --assign-id 1 --no-reply --workers 8 --seconds 10

# 按时间跑 10 秒（填了它「总条数」被忽略，GUI 里会自动置灰）
... send_test.py --assign-id 1 --seconds 10 --workers 8

# 限速 100 条/秒
... send_test.py --assign-id 1 --rate 100 --max 1000

# 只发指定的破坏用例（写 --cases 自动把 --type 放宽为 all）
... send_test.py --assign-id 1 --cases C201,C202,M201

# 列出所有用例
... send_test.py --list-cases --type all
```

> 目标 Redis 默认 `192.168.1.137 db0`。要改就编辑 `config.ini`，或每次都带
> `--host/--db`。**不要往 136 的 Redis 写**（同事在那边测别的）。
> GUI 里 host 不是 137 会弹窗二次确认。

### 3.1 看发出去的报文

| 方式 | 怎么做 | 特点 |
|---|---|---|
| **① GUI 预览**（最方便） | 勾好接口/类型 → 点 **「预览报文（不发）」** | 打印 `XADD ... task {...}`，**不发数据**。⚠ 每条只打印前 **1500** 字符 |
| **② 看流里真实的**（最接近真相） | `python tests/_show_stream.py --stream ST-50 -n 5` | 直接从 Redis 读回**真正写进去的**内容，含 `request_id`，不截断 |
| **③ 落盘成文件** | `--no-send --dump out/payload.jsonl` | 完整 JSON 逐行写入，适合存档/对比 |
| **④ 看历史** | `out/logs/{label}.log` | 只记条数/统计，**不含报文内容** |

```bash
# ② 看实际发出去的（推荐排查用）
python tests/_show_stream.py --stream ST-50 -n 5          # 最近 5 条
python tests/_show_stream.py --stream ST-50 -n 1 --json   # 格式化缩进
python tests/_show_stream.py --stream ST-50 --full        # 不截断
python tests/_show_stream.py --stream ST-50 --out d.jsonl # 导出

# ③ 发送前预览并落盘（不写 Redis）
python send_test.py --interface create --cases C001 --no-send --dump out/payload.jsonl
```

---

## 4. 打真平台

真平台和 mock 走**同一套协议**，所以基本不用改代码，只要做对两件事：
**目标指向真平台那条流**、**别把 mock 一起起**。

### 第 0 步：只读体检

```bash
python check_env.py                       # 只读，扫 136 与 137 的 db0/db1
python check_env.py --host 192.168.1.136 --db 0
```

它会告诉你：真平台在哪、编号几（看有没有 `strategysrv-<id>` 键，
有则 `下发流 = ST-<id>`）；环境活不活；有没有人在订阅频道。

> 该脚本**只读**（PING/KEYS/TYPE/XLEN/XINFO/NUMSUB/CLIENT LIST/GET），
> 可在生产环境安全运行。

### 第 1 步：三条铁律

| # | 铁律 | 为什么 |
|---|---|---|
| 1 | **不要再起 `mock_strategy.py`** | 它会用 `ST-<id>-w0` 加入 `user_group`。Streams 同组是**负载均衡不是广播**，它会**抢走真平台一半的消息** |
| 2 | **不要再起 `mock_datahub.py`** | 真中台自己会分配编号，你再起一个会跟它抢应答 |
| 3 | **只跑 `send_test.py`** | 它就是"数据中台发报文"的角色 |

### 第 2 步：发送

```bash
# --assign-id 填 check_env.py 查到的真实编号（例如 0）
python send_test.py --host 192.168.1.136 --db 0 --assign-id 0 \
    --interface create --type normal --workers 1 --max 1 --wait 10
```

**建议先只发 1 条、并发 1**，确认能正常收到回包，再逐步放量。

### 第 3 步：安全闸

从 v2 起 `send_test.py` 带**自动安全闸**：发送前检查目标流的 `user_group`
里有没有「不是本工具创建的消费者」。发现外来消费者就**拒绝发送**并提示，
确认无害后加 `--force-live` 放行。`mock_strategy.py` 有同样的闸（措辞不同）。

`safety.py` 是两者共用的判据；区分方法与实现细节见
[dev-notes.md](dev-notes.md) 第 4 节。

### ⚠️ 风险会随 Redis 切换而反转

真实策略平台**当前**连 `192.168.1.136`，之后会**切到 192.168.1.137**，
而本工具**默认目标恰好是 137**：

```
今天：  默认 137 = 干净环境  → 跑默认命令是安全的
切换后：默认 137 = 真实环境  → 跑默认命令会打到真平台！
```

切换后务必：① 先跑 `check_env.py` 确认 137 有没有真平台；
② 别在真平台占用的编号上起 `mock_strategy.py`；
③ 要测就挑没人用的编号（如 `--assign-id 50`）。

**已知的真实环境**（详见 [dev-notes.md](dev-notes.md) 第 5.4 节）：

| 机器 | 下发流 | 消费者 | 备注 |
|---|---|---|---|
| 192.168.1.136 db0 | `ST-0` | `ST-0` | 真数据中台也在这台，回包带真实订单号 |
| 192.168.1.137 db0 | `ST-50` | `ST-50` | 现场真平台连的是**这台** |

⇒ 两台风险都高。只想验证联调就**另开一个高位编号的干净流**（如 `--assign-id 94`）。

---

## 5. Pwd 字段加密（`account` / `pwdUpdate` 必读）

`account`（MsgType=18）和 `pwdUpdate`（MsgType=17）里的 `Pwd` **不是明文密码**，
而是**两层 AES-256-CBC + Base64** 密文。策略平台要拿它去柜台登录/改密，
不按规则加密就登录不上。

```
内层 = encrypt_string(明文密码, 账号)          # 账号不带 _7_6 后缀！
外层 = encrypt_string(内层结果, 当前日期字符串)  # 形如 "20260901"
Pwd  = 外层
```

算法细节（逐行对齐 `pwdEncode.cpp`）：`base64( IV(16字节随机) || AES-256-CBC(pkcs7(data)) )`；
key 拷进 32 字节、不足补 `0x00`；**IV 随机前置**在密文最前。
⚠️ 随机 IV ⇒ 同一密码每次加密结果都不同，**这是正常的**。

**不用手动算** —— Excel 的 `Pwd` 列填**明文**，发送时自动按本行账号加密：

```
data/account.xlsx 里 A001 行： Pwd 列 = 123123
               ↓ build_payload 时
报文里： "Pwd": "skD3CmdjhSoX9PaaB69RTnqcrEOHA25m4/uMRCN+iuR3Ha...=="
```

手工算/反解（排查用）：

```bash
python pwd_encode.py                          # 自测（含真实样本验证）
python -c "import pwd_encode as p; print(p.encode_pwd('123123','010100011300'))"
python -c "import pwd_encode as p; print(p.decode_pwd('<密文>','010100011300'))"
```

要发**畸形密文**（测解密容错）用 `Pwd_raw` 列，填什么就发什么、不再加密。

> ⚠️ **传明文会被静默吞掉**：真平台不报错、也不回包，消息被正常消费
> （`lag=0`、`pending=0`），但回包流上永远等不到 —— 容易误判成"平台挂了"。
> `pwdUpdate` 的 `P105` 用例把"传明文"当负例保留（期望：不回包）。

---

## 6. 用例

### 行情代码（每天都在换，别改源码）

`create` / `modify` 报文里的**期权合约代码**（`9000xxxx`）每天换一次。
写死在 `interfaces/_common.py` 里就要天天改代码，所以做成了可配：

| 入口 | 怎么设 |
|---|---|
| **GUI** | 左栏「1. 测试数据 → 合约代码 / 止盈止损标的」两个输入框（会记住） |
| 命令行 | `make_excel.py --interface modify --contract-code 90008169` |
| 环境变量 | `set ST_CONTRACT_CODE=90008169`（Windows）/ `export ...`（Linux） |

优先级：**命令行 > 环境变量 > `interfaces/_common.py` 的默认值**。

写入哪些字段：

| 代码 | 写入字段 | create | modify |
|---|---|---|---|
| 合约代码 | `Entrust.ContractCode`、`CfgExceedPrice.StockCode`、`CondPrice`/`CondPercent`/`CondTime` 的 `ContractCode` | ✅ | ✅ |
| 合约代码 | `CondLoss`/`CondProfit.ContractCode` | ❌（固定 `10011743`） | ✅ |
| 止盈止损标的 | `CondTargetLoss`/`CondTargetProfit.StockCode` | ❌（固定 `510050`） | ✅ |

> ⚠ **表里存的是字面量，不是运行时 token** —— 改完必须点
> 「生成压测数据」（或跑一次 `make_excel.py`）**重新生成表**才生效。
> 生成时会打印一行 `[OK] 行情代码：合约=... 止盈止损标的=...`，可用来核对。
>
> 业务流模式每轮都会重生成 `modify`/`remove` 表，soak 会把这两个代码
> **一起传下去**，所以不会把表悄悄换回默认合约。
>
> **表里每行合约不同（多合约）也支持**：soak 会给 modify 表加
> `--codes-from data/create.xlsx`，按账号把 create 那张单的整行
> `*ContractCode` / `*StockCode` / `*ExchangeNum` 逐行抄过去
> （不再压成第一行那个值）；`remove` 报文不带合约，无需处理。

### 类型

| 类型 | 含义 |
|---|---|
| `normal` | 合法报文（照抄真实流量的字段结构），用于性能/联通性基线 |
| `error` | 业务层非法但结构合法（空字段、账号不匹配、Ref 不存在…），期望平台明确拒 |
| `destroy` | 畸形/极端报文，测策略平台健壮性（不崩、不泄漏、不误处理） |

### 数量

`make_excel.py --interface all --list` 可随时打印：

```
接口        normal    error  destroy
account          5        7       96
create           5        9      287
modify           2        5       82
pwdUpdate        2        5       41
remove           2        5       34
------------------------------------
合计                                587
```

### `destroy` 覆盖什么

* **结构级**（x201~x2xx）：非法 JSON、非对象、空对象、MsgType 缺失/未知/负数/
  字符串/null、子对象类型错、多子对象并存、MsgType 与子对象不匹配、500 个垃圾字段、
  200 层嵌套、重复键注入、1MB 大 JSON、Shareholders 异常、账号字段互相矛盾等
* **字段级 fuzz**（D200+）：对关键路径逐个灌 25 种畸形值 —— 空串、全空格、
  JSON null、超长 1000/10000、控制字符、NUL 字节、SQL 注入、XSS、格式化串、
  emoji 长串、超大/极小整数、科学计数、NaN/inf、十六进制、非法布尔等

token 机制与 `datahub_test/interfaces/_common.py` 一致：配置里存占位符，发送时才展开。
动态日期有两种格式，**别混用**：

| token | 展开 |
|---|---|
| `__TODAY__` / `__TODAY_D30__` / `__TODAY_D_1__` | `YYYY-MM-DD`（`ValidDate` 用） |
| `__TODAY8__` / `__TODAY_PLUS7__` | `YYYYMMDD`（`CondTime.TriggerDate` 用） |
| `__NOW8__` | 当天 `YYYYMMDD` |
| `__NOW_HHMMSS__` | 当前时刻（如 `093240`） |
| `__NOW_M10__` / `__NOW_H2__` / `__NOW_S30__` | 10 分钟后 / 2 小时后 / 30 秒后 |
| `__NOW_M-5__` | 5 分钟**前**（负号紧贴数字，别写成 `__NOW_M_5__`） |

`__NOW_*` 是给 `CondType=2`（时间条件）用的：表在白天生成、单子可能晚上才发，
所以「触发时刻」必须在**发送时**才求值，不能生成时写死。

### 按行情 CODE 列表生成条件单（`--codes-file`）

**场景**：策略服务器性能测试，要求「当日活跃的每个 CODE 都注册一张条件单」，
且 `CondType` 按指定配比铺开（如 2000 条里 1 类 200 条、2 类 600 条、其余各 400 条）。

**与 `--bulk-normal` 的区别**：

| | 一行是什么 | CODE | 用途 |
|---|---|---|---|
| `--bulk-normal N` | 一个**账号**一行 | 全表固定 | 压吞吐（1 万个不同账号下单） |
| `--codes-file` | 一个**CODE**一行 | 每行不同 | 验触发链路（每个合约都挂上单） |

#### 6.1 先把同事的日志转成 csv

同事给的是策略服务器自己打的行情推送日志（`latestprice_SH.txt`）：

```
CHQSHOpt::OnPushData code=10012532 latest price=873 DateTimeStamp=111031410
```

```bash
python code_list.py --txt latestprice_SH.txt          # 产出 data/codes_latestprice_SH.csv
python code_list.py --txt latestprice_SH.txt --list   # 只看统计，不写文件
```

**两个必须知道的坑（都已在代码里处理，但看日志时要认得）**：

1. **同一个 code 会出现很多次**。实测 1057 行只有 **466 个不同 code** ——
   那是 4 个时点的增量快照（每来一笔行情打一行），交集为 0。
   ⇒ 按 code 去重，取 `DateTimeStamp` 最大的那条（= 最新价）。
2. **中间夹着乱码分隔行**：`µ±ǰѐʱ¼⸠11:03:50`。
   那是对方工具用 GBK 打的"当前保存时间"被 UTF-8 二次编码的产物，
   与任务无关 ⇒ 跳过，但脚本会把**跳过的行数**打出来（实测 3 行），免得以为解析漏了。

产物 `data/codes_latestprice_SH.csv`：

```
code,price_raw,price_yuan,exchange,timestamp
10011425,1308,0.1308,1,110847600
```

> 日志里的 `latest price` 是**整数、单位 0.0001 元**（873 → 0.0873 元）。
> csv 里同时保留 `price_raw`（原值，便于对账）和 `price_yuan`（换算值，生成报文用）。

#### 6.2 生成条件单表

```bash
python make_excel.py --interface create \
    --codes-file data/codes_latestprice_SH.csv \
    --cond-mix 1:200,2:600,3:400,4:400,5:400 \
    --accounts 100 --exchange 1 --trigger broken \
    --plan-out out/plan.csv
```

**GUI 里怎么操作（两种生成方式互斥，选一个另一组会自动置灰）**：

「1. 测试数据」面板顶部有「**生成方式**」下拉框：

| 生成方式 | 填什么 | 生成结果 |
|---|---|---|
| 按账号批量 | 批量账号数、账号起始、Ref回填、合约代码 | N 行不同账号，代码全表固定 |
| **按CODE列表** | **CODE列表、CondType配比、账号数、触发方向** | 一个 code 一条，CondType 按配比 |

选「按CODE列表」后：

* ✅ **要填**：`CODE列表`（点浏览选 `data/codes_*.csv`）、`CondType配比`、`账号数`、`触发方向`
* ⬜ **自动置灰、不用填**：批量账号数、账号起始、Ref回填、合约代码、止盈止损标的
  —— 这些参数在 CODE 模式下**不参与**（每行的代码来自 csv，不是那个输入框）
* ⚠ 接口**只勾 create**（其它接口没有「一个 code 一条单」的概念）
* 点「生成压测数据」后会先弹确认框，把配比合计/账号数/触发方向列出来核对

| 参数 | 作用 |
|---|---|
| `--cond-mix` | CondType 配比，合计 = 总条数 |
| `--accounts` | 参与**轮换**的账号个数（第 i 条用第 i % N 个账号） |
| `--exchange` | 交易所 1=沪 2=深（现场 SH 列表一律填 1） |
| `--trigger` | `broken`=触发价设成必触发；`safe`=碰不到 |
| `--plan-out` | 输出每条单的 code/CondType/账号/触发值，**发之前人工过目** |

**覆盖策略**：把各 CondType 的条数连起来，用**全局取模**轮流贴到 code 上
（不是每个类型都从头开始贴 —— 那样前几类会重复压在同一批 code 上，尾部 code 轮不到）。
实测 2000 条 / 466 code：并集 **466/466 全覆盖**，每个 code 出现 4~5 次。

> ⚠ **条数总和 >= CODE 个数**，否则一定有 code 覆盖不到。

**各 CondType 用哪个条件块**（决定「行情来了会不会触发」）：

| CondType | 条件块 | 触发值怎么来 |
|---|---|---|
| 1 价格 | `CondPrice`（`Op` + `TriggerPrice`） | 按**该 code 现价** × 系数 |
| 2 时间 | `CondTime`（`TriggerDate` + `TriggerTime`） | 发送时刻 +10 分钟 |
| 3 百分比 | `CondPercent`（`Op` + `TriggerPercent`） | broken 用 `50`（涨 50% 触发） |
| 4 合约止盈止损 | `CondLoss` / `CondProfit` | 固定阈值 `0.05`（不吃行情价） |
| 5 标的止盈止损 | `CondTargetLoss` / `CondTargetProfit` | 固定阈值 `3.0` |

`--trigger broken` 时 1 类的触发价 = 现价 × 0.5（**必然触发**，用来量"行情→触发"的延迟）；
`safe` 时 = 现价 × 3.0（正常波动碰不到，只验证注册成功）。
零价 code（当日无成交）用兜底价 `0.1` 元，否则 `0 × 任何系数` 还是 0，会被平台拒。

> **所有阈值一律用正数**（2026-10-20 要求）。注意 `CondType=3` 的 `Op` 是 `">"`，
> 所以 `50` 的含义是「**涨** 50% 触发」，不是"跌 50%"。
> `CfgExceedPrice.PriceStepBuy` 也从 `-1` 改成了 `1`（原值 `-1` 在真实流量里
> 是"买入不限价"的开关，不是负价格）—— 真平台 pilot 时留意下单价。

**报文里哪些字段跟着本行的 code 走**（这是本模式的核心）：

| 字段 | 是否用列表 code |
|---|---|
| `Entrust.ContractCode` | ✅ |
| `CfgExceedPrice.StockCode` | ✅ |
| `CondPrice` / `CondPercent` / `CondTime` 的 `ContractCode` | ✅ |
| **`CondLoss` / `CondProfit` 的 `ContractCode`** | ✅（2026-10-20 明确要求同步） |
| `CondTargetLoss` / `CondTargetProfit` 的 `StockCode` | ❌ 保持 `510050` |
| 所有块的 `ExchangeNum` | 统一 `--exchange`（SH=1） |

> `CondTarget*` 要的是**标的股票代码**（50ETF 期权 → `510050`），
> 不是期权合约代码。塞期权 code 进去平台会判"标的代码非法"，所以不覆盖。

#### 6.3 发之前先校验

```bash
python tests/_verify_codes.py --excel data/create.xlsx \
    --codes data/codes_latestprice_SH.csv \
    --expect 1:200,2:600,3:400,4:400,5:400 --accounts 100 --exchange 1
```

24 项检查，覆盖：条数/配比、code 全覆盖、账号轮换数、`UniqueAccount` 跟随、
所有块 `ExchangeNum`、**七处 code 是否都等于本行 code**、`CondTarget*` 没被期权 code 覆盖、
Ref 唯一、broken 模式下触发价确实低于现价、报文结构完整。

#### 6.4 发送

```bash
python send_test.py --interface create --type normal --max 0 --workers 4 --wait 30
```

> ⚠ **必须 `--max 0`**（= 每行各发一次）。`config.ini` 里默认 `max=100`，
> 不改会只发前 100 条；写成 `--max 3000` 则会循环复用凑数 → Ref 重复 →
> `ref already inserted`，2000 条里只有 2000 个不同的 Ref 才可能成功。

### 压测数据扩充（`--bulk-normal`）

默认每个接口 normal 只有 2~5 条，压测时 `--max` 会**循环复用**同一批报文 ——
create 用重复 `Ref` 会得到 `ref already inserted`，测出来的是"业务失败路径"。
所以提供批量扩充（**五个接口都支持**）：

```bash
python make_excel.py --interface account   --bulk-normal 10000
python make_excel.py --interface create    --bulk-normal 10000
python make_excel.py --interface modify    --bulk-normal 10000
python make_excel.py --interface remove    --bulk-normal 10000
python make_excel.py --interface pwdUpdate --bulk-normal 10000
```

| 接口 | 结果 | 引用单号？ |
|---|---|---|
| `account` | 10103 条（normal 10000） | 否 |
| `create` | 10296 条（normal 10000） | 自己**产生**单号 |
| `modify` | 10087 条（normal 10000） | ✅ 引用 `__REF{i}__` |
| `remove` | 10039 条（normal 10000） | ✅ 引用 `__REF{i}__` |
| `pwdUpdate` | 10046 条（normal 10000） | 否（按账号操作） |

**五个接口共用同一账号号段**（`010100011301`~`010100021300`）—— 同一个账号
既要能登录、又要能下单/改单/删单，必须对齐。生成规则要点：

* `UniqueAccount` = `<FAccount>_<AccountType>_<AccAtt>`，**必须跟着 FAccount 变**
  （照抄模板会被判"账号与唯一账号不一致"）
* `create.Ref` 用 `__REF1__`~`__REF10000__`（逐行不同），发送当天展开成
  `YYYYMMDD+6位序号`，天然唯一
* `account.Pwd` 存**明文**，发送时按**本行账号**加密（账号不同密文就不同，这是对的）
* 股东号：沪 `A`+9 位、深 10 位数字（实测样本 `A442523077` / `0199908393`）
* 字段名用实测的大写形式（`CondPrice`/`Op`/`TriggerPercent`…）；
  同事样本里的小写形式（`cond_price`/`op`…）实测 **0 次**出现，不能用

> ⚠️ **modify / remove 在真实流量里一条都没有**（136 ST-0 只有 create=4 和 account=18）。
> 它们的结构依据是协议文档 + 我们实测发过去拿到 `update success`/`remove success`
> 的那几条，**证据强度弱于 create/account**，现场被拒要优先怀疑字段名/结构。

> ⚠️ **账号只是"格式合法"，不代表柜台上真的存在。** 要真能登录/下单成功，
> 账号必须先在柜台批量开立。否则这一万条大概率是"查不到账号"的业务失败。

> ⚠️ 批量行会**替换**掉原来手写的 normal（error/destroy 全部保留）。
> 恢复小表：`python make_excel.py --interface all`。
> `--bulk-normal` 与 `--ref-spec` **互斥**。

### 发送顺序是硬约束

`modify`/`remove` 的 `Ref` 必须是平台上**真实存在的单号**，否则得到 `ref not exist`。

```
1. account    账号先能"登录"
2. create     产生 1..N 号单（同时落盘 refs.json）
3. modify     改第 1..N 号（可选）
4. remove     删第 1..N 号
```

> **删除不可逆**。同时测 modify 和 remove 就按上面顺序；只想测 remove 就 `create → remove`。

**做法 A（推荐）：用 create 实跑落盘的 `refs.json`**

`send_test.py` 发 `create` 时会自动从回包抓真实单号并落盘：

```
★ 抓到 10000 个条件单号，已写入: out/performance/create_xxx_refs.json
  下一步可用它生成 modify/remove 用例：
    python make_excel.py --interface remove --bulk-normal 10000 --ref-map <该文件>
```

```bash
python make_excel.py --interface remove --bulk-normal 10000 \
    --ref-map out/performance/create_xxx_refs.json
```

单号是**平台回包给的真值**，不依赖"create 一定按行序成功"，跳过失败单也不会错位。

**做法 B（备选）：靠行序对齐 `__REF{i}__`**

五张表批量行行序一一对应 —— create 第 i 行建出当天第 i 号单，
modify/remove 第 i 行引用它。若当天**已经发过** N 张单，序号要接着排：

```bash
python make_excel.py --interface remove --bulk-normal 10000 --ref-seq 501
```

不填就是 `1`。**做法 B 的数据不能跨天用**（表里存的是占位符，单号发送时才按当天日期展开）；
**做法 A 写的是静态单号，不受日期影响**。

---

## 7. 稳定性测试

不做一次性压测，而是**连续跑几小时**，看指标是否随时间劣化。
做法：不改发送逻辑，靠"反复调用 `send_test.py` + 汇总"实现。

**有两种模式，按需要选**：

| 模式 | 一轮是什么 | 适用 |
|---|---|---|
| **单接口**（默认） | 重复发同一个接口 | 纯压某个接口 / 发 destroy 测健壮性 |
| **业务流**（`--flow` / GUI 勾选） | `create → modify → remove` 各 batch 条 | **模拟真实业务循环**（推荐做长稳） |

> `datahub_test` 那边只跑 query 查询接口，所以是"单接口循环"；
> 策略方向这条链路是 **增加/修改/删除**，所以要按业务顺序成组跑。

> 📖 **业务流 + 跑 Linux 的逐步教程见
> [flow-soak-tutorial.md](flow-soak-tutorial.md)**（含 GUI 截图级步骤、nohup 长稳、
> 排查表、收尾清理）。下面这节是速查。

### 7.1 业务流模式（`--flow`）——推荐

一组 = **1w 个 create → 1w 个 modify → 1w 个 remove**（数量由 `--batch` 定），
一组跑完接着下一组，如此循环。

```bash
# 一组 1w 条：create 1w -> modify 1w -> remove 1w，跑 5 组
python soak_test.py --assign-id 94 --flow --batch 10000 --rounds 5 \
    --workers 8 --wait 30 --clean monitor

# 长稳 8 小时
python soak_test.py --assign-id 94 --flow --batch 10000 --hours 8 \
    --workers 8 --wait 30
```

**Ref 是动态的，所以 modify/remove 表每轮都要重生成** —— 这正是流程的核心：

```
① create  发 batch 条  ── 从回包抓真实单号 -> out/soak/<组>/refs.json
② 生成 modify 表          make_excel --interface modify --bulk-normal N \
                            --ref-map <refs.json> --codes-from data/create.xlsx
③ modify  发 batch 条     引用第 ① 步真实存在的单号
④ 生成 remove 表          同样用 refs.json（remove 不带合约，无需 --codes-from）
⑤ remove  发 batch 条     把第 ① 步造的单删掉
   └─ 删干净了，下一组 create 才能重新造出同样的号（否则 ref already inserted）
```

> `--codes-from` 让 modify 的合约/交易所**按账号逐行**跟 create 那张单一致。
> 如果 create.xlsx 是单一合约，它等价于原来的 `--contract-code`；
> 多合约表则必须靠它，否则 modify 会把整批单改到第一行那个合约上。

所以：**必须按 create→modify→remove 的顺序**，不能跳步。任一步失败就中止本组、
直接进下一组（组与组独立），并在日志里说明原因。

#### 中场停顿：`create → modify → 停 10 秒 → remove`

加 `--mid-gap SEC`（GUI 是「业务流中场停顿」勾选框 + 秒数）可以在 modify 发完
之后、remove 发之前插一段静默等待：

```bash
# 一组 = create → modify → 停 10s → remove
python soak_test.py --assign-id 94 --flow --batch 100 --rounds 5 --mid-gap 10
```

用途是观察**改单后停留一段时间再删单**的时序场景 —— 比如平台在 modify 之后
需要一段时间才把改动落库，立刻 remove 和等一会儿 remove 的行为可能不同。

* 停顿落在 modify 收工之后**紧邻**处，期间**完全不碰 Redis**，是一段干净的静默窗口
* 停顿**计入本组耗时**，所以 `trend.csv` 的耗时/速率会相应变慢（别当成平台卡了）
* 日志/`summary.json` 会写明流程（`flow_desc`），一眼能看出这轮带不带停顿
* ⚠ **只在 `--flow` 下有效**：单接口模式没有 modify→remove 这个中途位置，
  传了会直接 `[FAIL]` 退出。GUI 里单接口模式会自动置灰这个控件

> **前置条件**：平台回包**必须带 `Ref`**（真实平台是带的）。
> 用自带 mock 验证时记得加 `--ref-echo`，否则 mock 回固定的 `{"status":"OK"}`，
> 抓不到单号、第 ② 步会直接失败：
> ```bash
> python mock_strategy.py --host 192.168.1.137 --db 0 --assign-id 94 --ref-echo
> ```

> **`--flow` 的约束**：只能配 `--type normal`；不能与 `--rotate` 同用
> （每轮都要重生成表，行号轮换没意义）；只能 `--clean monitor`
> （清理回包流会干扰 refs 抓取）。

> **表从哪来**：`create.xlsx` 只需有足够行数（`--batch` 行 normal），
> 没有会自动 `--bulk-normal` 生成一次；`modify`/`remove` 每轮现生成。
> ⚠ 生成前**别用 Excel/WPS 打开这些表** —— 被占用时 `make_excel` 会另存成
> `_v2.xlsx` 而**原表不更新**，soak 会检测到并报错中止（不会静默发旧表）。

### 7.2 单接口模式（默认，与以前一致）

**两种入口，等价**：

1. **GUI**：左栏「2. 发送参数 → 稳定性测试」→ 勾选「启用稳定性测试」
   → 设好结束条件/每轮条数 → 点底部「运行稳定性测试」。
   接口沿用「1. 测试数据」的勾选，类型沿用同面板「发送范围」的选择，
   目标流沿用右栏「策略平台身份」；勾选的多个接口会依次各跑一场。
2. **命令行**：

```bash
# 8 小时，每轮 500 条 normal，只监控不清理（最安全）
python soak_test.py --assign-id 50 --interface account --type normal \
    --hours 8 --batch 500 --clean monitor

# 短测：跑 5 轮就正常收尾（--rounds 优先于 --hours）
python soak_test.py --assign-id 50 --interface account --type normal \
    --rounds 5 --batch 200 --workers 4

# 轮换用例（避免反复发同一批）
python soak_test.py --assign-id 50 --interface account --type normal \
    --hours 8 --batch 1000 --rotate

# 打真平台要显式加 --force-live（透传给 send_test.py）
python soak_test.py --assign-id 50 --interface account --type normal \
    --rounds 3 --batch 100 --force-live

# 长稳建议把四个阈值都设上（不设=不判，只记进 trend.csv）
python soak_test.py --assign-id 50 --interface account --type normal \
    --hours 8 --batch 500 --max-lag 1000 --max-pending 1000 \
    --max-outstanding 100 --max-timeout-reply 100
```

### 7.3 跑在 Linux 上（推荐做长稳）

稳定性测试**建议跑在 Linux 上**（长稳不受 Windows 休眠/断网影响，也与现场一致）。

**GUI**：右栏「**远程 Linux**」面板 →

1. 勾「启用远程执行」
2. 填 主机 / 端口 / 用户 / 密码 / 远端目录
3. 点「**测试连接**」确认环境可用（会打印远端 python3、openpyxl 版本）
4. 回到「运行稳定性测试」

勾上后 GUI 会自动：**上传脚本与数据表**（只传比远端新的）→ **远端执行** →
**实时回传输出** → 跑完**自动下载** `trend.csv` / `summary.json` / `soak.log` 到本地 `out/soak/`。

> **远端目录用独立的**（默认 `/home/yangsh/so_test/strategy_soak`）。
> 别直接写现场在用的目录 —— 上传会覆盖同名文件（`send_test.py` 等）。
> 第一次运行会自动创建。

**后台模式（长稳强烈推荐）**：勾「后台运行(nohup)」

* 命令以 `setsid + nohup` 提交后**立即返回**（实测 0.7 秒），不占住 SSH
* **关掉 GUI / 断开网络，远端照样继续跑**
* 远端日志：`<远端目录>/out/soak/soak_<名>_<时间>_nohup.log`
* ⚠ 后台模式**不会自动下载结果**（启动瞬间还没有结果）——
  跑完后再点「**下载远端结果**」取回
* 要提前停：点「**停止远端**」（远端执行 `pkill -INT -f soak_test.py`，
  优雅停止并保留 `summary.json`；**别用 `-9`**，会丢汇总）

**命令行等价写法**：直接把同样的命令 `scp` 上去跑即可，例如

```bash
scp -r strategy_test user@192.168.1.136:/home/user/strategy_soak
ssh user@192.168.1.136
cd /home/user/strategy_soak
setsid nohup python3 soak_test.py --assign-id 94 --flow --batch 10000 \
    --hours 8 --workers 8 --wait 30 > out/soak/nohup.log 2>&1 < /dev/null &
```

> 远端**不需要** `redis-py`（本工具用纯 socket 的 `resp_min.py`），
> 只需 Python 3.8+ 和 `openpyxl`（缺了会退化成 CSV，不影响跑）。

### 7.4 输出与判据

输出（`out/soak/`）：

| 文件 | 内容 |
|---|---|
| `..._trend.csv` | **每轮指标时间序列**（核心产物，可直接画图）<br>业务流模式下每段一行，多一个「阶段」列（create/modify/remove） |
| `..._summary.json` | 整体汇总（含实际生效的 `criteria`） |
| `..._soak.log` | 编排日志（每段一行关键指标 + 异常） |
| `..._rounds/` | 异常轮的明细与 `refs.json`（默认只留异常轮） |

其余参数（`--gap` / `--keep-round-stats` / `--round-timeout` / `--soak-out`）
语义同 `datahub_test/soak_test.py`；未识别参数原样透传给 `send_test.py`。

### 判据：四类信号，各有各的用途

| 信号 | 参数 | 默认 | 能看出什么 |
|---|---|---|---|
| **回复率** | `--min-reply-rate` | **按类型**：normal=99，error/destroy/all=不判 | 平台漏处理、回包链路断了 |
| **业务失败** | `--max-biz-fail` | 0（不判） | 回包到了但**被平台拒**（`ErrID != 0`） |
| **lag / 未ACK** | `--max-lag` / `--max-pending` | 0（不判） | 区分「平台没读」与「读了卡住」 |
| **超时未回 / 在途** | `--max-timeout-reply` / `--max-outstanding` | 0（不判） | 这一轮积压了多少 |

业务流模式下**三段用同一套判据**（共用 `judge()`），任一阶段异常就把整组记为异常组。

**业务失败为什么要单独判**（`--max-biz-fail`）：

回复率只看「回包到没到」，但回包到了**不等于办成了** —— 平台可能回：

```json
{"ErrID":-5, "Errmsg":"ref already inserted"}
```

这算**业务失败**，而回复率仍是 **100%**。实测过一整批 create 里 30% 是这种失败，
光看回复率会把它判成"全绿"。跑一夜长稳时这个盲区尤其危险。

取值：`0`=不判（默认）、`-1`=**零容忍**（失败 1 条就报，**长稳推荐**）、`N`=超过 N 条才报。

失败数与原因会进 trend.csv 的「业务成功 / 业务失败 / 业务成功率% / 异常」列：

```
第 1 轮完成: 发送=10 回包=10 回复率=100.0% | 业务: 成功=7 失败=3 成功率=70.0%
  [异常: 业务失败3(零容忍)(ref already inserted×3)]
```

回复率**按用例类型分档**，不是一刀切：

* `normal` = 99%：压测数据本来就该条条有回包（实测 30/30、2000/2000 全回）。
* `destroy` / `error` / `all` = 0（不判）：畸形报文大量不回包是**平台的正常行为**
  （平台读了、XACK 了、故意不回，如 Pwd 非法密文的 `AD232`）。

> ⚠️ **destroy 的回包行为并不固定，别想当然。** 2026-09-29 实测同一天里：
> 上午 account destroy 发 96 回 0（平台压根没读，`lag=96`），
> 下午同样 96 条却 96/96 全回。所以「destroy 不回包」只是"默认别误报"，
> 真要盯 destroy 的回包请显式给 `--min-reply-rate`。

> **回复率的分母分子**：分子只算**能对上本次发送 `request_id` 的回包**。
> 回包流 `DataHub_reply_stream` 是**多条 `ST-*` 共用的全局流**，XREAD 会读到
> 别人的回包以及 `--sync-probe` 自己发的那些 —— 对不上的记进 trend 的
> 「非本次回包」列，不参与判据。所以回复率**恒 ≤ 100%**。

> 阈值默认大多关闭（只记录、不判），这是刻意的：避免长稳跑了一半才发现
> 判据本身在误报。**长稳建议四个阈值都设上**，尤其是 `lag`/`未ACK` ——
> 回包为 0 时只有它能告诉你平台是"没读"还是"读了卡住"。

判据的设计理由与实测证据见 [dev-notes.md](dev-notes.md) 第 2 节。

---

## 8. 平台异常怎么排查

判据是目标流消费组的 `lag` / `未ACK`，**不是回复率**。核心区分：

| 本地未回包 | 未ACK(PEL) | 结论 |
|---|---|---|
| 有 | **有** | 平台收到了但**卡住/崩了** |
| 有 | 没有 | 平台**压根没读**，或**读了但故意不回** |

工具（都在 `tests/`，只读、可随时跑）：

```bash
python tests/_ack_gap.py --stream ST-50                      # 平台停在哪
python tests/_find_culprit.py --assign-id 50 --type destroy  # 逐条揪凶手
python tests/_verify_bulk.py                                 # 复核批量数据
```

> 平台是**多线程**的，**事后反推不出是哪一条** —— 要精确定位得用
> `_find_culprit.py` 单条注入。原理与判定标准见
> [dev-notes.md](dev-notes.md) 第 2 节。

---

## 9. 输出与注意

**输出**：

* `out/logs/{label}.log`：完整运行日志
* `out/performance/{label}_stats.json`：汇总指标
* `out/performance/{label}.xlsx`：汇总 + 按秒明细 + 错误分布（无 openpyxl 时退化成 CSV）

指标口径见 [reference.md](reference.md)。

**注意**：

* **目标 Redis 用 137**，db0。136 上的 Redis 是同事在测别的东西，别去写。
* 本工具会往目标 Redis **真实写入** `ST-<id>`、`ST-<id>-reply`、`DataHub_reply_stream`。
  仅限测试环境；联调真中台前先确认不会污染生产流。
* `--sync-probe N` 会额外真实写入 N 条报文，所以流里条数 = 总条数 + N。
* `.so` 是 Linux 库，Windows 上只能跑 Mock / 发送器，加载插件要在 136。
* Linux 上的 python3.9 通常没装 `redis` 模块，所以 `resp_min.py` 用纯 socket 实现。
* Windows 控制台打印畸形字符可能报编码错，建议 `PYTHONIOENCODING=utf-8`。
* `mock_strategy.py --read-count 1` 可复刻真插件，但会让 mock 成为瓶颈，
  压测时请用默认值 100。
* 测试完记得清掉自己造的号段流（**真平台在用的那条一个都不能碰**）：
  `XINFO CONSUMERS` 确认无真实消费者、`XLEN=0` 且无 pending 后再 `DEL`。
