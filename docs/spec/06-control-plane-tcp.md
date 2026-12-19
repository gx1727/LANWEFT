# 06 控制面（TCP）

控制面是会话状态推进与可靠性裁决的**唯一**通道。

- **传输**：TCP。Client 主动连接 Server，一条控制连接可承载**多个并发会话**。
- **消息格式**：定长帧头 + 二进制消息体（见「帧格式」与「消息体布局」）。
- **连接即上下文**：同一连接内的消息**严格有序**，因此**不存在**陈旧消息问题；
  跨连接的状态由 `login` / `login_ack` 的**权威快照**一次性重建。

## 帧格式（规范性）

控制帧为**小端序**二进制结构，与 08 章的数据包格式采用**同一端序约定**。

```
偏移  大小  字段          说明
0-3   4     magic         u32，协议魔数，固定 0x574E414C（"LANW"）
4-7   4     frame_len     u32，本帧总字节数（含本帧头），见下
8-11  4     header_crc32  u32，帧头校验码，见「帧头校验码」
12    1     msg_type      u8，消息类型编号，见「消息类型编号」
13    1     flags         u8，帧级标志位；bit0-7 全部保留，接收方必须忽略
14    1     body_version  u8，消息体布局版本号；初值为 0
15    1     reserved      u8，保留字节
16..  N     body          消息体，长度 = frame_len − 16
```

- `FRAME_HEADER_SIZE` = **16 字节**（控制帧定长帧头长度）。
- `magic` **必须**为 `0x574E414C`；该常量**不得**随协议版本变更
  （版本差异一律由 `proto_version` / `body_version` 表达，见 08 章「版本比较规则」）。
  按小端序存放时，线路上的**四个字节**为 `4C 41 4E 57`（"LANW"）——
  抓包比对时**必须**按该字节序判断。
- `frame_len` **必须** ≥ **16**（最小帧长即帧头长度）。
- `frame_len` **必须** ≤ **1 MiB**（记为 `max_frame_len`）。
  接收方读到 `frame_len > max_frame_len` 时**必须**丢弃该帧并**关闭连接**
  —— 帧边界已不可信，无法继续解析。
- 接收方**必须**按 `frame_len` **读满**后再解析：
  - **不得**假设一帧一次 `recv` 到达（TCP 是字节流，**必须**处理拆包）；
  - **不得**按换行或任何字节模式切分。
- 发送方**必须**写出完整帧；**不得**依赖多次 `write` 的边界。
- `body_version` 由**消息体布局**的版本决定，与协议版本（`proto_version`）相互独立。
  当前所有消息的 `body_version` **必须**为 `0`。
  接收方遇到**不认识**的 `body_version` 时，**必须**忽略该值，
  按已知定长区尽力解析，并忽略变长区之后的尾部字节（见「扩展区」）。
- **不携带载荷级 CRC32（说明）**：TCP 自身提供字节流校验和与重传，
  控制帧**不**重复**载荷级** CRC32 —— 与 08 章数据面的 `trailer`
  （lv1 CRC32 / lv2·lv3 tag）不同。
  但帧头**必须**携带 `header_crc32`：其目的**不是**完整性校验，而是**帧同步**
  （见「帧头校验码」与「帧同步与失步处理」）。

### 帧头校验码（规范性）

`header_crc32` 使用 **CRC-32/ISO-HDLC**（又称 CRC-32、zlib `crc32`）——
与 08 章 lv1 的 `trailer` **同一变体**，本协议**不**存在第二个 CRC32 变体。

| 参数 | 取值 |
|------|------|
| 宽度 | 32 |
| 多项式 | 0x04C11DB7（反射形式 0xEDB88320） |
| 初值 | 0xFFFFFFFF |
| 输入反射 | 是 |
| 输出反射 | 是 |
| 末尾异或 | 0xFFFFFFFF |
| 校验值 | `"123456789"` → 0xCBF43926 |

**覆盖区间（规范性）**：被校验的字节是帧头中**除 `header_crc32` 字段自身之外**的
**12 字节**，按下列顺序拼接（**不是**帧内的**单一**连续区间）：

```
magic(4) ‖ frame_len(4) ‖ msg_type(1) ‖ flags(1) ‖ body_version(1) ‖ reserved(1)
```

- 上式对应帧内的**两段连续区间**：字节 `0–7` 与字节 `12–15`；
  实现可直接对这两段拼接后的 12 字节计算 CRC32。
- 发送方**必须**在写出帧头前计算并填入该值。
- 接收方**必须**在解析帧头时校验该值；校验失败即判定**失步**（见下）。

**为何校验帧头而不校验载荷（说明）**：载荷完整性已由 TCP 保证，
帧头校验码解决的是**另一个**问题 —— 确认当前读到的字节**确实是一个帧头**。
实现一旦出现消费偏移（多读 / 少读一个字节），
仅凭 `frame_len ∈ [16, 1 MiB]` 这一弱判据，
存在约 1e-5 ~ 1e-6 的概率把随机字节**当成一帧合法控制消息执行**
（例如伪造的 `session_pause` / `session_abort`）；
加上 `magic`（2⁻³² 误命中）与 `header_crc32` 后，该路径被消除。

### 帧头字节示例（规范性）

下例是一个**完整可复核**的控制帧（`login`，`msg_type` = `0x01`）的线上字节。
本例用于**锁定字节序与校验区间**；实现**必须**与之逐字节一致。

```
线上偏移  00 01 02 03 | 04 05 06 07 | 08 09 10 11 | 12 13 14 15
────────  ───────────  ───────────  ───────────  ───────────
字节      4C 41 4E 57 | 22 00 00 00 | D3 E3 D5 CC | 01 00 00 00
          └─ magic ──┘ └ frame_len ┘ └header_crc32┘ └ msg_type ┘ flags body_ver rsvd
```

| 线上偏移 | 字节 | 字段 | 取值 |
|---------|------|------|------|
| `0x00–0x03` | `4C 41 4E 57` | `magic` | 协议魔数；**位于线上最前 4 字节**；小端序解读的 u32 值为 `0x574E414C` |
| `0x04–0x07` | `22 00 00 00` | `frame_len` | 34 = 16（帧头）+ 18（消息体） |
| `0x08–0x0B` | `D3 E3 D5 CC` | `header_crc32` | 小端序解读的 u32 值为 `0xCCD5E3D3` |
| `0x0C` | `01` | `msg_type` | `0x01` = `login` |
| `0x0D` | `00` | `flags` | 保留位 |
| `0x0E` | `00` | `body_version` | 0 |
| `0x0F` | `00` | `reserved` | 保留字节 |
| `0x10–0x21` | `00 03 00 01 00 00 00 00 06 00 64 65 76 2D 41 31 00 00` | `body` | 18 字节：`login` 定长区 8 字节（offset 3 = `max_security_level` = `01`，满足「**必须** ≥ `1`」）‖ `device_id`（`06 00` + "dev-A1"）‖ `token`（`00 00`，空串） |

**`magic` 的字节序陷阱（规范性）**：

- `magic` 是 **u32**，按**小端序**存放 —— 线上字节为 `4C 41 4E 57`，
  **不是** `57 41 4E 4C`，也**不是** ASCII 字符串 "LANW" 的十六进制串写法 `4C 41 4E 57` 之外的任何形式；
- 换言之：抓包工具按字节显示时应当看到 `4C 41 4E 57`；
  按 u32 解读时应当得到 `0x574E414C`。
- 抓包比对**必须**按**线上字节序** `4C 41 4E 57` 判断，**不得**按 `0x574E414C` 的字节序反推。

**校验步骤（规范性）**：接收方读到 16 字节帧头后**必须**依次执行：

1. 比对线上字节 `4C 41 4E 57`（即 `magic` == `0x574E414C`）；
2. 计算 `crc32(字节[0x8] ‖ 字节[0xC:0x10])` 并与 `header_crc32` 比对
   （本例中被校验的 12 字节为 `4C 41 4E 57 22 00 00 00 01 00 00 00`）；
3. 校验 `frame_len` ∈ `[16, max_frame_len]`；
4. 以上**全部通过**后，才**必须**按 `frame_len` 读满 `frame_len − 16` 字节的帧体。

> **可复核性（说明）**：本例的 `header_crc32` 由 **CRC-32/ISO-HDLC**（zlib `crc32`）
> 对上述 12 字节计算得出，实现**必须**能复核出 `0xCCD5E3D3`。

### 帧同步与失步处理（规范性）

接收方**必须**按下列顺序校验帧头，**任一**不通过即判定**失步**（desync）：

1. `magic` == `0x574E414C`；
2. `header_crc32` 校验通过；
3. `frame_len` ∈ `[16, max_frame_len]`。

**失步的处置（规范性）**：

- 失步**必须**导致：**丢弃**该连接上尚未解析的全部数据、**关闭连接**、
  并以 PROTOCOL 类错误码记录（`MAGIC_MISMATCH` / `HEADER_CRC_INVALID` /
  `FRAME_LEN_INVALID`，见 19 章）。
- 失步后**不得**在本连接上继续解析任何帧，**不得**继续执行协议状态机。
- 受影响会话**必须**按 13 章「断线重连」恢复 —— 重新建立控制连接，
  经 `login` / `login_ack` 的**权威快照**重建状态。
  **不得**在失步的连接上「跳过一帧继续解析」。

**为何失步必须断连而非就地续解（说明）**：
被跳过的帧中**可能**含状态转移消息（`session_pause` / `session_abort` /
`missing_chunks`）。
一方跳过、一方不跳过时，双方对会话状态的认知已经分叉；
此时「看似同步、实则状态不一致」的连接比「已断开的连接」更危险 ——
断开的连接可以由权威快照**无歧义**地重建，分叉的连接不能。

**有界扫描（推荐性，非规范性）**：
实现**可以**在关闭连接前执行一次**有界扫描**以辅助定位失步点
（便于区分「对端不是本协议」与「本端消费偏移」）。
若实现提供该能力，其**扫描范围、候选判据与扫描上限**见下节「接收状态机」；
扫描结果**仅用于诊断与日志**；**不得**用于恢复协议状态机，
**不得**把扫描到的帧当作可信的控制消息执行。

### 接收状态机（规范性）

接收方**必须**以如下状态机驱动帧解析。状态机的**内部实现方式自由**
（同步阻塞读、异步回调、协程、事件循环均可），
但其**可观测行为必须**满足本节的状态转移表与约束。

**状态定义（规范性）**：

| 状态 | 含义 |
|------|------|
| `SYNC` | 帧边界可信；按 `frame_len` 正常解析帧 |
| `RESYNC` | 已判定失步；**仅**用于有界扫描与诊断，**不得**回到 `SYNC` |
| `CLOSED` | 连接已关闭；承载的会话按 13 章处理（终结状态） |

**状态转移表（规范性）**：

| 当前状态 | 事件 | 条件 | 动作 | 下一状态 |
|---------|------|------|------|---------|
| `SYNC` | 读入字节 | 缓冲区字节数 < `FRAME_HEADER_SIZE` | 继续等待；**不得**解析 | `SYNC` |
| `SYNC` | 帧头读满 | `magic` 不匹配 | 记 `MAGIC_MISMATCH`；**必须**关闭连接 | `CLOSED`（实现有界扫描时先转 `RESYNC`） |
| `SYNC` | 帧头读满 | `header_crc32` 不匹配 | 记 `HEADER_CRC_INVALID`；**必须**关闭连接 | `CLOSED`（同上） |
| `SYNC` | 帧头读满 | `frame_len` ∉ `[16, max_frame_len]` | 记 `FRAME_LEN_INVALID`；**必须**关闭连接 | `CLOSED`（同上） |
| `SYNC` | 帧头读满 | 三项校验**全部**通过 | 按 `frame_len` **读满**帧体 | `SYNC` |
| `SYNC` | 帧体就绪 | `msg_type` 未知，或定长区 / 变长区非法 | 丢弃该帧（`SERIALIZATION_ERROR` 或「未识别消息必须忽略」）；连接保持 | `SYNC` |
| `SYNC` | 帧体就绪 | 消息合法 | 交给消息处理器 | `SYNC` |
| `SYNC` | 读帧体失败 | 对端中断 / 超时 | 关闭连接；会话进入 13 章「中断处理」 | `CLOSED` |
| `RESYNC` | 逐字节前移 | 命中满足「候选判据」的偏移 | 记录候选偏移（**仅诊断**）；**必须**关闭连接 | `CLOSED` |
| `RESYNC` | 逐字节前移 | 扫描量超过 `resync_max_scan` | **必须**关闭连接 | `CLOSED` |
| 任意 | 连接关闭 / 超时 / 对端 FIN | — | 关闭连接；会话进入 13 章「中断处理」 | `CLOSED` |

**约束（规范性）**：

- 三项校验（`magic` → `header_crc32` → `frame_len`）**必须**在**解析帧体之前**完成；
  **不得**先解析再校验，**不得**在三项校验通过前读取帧体。
- `RESYNC` **不得**回到 `SYNC`；实现**不得**在 `RESYNC` 状态中执行任何协议消息，
  **不得**把扫描到的帧当作可信的控制消息。
- 校验失败时**不得**采用「跳过 16 字节继续同步」的做法 —— 该做法只会把失步**延后**，
  且丢弃的可能是一整帧合法消息。
- 帧体**必须**按 `frame_len` **一次性读满**后再解析；
  读不满即视为对端中断，**必须**关闭连接。

**候选判据（规范性，用于 `RESYNC` 的有界扫描）**：
候选偏移 `p` **必须**同时满足：

1. `p` 起的 `FRAME_HEADER_SIZE` 字节构成**合法帧头**（三项校验通过）；
2. `p` 起的**第一帧**完整可读（可用字节数 ≥ 该帧 `frame_len`）；
3. 第一帧**之后紧邻**的第二帧的**帧头**也完整可读，且其三项校验通过
   （即「**连续两帧自洽**」）。

不满足第 3 条的候选**不得**采信 —— 消息体中偶然出现的 `magic` 几乎必然后跟非法帧头。

**扫描上限（规范性）**：`resync_max_scan` = **64 KiB**。
实现**可以**取更小值，**不得**取更大值。

**伪代码（说明性）**：

```
常量：MAGIC = 0x574E414C
      HEADER_SIZE = 16
      MAX_FRAME_LEN = 1 MiB
      RESYNC_MAX_SCAN = 64 KiB

SYNC（控制面接收循环）
  loop:
    若 缓冲区字节数 < HEADER_SIZE:
        继续读取（阻塞；超时 → CLOSED）
        continue

    h = 缓冲区[0 : HEADER_SIZE]
    magic, frame_len, crc, msg_type, flags, body_version, reserved = 解析(h)

    若 magic != MAGIC:                              → 失步(MAGIC_MISMATCH)
    若 crc32(h[0:8] ‖ h[12:16]) != crc:             → 失步(HEADER_CRC_INVALID)
    若 frame_len < HEADER_SIZE 或 frame_len > MAX_FRAME_LEN:
                                                      → 失步(FRAME_LEN_INVALID)

    body = 精确读取(frame_len − HEADER_SIZE)   # 读不满 → CLOSED（对端中断）
    交给消息处理器(msg_type, body)             # 非法消息只丢帧，不断连
    消费缓冲区前 frame_len 字节
    continue

失步(code):
    记录错误码 code
    若 实现提供有界扫描:  转 RESYNC          # 仅诊断
    否则:                  关闭连接 → CLOSED

RESYNC（仅诊断，不恢复协议状态机）
  从当前偏移逐字节前移，最多 RESYNC_MAX_SCAN 字节:
    若 候选满足「候选判据」:  记录候选偏移;  break
  关闭连接 → CLOSED
```

> **实现提示（说明性）**：缓冲区**必须**支持「读满一帧再消费」的滑动语义 ——
> 读帧体期间到达的字节**必须**留在缓冲区中供下一帧使用，
> **不得**因一次 `read` 读到多帧而丢弃残余字节。

### 首帧锚点（规范性）

- 一条控制连接上的**第一帧必须**是 `login`（`msg_type` = `0x01`）。
  接收方在收到 `login` 之前**必须**丢弃该连接上的一切消息（见「连接生命周期」）；
  首帧不是 `login` 时**必须**关闭连接（`CONTROL_ERROR`）。
- 该锚点的作用是**在连接建立的第一时间确认帧同步**：
  首帧若连 `magic` 与 `header_crc32` 都过不了，说明本端或对端存在消费偏移，
  继续读只会加深错位。

### 帧级错误处理（规范性）

| 情况 | 处理 |
|------|------|
| `magic` != `0x574E414C` | 判定**失步**，丢弃并**关闭连接**（`MAGIC_MISMATCH`） |
| `header_crc32` 校验失败 | 判定**失步**，丢弃并**关闭连接**（`HEADER_CRC_INVALID`） |
| `frame_len == 0` | 判定**失步**，丢弃并**关闭连接**（`FRAME_LEN_INVALID`；读取指针无法推进） |
| `frame_len > max_frame_len` | 判定**失步**，丢弃并**关闭连接**（`FRAME_LEN_INVALID`；帧边界不可信） |
| `frame_len < 16` | 判定**失步**，丢弃并**关闭连接**（`FRAME_LEN_INVALID`；帧长不足以容纳帧头） |
| `msg_type` 未知 | 按「未识别消息必须忽略」丢弃该帧，**连接保持** |
| 定长区长度不足（`frame_len − 16 < 定长区长度`） | 按 `SERIALIZATION_ERROR` 丢弃该帧，**连接保持** |
| 变长区长度越界（字符串/数组长度超出本帧剩余字节） | 按 `SERIALIZATION_ERROR` 丢弃该帧，**连接保持** |
| 保留字节（`reserved`、记录内 reserved）非 0 | **必须忽略**，**不得**视为错误，**连接保持** |
| 定长区数值违反该消息的取值约束（如 `mode = request` 但 `chunk_count > 0`） | 按 `SERIALIZATION_ERROR` 丢弃该帧，**连接保持** |

> **帧头三项校验全部通过** ⇒ 帧边界可信 ⇒ 其后的错误**只丢帧、不断连** ——
> 单条畸形消息**不得**导致整条连接失效。
> **帧头三项校验任一失败** ⇒ 帧边界不可信 ⇒ 判定失步 ⇒ **必须断连**。

### 扩展区（规范性）

- 定长区与变长区之后若仍有剩余字节，该部分为**扩展区**。
- 接收方**必须**忽略扩展区的全部内容，**不得**因扩展区非空而报错。
- 扩展区是后续版本新增字段的落点：**新增字段只能追加在扩展区**，
  既有字段的偏移与大小**不得**变更。
- 若某条消息把扩展区定义为**可解析结构**（如 `upload_start` 的 TLV 列表），
  其解析规则以该消息的说明为准；其中**未识别**的 tag 或内容**必须**跳过，
  不得因此报错。旧接收方不解析扩展区时仍按本条忽略全部内容。
- 因此**同一 `msg_type` 的定长区一旦发布即冻结**。
- **内联重复记录例外（规范性）**：对**内联重复记录**（如 `material_available` /
  `material_list_ack` 的 `entries[]`，各条背靠背、无独立长度前缀），
  新增字段**不得**追加在每条记录尾部 —— 旧解码器会把追加字节误读为**下一条**的起始字节，
  导致整批错位。此类记录新增字段**必须**使用记录内既有的 `reserved` 区
  （见「帧级错误处理」中「记录内 `reserved` 非 0 必须忽略」）。

### TCP 特有约束（规范性）

- 控制连接**必须**启用 `TCP_NODELAY`（控制消息延迟敏感，禁止 Nagle 合并）。
- 发送方**应当**把多个待发消息合并为一次 `write`（减少系统调用与报文段数）；
  但**不得**为合并而延迟发送超过 **50 ms**（信用与裁决节奏，见 11 章）。
- 接收方**必须**为每条连接维持独立的读缓冲与写队列；
  **不得**在写队列阻塞时阻塞读循环（否则会与心跳超时相互放大）。

## 消息体编码约定（规范性）

每条消息体由**定长区**与**变长区**两部分组成：

```
body := 定长区（长度与偏移见各消息表） ‖ 变长区（按各消息规定的顺序排列）
```

### 基本类型

| 类型 | 编码 |
|------|------|
| `u8` / `u16` / `u32` / `u64` | 小端序定长整数 |
| `bool` | `u8`，`0` = 假，`1` = 真；其他取值视为非法 |
| `enum8` | `u8`，取值见「枚举」 |
| `str` | `u16` 长度 + UTF-8 字节（**不含**结尾 NUL）；长度 `0` 表示**无值**（null） |
| `blob` | `u32` 长度 + 原始字节；仅用于明确声明为二进制的字段（**不得**用 `str` 承载二进制） |
| `hash32` | **32 字节原始 Blake3 摘要**（非十六进制串） |
| `token16` | 16 字节原始令牌（不透明；见 09、20 章） |
| `chunk_list` | `u32` 条数 + 条数 × `u32` `chunk_id`（**必须**升序） |
| `record[]` | `u16` 条数 + 条数 × 定长记录（记录布局见表） |

### 可选字段的表示（规范性）

- **定长可选字段**（`u32` 计数类）：使用**存在标志位**。
  标志位为 `0` 时该字段**必须**取 `0`，且接收方**必须**按「未携带」处理。
- **变长可选字段**（字符串类）：长度 `0` 即表示未携带。
- `hash32` 类可选字段：使用存在标志位；标志位为 `0` 时**不得**出现该字段的 32 字节。

> **为什么不用哨兵值**：早期草案曾用 `0xFFFFFFFF` 表示「未知」。
> 该写法把「值域上界」与「无值」混为一谈，且 `chunk_count` 的理论上界与哨兵接近时会产生歧义。
> 本规范统一改用**存在标志位**。

### 枚举

| 枚举 | 取值 |
|------|------|
| `result` | `0` = fail，`1` = success |
| `direction` | `0` = upload，`1` = download，`2` = peer |
| `peer_mode` | `0` = push（发起方发送），`1` = pull（发起方接收） |
| `peer_role` | `0` = sender，`1` = receiver |
| `transport` | `0` = direct，`1` = relay_r2（S 转发同一 peer 会话） |
| `switch_reason` | `0` = direct_unreachable，`1` = direct_stalled，`2` = relay_capacity，`3` = policy，`4` = direct_recovered |
| `transport_pref` | `0` = auto，`1` = direct，`2` = relay |
| `state` | `0` INIT、`1` NEGOTIATING、`2` TRANSFERRING、`3` PAUSED、`4` VERIFY、`5` COMMIT、`6` COMPLETED、`7` ABORTED（见 10 章） |
| `missing_chunks.mode` | `0` = report，`1` = request |
| `proto_version` | 三个 `u8`：`major` / `minor` / `patch`，按 major → minor → patch 逐段数值比较（见 08 章「版本比较规则」） |
| `visibility` | `0` = PRIVATE、`1` = SHARED、`2`–`127` 预留（`2` 规划为部门、`3` 为组织）、`128`–`255` 非法；见「可见性枚举」 |
| `media_kind` | `0` = UNKNOWN、`1` = IMAGE、`2` = VIDEO、`3` = AUDIO、`4` = DOCUMENT、`5` = ARCHIVE、`6` = EXECUTABLE、`7` = OTHER；见「素材类型枚举」 |

### 可见性枚举（规范性）

素材记录的**可见性**用一个 `enum8` 表达，决定谁能列举、谁能拉取它。

| 值 | 名称 | 可见范围 / 可拉取者 |
|----|------|---------------------|
| `0` | `PRIVATE` | 仅归属方 |
| `1` | `SHARED` | 所有已认证设备 |
| `2`–`127` | 预留 | 供未来权限模型（`2` = 部门、`3` = 组织，**仅为规划**，当前非规范） |
| `128`–`255` | 非法 | 接收方**必须**按 `PRIVATE` 处理，**应当**记日志 |

- **与旧 `shared` 标志的关系（规范性）**：凡承载可见性的旧字段
  （`upload_start.flags.bit1`、素材条目记录 `flags.bit0`）**必须**等于
  `(visibility == SHARED)`。据此，不认识新枚举值的旧接收方**至多**把
  「部门 / 组织」读成「私有」，**不得**读成「共享」—— 降级方向为 **fail closed**。
- **未知值（规范性）**：接收方读到 `128`–`255` 或任何未定义的预留值时，
  **必须**按 `PRIVATE` 处理；**不得**因未知枚举值丢弃帧或断开连接。
- **预置素材不是一种可见性**：它由「`owner_device_id` 为空串」推导（归 Server），
  与可见性正交（见 09 章）。

### 素材类型枚举（规范性）

素材条目的**类型**由 Server 对文件**内容**的实测得出，**不得**由文件名后缀推断。

| 值 | 名称 | 含义 |
|----|------|------|
| `0` | `UNKNOWN` | 未探测（或探测不出） |
| `1` | `IMAGE` | 图片 |
| `2` | `VIDEO` | 视频 |
| `3` | `AUDIO` | 音频 |
| `4` | `DOCUMENT` | 文档 |
| `5` | `ARCHIVE` | 压缩包 |
| `6` | `EXECUTABLE` | 可执行文件 |
| `7` | `OTHER` | 其它 |

- **实测而非声明（规范性）**：类型**必须**来自对文件内容的探测。文件名后缀可被任意
  改名，不构成类型依据 —— 依据后缀决定「能不能内联渲染」「能不能按图片解码」会
  失去安全边界。Server 侧据此产出的准入判定同样以实测类型为准。
- **未知值（规范性）**：接收方读到未定义的 `media_kind` 值时，**必须**按 `OTHER` 处理；
  **不得**因未知值丢弃帧或断开连接。
- **类型是提交时的终值（规范性）**：类型在素材**提交落盘**时探测确定。Client 收到的
  `media_kind` 即最终类型；此后**不得**改变。

### 记录内联字符串（说明）

`login_ack` 的会话快照记录含一个可变的错误码字符串。
该字符串**内联**在记录的定长部分之后，长度由记录内的 `code_len` 给出，
记录总长 = 定长部分 + `code_len`。**必须**先读定长部分，再读 `code_len` 字节，
然后才是下一条记录。

## 连接生命周期（规范性）

1. Client 主动连接 Server 的控制端口。
2. Client **必须**在连接建立后**立即**发送 `login` 帧。
3. Server **必须**校验 `login`（认证凭据、协议版本、设备身份）；
   校验失败**必须**以 `login_ack`（`result` = fail）回应并**关闭连接**。
4. Server **必须**在收到 `login` 之前**丢弃**该连接上的一切消息。
5. 校验通过后，Server 回 `login_ack`，其中携带被成功恢复会话的**权威快照**。
6. 连接存续期间，双方**必须**按「心跳与超时」维持连接。
7. 任一方关闭连接时，该连接承载的会话进入**中断**处理（见 13 章）。

**握手超时（规范性）**：Server **必须**在连接建立后 **10 秒**内未收到 `login` 时
关闭该连接（防止半开连接占用资源）。
连接建立失败（如对端拒绝、地址不可达）按 `CONNECTION_FAILED` 记录
（见 19 章）；连接被任一方关闭按 `CONNECTION_CLOSED` 记录。

## 认证与身份（规范性）

- 身份在**连接握手**阶段确定，**不得**依赖后续消息自证。
- Server **必须**把每条控制连接**绑定到唯一 `device_id`**；
  该连接上的一切会话**必须**属于该 `device_id`。
- `device_id` **必须**与认证凭据绑定（见 21 章）；
  不一致**必须**以 `CLIENT_ID_INVALID` 拒绝。
- **在线状态由连接存续直接表达**：该设备**至少有一条**连接存活即为在线。
  Server **必须**维护连接表，并据此回答「某设备是否在线」。

## 连接与设备的关系（规范性）

- 一条控制连接**只**绑定一个 `device_id`；反向**不**成立 ——
  同一 `device_id` **可以**同时持有**多条**控制连接。
- **多连接是合法状态**，典型形态：一条**常驻连接**（peer 监听 / 清单轮询）
  与业务时另建的**临时连接**并存。
  Server **必须**支持同一 `device_id` 的多条连接并存，**不得**因新连接的
  建立而使旧连接失效，也**不得**因旧连接断开而使新连接失效。
- Server **必须**维护「`device_id` → 该设备当前**全部存活**连接」的映射，
  并据此回答「某设备是否在线」与「把控制消息投给哪条连接」（见下）。
- **信令投递路由（规范性）**：Server 向某设备投递控制消息时，
  **必须**按下列规则选择连接：
  1. **有会话归属**的消息（`peer_accept` / `peer_abort` / `session_pause` /
     `peer_transport_switch`，以及 peer 会话的控制中继）
     **必须**投给**该会话绑定的**那条连接；peer 会话在两端各绑定一条，
     两端各收一份。
  2. **无会话归属**的新请求（`peer_offer`）**必须**投给该设备**全部存活**连接 ——
     接收方**可以**在任何一条上应答；只投其中一条会让另一条上的接收方
     永远看不到请求。
  3. **数据面端点**（对端地址、UDP 端口）**必须**取自**会话绑定连接**的来源地址，
     **不得**取自「该设备当前连接」的地址 —— 同一设备的多条连接可能来自
     不同接口，地址不对则数据面必然连不通。
- **客户端的连接用法（规范性）**：短事务（清单查询、业务命令、可见性变更）
  **应当**放在**常驻连接**上；长事务（上传、下载、peer 传输）**可以**另建连接。
  无论用哪种，Server 的投递路由**必须**按上述规则执行 ——
  客户端**不得**依赖「只有一条连接」这一前提。
- **连接断开的影响范围（规范性）**：断开一条连接**只**影响**该连接承载**的会话
  （见 09 章、13 章）；同一设备的**其他**连接**不**受影响。

## 会话与连接的关系（规范性）

- 一条控制连接**可以**承载**多个并发会话**；
  消息中的 `session_id` 用于区分会话，因此 `session_id`
  在所有会话类消息中**必须**出现。
- 控制通道**不重放历史帧流**；13 章规定的持久化完成回执可以幂等重发。同一连接内的消息**严格有序**，
  跨连接的状态由 `login` 的**权威快照**一次性重建。
- 数据面与控制面**相互独立**：控制连接承载 N 个会话时，
  数据面端口**可以**被多个会话共用 —— UDP 包头中的 `session_id`
  足以区分（见 08 章）。

## 心跳与超时（规范性）

| 消息 | 方向 | 触发 |
|------|------|------|
| `ping` | 双向 | 对端 **10 秒**内未送达任何消息 |
| `pong` | 双向 | 收到 `ping` 后**立即** |

- 任一方**必须**保证：连接上**每 10 秒内至少有一条消息发出**。
  空闲（对端 10 秒未回任何消息）时发送 `ping`；收到 `ping` **必须**立即回 `pong`。
  「空闲」按**收到**的流量判定 —— 对端有消息往来时不必额外发 `ping`。
- **30 秒**内未收到该连接的任何消息时，接收方**必须**关闭该连接
  （按 `TIMEOUT_HEARTBEAT` 记录，见 19 章）。
- 「任何消息」**包括数据面报文** —— 数据面走的就是该连接上的 socket，
  收到它同样证明对端还活着。
- 连接超时（30s）**必须**早于会话超时（60s，见 09 章）触发：
  **先**断开连接，**再**由会话超时兜底清理。

## 消息类型编号

| 编号 | 消息 | 方向 | 用途 |
|------|------|------|------|
| `0x01` | login | Client→Server | 连接握手、认证与恢复请求 |
| `0x02` | login_ack | Server→Client | 握手结果与权威快照 |
| `0x03` | upload_start | Client→Server | 发起上传 |
| `0x04` | upload_accept | Server→Client | 接受上传，返回会话参数 |
| `0x05` | download_start | Client→Server | 发起下载 |
| `0x06` | download_accept | Server→Client | 接受下载，返回会话参数 |
| `0x07` | missing_chunks | 双向 | 两级缺失（完全缺失块 + 部分缺失 symbol 掩码）报告 / 索要；**报告方恒为接收方** |
| `0x08` | resume_session | Client→Server | 恢复会话（显式暂停后的恢复） |
| `0x09` | resume_ack | Server→Client | 恢复确认与权威状态 |
| `0x0A` | progress_update | 双向 | 传输进度更新；**发布方恒为接收方** |
| `0x0B` | udp_ready | Server→Client | UDP 可用性通知 |
| `0x0C` | upload_complete | Server→Client | 上传完成（接收方 Server 上报） |
| `0x0D` | download_complete | Client→Server | 下载完成（接收方 Client 上报） |
| `0x0E` | session_pause | 双向 | 暂停会话 |
| `0x0F` | session_abort | 双向 | 终止会话；**发布方受限**，见下方说明 |
| `0x10` | asset_recall | Client→Server | 请求撤回（删除）已上传的素材记录 |
| `0x11` | asset_recall_complete | Server→Client | 撤回处理结果回执 |
| `0x12` | ping | 双向 | 心跳 |
| `0x13` | pong | 双向 | 心跳应答 |
| `0x14` | reconcile_request | 双向 | 摘要对帐请求（**发布方恒为接收方**） |
| `0x15` | reconcile_response | 双向 | 摘要对帐应答（**发布方恒为发送方**） |
| `0x16` | material_available | Server→Client | 共享清单变更通知 |
| `0x17` | material_list | Client→Server | 查询共享清单 |
| `0x18` | material_list_ack | Server→Client | 共享清单查询应答 |
| `0x19` | delivery_offer | Server→Client | 主动投递提议（携带全套会话参数） |
| `0x1A` | delivery_response | Client→Server | 投递应答（接受 / 拒绝） |
| `0x1B` | complete_ack | 双向 | 数据发送方确认已持久化接收方的完成回执 |
| `0x1C` | window_update | 双向 | 窗口推进信用；**发布方恒为接收方** |
| `0x1D` | peer_start | Client→Server | 发起 C↔C 传输意图 |
| `0x1E` | peer_offer | Server→Client | 向对端提议 C↔C 传输 |
| `0x1F` | peer_response | Client→Server | 对端接受 / 拒绝与数据面端口 |
| `0x20` | peer_accept | Server→Client | C↔C 会话建立与端点 |
| `0x21` | peer_relay_plan | Server→Client | R1 预选中转计划（两段会话） |
| `0x22` | peer_complete | 双向 | C↔C 完成；**恒由接收方发布**，经 Server 中继 |
| `0x23` | peer_transport_switch | Server→Client | direct ⇄ relay_r2 中途切换；携带新端点 |
| `0x24` | device_list | Client→Server | 查询设备清单（「同事雷达」的数据源） |
| `0x25` | device_list_ack | Server→Client | 设备清单查询应答 |
| `0x26` | asset_set_visibility | Client→Server | 变更自己上传的素材的可见性 |
| `0x27` | asset_set_visibility_complete | Server→Client | 可见性变更回执 |
| `0x30` | asset_thumbnail | Client→Server | 查询一张素材缩略图 |
| `0x31` | asset_thumbnail_ack | Server→Client | 缩略图查询应答 |
| `0x32` | biz_command | Client→Server | L2 通用业务命令（文件夹 / 移动等） |
| `0x33` | biz_command_ack | Server→Client | 业务命令应答 |
| `0x00`、`0x28`–`0x2F` | — | — | **保留**，接收方必须按「未识别消息必须忽略」处理（`0x30`–`0x7F` 与 `0x80`–`0xFF` 的号段划分见 27 章「扩展点」） |

> **方向标注约定**：标记为「双向」的消息，其**发布方由会话方向决定**：
> `missing_chunks`（`mode=report`）、`progress_update` 与 `window_update` 由**接收方**发布；
> `peer_complete` 由**接收方**发布（经 Server 中继）；
> `session_pause` 双方均可发布；`mode=request` 的 `missing_chunks` 由**发送方**发布。
> 见 10 章「视角定义」。

> **`window_update` 的发布方（规范性）**：`window_update` 恒由**接收方**发布
> （上传方向为 Server，下载方向为 Client）。它是窗口推进的**信用**载体，
> 只携带计数、不携带缺失列表（见 11 章「窗口推进信用」）。

> **投递消息的发布方（规范性）**：`delivery_offer` 恒由 **Server** 发布，
> `delivery_response` 恒由 **Client** 发布（见 09 章「主动投递」）。
>
> **共享清单消息的发布方（规范性）**：`material_available` 与 `material_list_ack`
> 恒由 **Server** 发布，`material_list` 恒由 **Client** 发布
> （见 09 章「素材可见性与共享清单」）。
>
> **可见性变更消息的发布方（规范性）**：`asset_set_visibility` 恒由 **Client** 发布，
> `asset_set_visibility_complete` 恒由 **Server** 发布（见 09 章「变更可见性」）。
>
> **业务命令消息的发布方（规范性）**：`biz_command` 恒由 **Client** 发布，
> `biz_command_ack` 恒由 **Server** 发布（见 09 章「素材路径与文件夹」）。
>
> **摘要对帐消息的发布方（规范性）**：`reconcile_request` 恒由**接收方**发布，
> `reconcile_response` 恒由**发送方**发布。
> 上传方向为 Server → Client；下载方向为 Client → Server（见 12 章）。
>
> **`session_abort` 的发布方（规范性）**：仅 **Server**、**接收方**与**源文件读取失败的发送方**
> 有权发布。非 Server 的接收方仅可使用 10 章「终止权」列明的原因；
> 非 Server 的发送方仅可在源文件读取失败时以 `SOURCE_READ_ERROR` / `FILESYSTEM_ERROR` 发布。
> 详见 10 章「终止权」。

> **断线重连的恢复不走** `resume_session` / `resume_ack`，
> 而是走 `login` 的恢复列表与 `login_ack` 的权威快照（见「连接生命周期」与 13 章）。

## 消息层归属（规范性）

本规范的控制面分为两层：**L1 传输控制层**与 **L2 业务控制层**。
两层的定义、层间契约与扩展机制见 [27 章](27-layering-contract.md)；
本章只给出**每条消息的层归属**，供实现划分模块与审查归属。

- **L1（传输控制层）**：会话生命周期、块与符号、位图、缺失裁决、流控信用、
  完整性校验、恢复与权威快照、控制通道自身的帧同步与心跳。
- **L2（业务控制层）**：素材记录、共享清单、可见性、主动投递、设备清单、
  C↔C 编排与授权。

**层归属不改变线格式**：层归属表是**正交的标签**，不是消息体的重新划分；
既有消息的定长区大小、字段偏移与语义**不因分层而改变**。

| 编号 | 消息 | 层 | 归属理由 |
|------|------|---|----------|
| `0x01` | `login` | L1 | 认证与连接建立属控制通道；`capabilities` 位图承载 L2 特性声明，但消息本身属 L1 |
| `0x02` | `login_ack` | L1 | 同上 |
| `0x03` | `upload_start` | L1+L2 | 传输参数（`size` / `file_hash`）与业务声明（`file_name` / `mtime` / 共享标志 / 可见性；扩展区可带 `folder_path`）同体 |
| `0x04` | `upload_accept` | L1+L2 | 传输参数（`window` / `chunk_size` / 端口 / 安全等级）与业务产物（`file_exists` / `asset_id`）同体 |
| `0x05` | `download_start` | L1 | 只带内容寻址（`file_hash`）与尺寸，无任何业务标识 |
| `0x06` | `download_accept` | L1 | 全为会话参数 |
| `0x07` | `missing_chunks` | L1 | 缺失裁决属传输机制 |
| `0x08` | `resume_session` | L1 | 会话恢复属传输机制 |
| `0x09` | `resume_ack` | L1 | 同上 |
| `0x0A` | `progress_update` | L1 | 进度属传输机制 |
| `0x0B` | `udp_ready` | L1 | 数据面可用性属传输机制 |
| `0x0C` | `upload_complete` | L1+L2 | 完成事件属 L1；`asset_id` 是 L2 的业务产物 |
| `0x0D` | `download_complete` | L1 | 完成事件属 L1 |
| `0x0E` | `session_pause` | L1 | 会话生命周期属传输机制 |
| `0x0F` | `session_abort` | L1 | 会话终止属传输机制 |
| `0x10` | `asset_recall` | L2 | 素材撤回属业务策略 |
| `0x11` | `asset_recall_complete` | L2 | 同上 |
| `0x12` | `ping` | L1 | 心跳属控制通道 |
| `0x13` | `pong` | L1 | 同上 |
| `0x14` | `reconcile_request` | L1 | 摘要对帐属可靠性机制 |
| `0x15` | `reconcile_response` | L1 | 同上 |
| `0x16` | `material_available` | L2 | 共享清单通知属业务策略 |
| `0x17` | `material_list` | L2 | 共享清单查询属业务策略 |
| `0x18` | `material_list_ack` | L2 | 同上 |
| `0x19` | `delivery_offer` | L2 | 主动投递属业务策略，但承载 L1 会话参数 |
| `0x1A` | `delivery_response` | L2 | 同上 |
| `0x1B` | `complete_ack` | L1 | 完成回执确认属传输机制 |
| `0x1C` | `window_update` | L1 | 流控信用属传输机制 |
| `0x1D` | `peer_start` | L2 | C↔C 编排属业务策略 |
| `0x1E` | `peer_offer` | L2 | 同上 |
| `0x1F` | `peer_response` | L2 | 同上 |
| `0x20` | `peer_accept` | L2 | 同上 |
| `0x21` | `peer_relay_plan` | L2 | 同上 |
| `0x22` | `peer_complete` | L2 | 同上 |
| `0x23` | `peer_transport_switch` | L2 | 同上 |
| `0x24` | `device_list` | L2 | 设备清单属业务发现 |
| `0x25` | `device_list_ack` | L2 | 同上 |
| `0x26` | `asset_set_visibility` | L2 | 可见性变更属业务策略 |
| `0x27` | `asset_set_visibility_complete` | L2 | 同上 |
| `0x30` | `asset_thumbnail` | L2 | 素材缩略图属业务派生数据 |
| `0x31` | `asset_thumbnail_ack` | L2 | 同上 |
| `0x32` | `biz_command` | L2 | 通用业务命令信封（文件夹 / 移动等）；不得进入 L1 状态机 |
| `0x33` | `biz_command_ack` | L2 | 同上 |

## 消息体布局

各消息体的偏移均**相对于消息体首字节**（即帧内偏移 16）。
定长区之外的变长区按表中「变长区顺序」依次排列。

### login（`0x01`）

**定长区（8 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 1 | proto_major | u8 | Client 支持的**最高**协议版本 major |
| 1 | 1 | proto_minor | u8 | 同上 minor |
| 2 | 1 | proto_patch | u8 | 同上 patch |
| 3 | 1 | max_security_level | enum8 | Client 支持的**最高**安全等级（`1` = lv1，`2` = lv2，`3` = lv3，见 20 章）；**必须** ≥ `1` |
| 4 | 2 | resume_count | u16 | 待恢复会话条目数；**无待恢复会话时为 0**；**必须** ≤ `max_sessions_per_connection`（64，见 09 章） |
| 6 | 1 | security_suite_mask | u8 | lv3 套件位图：bit0 = AES-256-GCM，bit1 = ChaCha20-Poly1305；`max_security_level < 3` 时可置 0 |
| 7 | 1 | reserved | u8 | 保留 |

**变长区（顺序固定）**

1. `device_id`：`str`。设备标识；**必须**与认证凭据绑定的身份一致（见 21、23 章）。
2. `name`：`str`。设备**显示名**（用户可见的名字，允许任意 UTF-8，含汉字）；
   空串（长度 0）表示**未提供**。
3. `token`：`str`。认证凭据；采用客户端证书时**必须**为空串（长度 0）。
4. `resume[]`：`resume_count` 条记录，每条 **20 字节定长**：

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 4 | next_chunk_id | u32 | 恢复提示（**仅接收方提供**）；`flags.bit0 = 0` 时**必须**为 0 |
| 12 | 4 | missing_count | u32 | 恢复提示（**仅接收方提供**）：缺失 **symbol 总数**（精确值）；`flags.bit1 = 0` 时**必须**为 0 |
| 16 | 1 | flags | u8 | bit0 = `next_chunk_id` 有效，bit1 = `missing_count` 有效；bit2-7 保留 |
| 17 | 3 | reserved | — | 保留 |

**显示名 `name`（规范性）**：

- `name` 是**展示名**，**不是**身份：它**可以**与其它设备重名、
  **可以**随时修改。设备身份**始终**是 `device_id`（见 23 章）。
- `name` **不得**参与认证、授权或审计判定（见 21 章）；
  Server **必须**以 `device_id` 作为身份与凭据绑定的依据。
- `name` **不得**包含凭据类信息（见 23 章「隐私」）。
- 长度由 `u16` 承载（**最多 65535 字节**）；Client **应当**保持简短。
- 空串表示**未提供**：Server **不得**因此拒绝登录，
  **应当**在展示层回落到 `device_id`。
- 同一 `device_id` 再次登录时，非空 `name` **必须**覆盖旧值；
  空串**不得**覆盖 Server 已知的显示名 —— Server **应当**沿用上一次提供的值，
  从未提供过时**才**为空串。

**兼容性（规范性）**：`name` 位于变长区**中部**（`device_id` 与 `token` 之间），
是**线格式变更**：按旧版解码 `login` 的接收方会把 `name` 读作 `token`，
进而错位解析后续字段。因此本字段要求**两端同步升级**，并**必须**随
`proto_minor` 的提升发布（v0.3.0 → v0.4.0，见 08 章「版本比较规则」、
26 章「版本策略」）。

**恢复列表的方向规则（规范性）**：续传起点来自**接收方**的位图，
因此**只有接收方才可能提供**它：

| direction | 恢复列表的提供方 | `next_chunk_id` / `missing_count` |
|-----------|-----------------|-----------------------------------|
| `upload` | Client（**发送方**） | **必须**未携带（`flags.bit0` / `flags.bit1` = 0；Server 用自己的位图计算） |
| `download` | Client（**接收方**） | **必须**携带（`flags.bit0` / `flags.bit1` = 1；Server 没有 Client 的位图） |

**幂等（规范性）**：同一连接上重复的 `login` **必须**被 Server 忽略
（一条连接**只**能握手一次）；Client **不得**在同一连接上重复握手。

### 能力位（规范性）

`login_ack.capabilities` 是 Server 声明**自身支持哪些可选控制消息**的位图。
Client **必须**在发送可选消息**之前**据此判断，**不得**向不支持的 Server 发送。

- 位序为**低位在前**：`bit0` = 掩码 `0x0001`，`bit1` = `0x0002`，依此类推。
- 未知位**必须**被忽略（不得视为「不支持已知位」）。
- **旧 Server 恒为 0**：不认识 `capabilities` 的旧 Client **必须**按「不支持任何可选消息」处理。

| 位 | 掩码 | 含义 |
|----|------|------|
| bit0 | `0x0001` | 支持 `asset_set_visibility`（`0x26`）与 `asset_set_visibility_complete`（`0x27`） |
| bit1 | `0x0002` | 本 Server 的**数据层是 TCP**（见 07 章「数据层模式」）—— 会话的数据面全程走 TCP 数据面连接 |
| bit2 | `0x0004` | 支持 `asset_thumbnail`（`0x30`）与 `asset_thumbnail_ack`（`0x31`） |
| bit3 | `0x0008` | 支持 `biz_command`（`0x32`）与 `biz_command_ack`（`0x33`）（L2 业务命令 / 文件夹） |

> **为何不用版本号承载能力（说明）**：本规范的版本号策略是「**纯加法**变更不动版本号，
> 线格式不兼容才升 `minor`（`0.x` 阶段）或 `major`（`≥ 1.0`）」（见 08 章「版本比较规则」）。可见性变更与能力位都是
> 纯加法 —— 旧端忽略即可 —— 若用版本号当开关，每加一个特性就要动一次版本号，
> 反而失去「旧端忽略新字段」这条免升级的收益。故用**能力位**逐特性灰度。

### login_ack（`0x02`）

**定长区（10 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 1 | result | enum8 | `0` = fail，`1` = success |
| 1 | 1 | reserved | u8 | 保留 |
| 2 | 1 | proto_major | u8 | Server 选定的协议版本 major |
| 3 | 1 | proto_minor | u8 | 同上 minor |
| 4 | 1 | proto_patch | u8 | 同上 patch |
| 5 | 1 | reserved | u8 | 保留 |
| 6 | 2 | sessions_count | u16 | 权威快照条目数；**无待恢复会话时为 0**；**必须** ≤ `max_sessions_per_connection`（64，见 09 章） |
| 8 | 2 | capabilities | u16 | Server 能力位图（见「能力位」）；**旧接收方必须忽略** |

**变长区（顺序固定）**

1. `code`：`str`。失败时的机器可判定错误码（取值见 19 章，如 `LOGIN_FAILED` /
   `PROTO_VERSION_UNSUPPORTED` / `CLIENT_ID_INVALID` / `DEVICE_PENDING` /
   `DEVICE_BLOCKED`）；成功时**必须**为空串。
2. `link_token`：`token16`。**本次控制连接**的数据面 PROBE 秘密；成功时**必须**非零，失败时全 0。
   见 07、20 章。
3. `sessions[]`：`sessions_count` 条快照记录，每条 = **42 字节定长** + `code_len` 字节内联字符串。

**快照记录定长区（42 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 1 | result | enum8 | 该会话的恢复结果 |
| 9 | 1 | direction | enum8 | 会话方向 |
| 10 | 1 | state | enum8 | 会话当前状态（见 10 章）；`result` = fail 时**必须**为 ABORTED |
| 11 | 1 | security | enum8 | bit0–1 = 安全等级（`1`/`2`/`3`），bit2–3 = lv3 套件（`0` = 无，`1` = AES-256-GCM，`2` = ChaCha20-Poly1305），bit4–7 保留 |
| 12 | 4 | chunk_count | u32 | 会话参数 |
| 16 | 4 | chunk_size | u32 | 逻辑块大小（`symbol_size` 的整数倍，`1 ≤ S ≤ 64`） |
| 20 | 4 | window | u32 | 会话级在途 **symbol** 上限 |
| 24 | 4 | connection_window | u32 | **连接级**在途 **symbol** 上限（见 11 章） |
| 28 | 4 | next_chunk_id | u32 | **续传顺序起点**：**接收方**位图中第一个尚未**收全**的 `chunk_id` |
| 32 | 4 | missing_count | u32 | **接收方**位图中尚未收到的 **symbol 总数**（精确值） |
| 36 | 2 | udp_port | u16 | 数据面端口；**可能因会话重建而变化** |
| 38 | 2 | tcp_port | u16 | 数据面 TCP 端口；`0` 表示数据层是 UDP（见 07 章「数据层模式」） |
| 40 | 2 | code_len | u16 | 该会话失败时的错误码长度；成功时为 0 |

紧随记录定长区之后是 `code_len` 字节的 ASCII 错误码（见「记录内联字符串」）。

- `result` = fail 时保留请求的 `session_id`、`state = ABORTED` 与实际 `code_len`；无效的参数字段置 0。
- **快照的帧长边界（规范性）**：权威快照**必须**在一帧内下发完毕
  （不引入分页）。由于 `sessions_count` **必须** ≤ `max_sessions_per_connection`
  （64，见 09 章），快照的最大体积为 64 × (42 + `code_len`) 字节，
  **远小于** `max_frame_len`（1 MiB）——
  因此「快照必须一帧内完整」**始终可编码**。
- **权威快照的效力（规范性）**：快照确定会话关联、协商参数和端口；续传字段是接收方持久化位图的摘要，**不得**据此覆盖位图或接收方的本地提交阶段。`state = COMPLETED` 的回执交付见 13 章。
- Client 若不支持 Server 选定的 `proto_version`，**必须**关闭连接（见 08 章版本比较规则）。

> **安全等级字段的共性（规范性）**：`security_level` / `security_suite` 出现在
> `upload_accept` / `download_accept` / `delivery_offer` / `peer_offer` / `peer_accept`，
> 表示**本会话**选定的等级与 lv3 套件；默认 `security_level = 1`（lv1）。
> 等级在会话生命周期内**不可变**；恢复时**必须**与快照记录 `security` 字节一致。
> 协商规则、密钥派生与 PROBE token 见 20、07 章。

### upload_start（`0x03`）

**定长区（28 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 可为 0；由 Server 生成并在 `upload_accept` 中回填 |
| 8 | 8 | size | u64 | 文件大小（字节）；**必须**满足 09 章的「文件大小上限」 |
| 16 | 8 | mtime | u64 | 文件修改时间戳（UTC 秒）；Server 依此记录素材时间属性 |
| 24 | 1 | flags | u8 | bit0 = `session_id` 有效；bit1 = **共享（旧字段）**；bit2 = `visibility` 有效；bit3-7 保留 |
| 25 | 1 | visibility | enum8 | **原 `reserved[0]`**；目标可见性，仅当 `flags.bit2 = 1` 时有效 |
| 26 | 2 | reserved | — | 保留 |

**变长区（顺序固定）**

1. `file_hash`：`hash32`。文件内容的 Blake3 摘要。
2. `file_name`：`str`。文件名（UTF-8）。

**共享标志（规范性）**：`flags.bit1 = 1` 表示该素材**声明为共享** ——
上传完成后它对**所有已认证设备**可见、可拉取；`flags.bit1 = 0` 表示
**私有**，仅归属方可见、可拉取。归属方**始终**保留撤回权，
无论该素材是否共享（见 09 章「素材可见性与共享清单」）。
`flags.bit1` **必须**等于 `(visibility == SHARED)`；它作为旧端兼容回退保留，
新实现**应当**优先使用 `visibility`。

**可见性（规范性）**：`flags.bit2 = 1` 时，偏移 25 给出目标可见性枚举值
（见「可见性枚举」）；`flags.bit2 = 0` 时接收方**必须**由 `flags.bit1` 派生
（`1` → `SHARED`，`0` → `PRIVATE`）。可见性在上传时确定，但归属方事后**可以**
通过 `asset_set_visibility`（`0x26`）变更（见 09 章「变更可见性」）。

**扩展区（L2，规范性）**：`file_name` 之后为扩展区，编码为 TLV 列表
（`tag u16 | len u16 | bytes`，小端）。当前定义：

| tag | 名称 | 内容 |
|-----|------|------|
| `1` | `folder_path` | UTF-8 文件夹路径（不含文件名；根为空串，可不写该 tag） |

- 旧接收方不解析扩展区，按「扩展区」规则忽略其余字节 —— 旧端上传的素材**必须**
  落在根目录，且**不得**因缺少该字段而失败。
- 新接收方**必须**跳过未知 tag；TLV 头不足 4 字节或声明长度越界时以
  `SERIALIZATION_ERROR` 拒绝，**不得**猜测路径。
- 路径合法性规则见 09 章「素材路径与文件夹」。

### upload_accept（`0x04`）

**定长区（32 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | Server 生成的会话 ID |
| 8 | 4 | chunk_count | u32 | 总块数 = `ceil(size / chunk_size)` |
| 12 | 4 | window | u32 | 滑动窗口大小（**在途 symbol 上限**），由 Server 下发；**Client 不得擅自修改**；**规范默认 8192**（见 11 章） |
| 16 | 4 | connection_window | u32 | **连接级**在途 **symbol** 上限；由 Server 下发；**Client 不得擅自修改**；**规范默认 16384**（见 11 章） |
| 20 | 4 | chunk_size | u32 | 协商确定的**逻辑块**大小（`symbol_size` 的整数倍，`1 ≤ S ≤ 64`） |
| 24 | 2 | udp_port | u16 | 数据面 UDP 端口；Client **必须**以该端口作为数据面目的端口 |
| 26 | 2 | tcp_port | u16 | **数据面** TCP 通道端口；**`0` 表示数据层是 UDP**（见 07 章「数据层模式」）。**不是**控制面端口 |
| 28 | 1 | file_exists | bool | 秒传标志：当前设备有引用权且既有内容校验通过时为 `1`（见 09、10 章） |
| 29 | 1 | security_level | enum8 | 本会话选定的安全等级（`1`/`2`/`3`，见 20 章） |
| 30 | 1 | security_suite | enum8 | lv3 套件：`0` = 无（lv1/lv2），`1` = AES-256-GCM，`2` = ChaCha20-Poly1305 |
| 31 | 1 | reserved | u8 | 保留 |

**变长区（顺序固定）**

1. `file_hash`：`hash32`。回显请求中的文件哈希，Client 据此关联 `session_id` 与文件。

### download_start（`0x05`）

**定长区（28 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 可为 0；由 Server 生成并在 `download_accept` 中回填 |
| 8 | 8 | size | u64 | 文件大小（字节）；**必须**满足 09 章的「文件大小上限」 |
| 16 | 4 | chunk_size | u32 | 期望的**逻辑块**大小（`symbol_size` 的整数倍，`1 ≤ S ≤ 64`） |
| 20 | 1 | flags | u8 | bit0 = `session_id` 有效；bit1-7 保留 |
| 21 | 7 | reserved | — | 保留 |

**变长区（顺序固定）**

1. `file_hash`：`hash32`。要下载的文件的 Blake3 摘要。
2. `file_name`：`str`。文件名（UTF-8）。

### download_accept（`0x06`）

**定长区（32 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | Server 生成的会话 ID |
| 8 | 4 | chunk_count | u32 | 总块数 = `ceil(size / chunk_size)` |
| 12 | 4 | window | u32 | 滑动窗口大小（**在途 symbol 上限**），由 Server 下发；**Client 不得擅自修改**；**规范默认 8192**（见 11 章） |
| 16 | 4 | connection_window | u32 | **连接级**在途 **symbol** 上限；由 Server 下发；**Client 不得擅自修改**；**规范默认 16384**（见 11 章） |
| 20 | 4 | chunk_size | u32 | 协商确定的**逻辑块**大小；Client **必须**用它核算 `chunk_count` |
| 24 | 2 | udp_port | u16 | 数据面 UDP 端口；Server 向该端口推送 chunk，Client **必须**以它作为数据面端口 |
| 26 | 2 | tcp_port | u16 | **数据面** TCP 通道端口；**`0` 表示数据层是 UDP**（见 07 章「数据层模式」）。**不是**控制面端口 |
| 28 | 1 | file_exists | bool | 秒传标志；下载方向**必须**为 0（假） |
| 29 | 1 | security_level | enum8 | 本会话选定的安全等级（`1`/`2`/`3`，见 20 章） |
| 30 | 1 | security_suite | enum8 | lv3 套件：`0` = 无（lv1/lv2），`1` = AES-256-GCM，`2` = ChaCha20-Poly1305 |
| 31 | 1 | reserved | u8 | 保留 |

**变长区（顺序固定）**

1. `file_hash`：`hash32`。回显请求中的文件哈希。

**与 `upload_accept` 的字段对称性（规范性）**：`upload_accept` 与 `download_accept` **必须**携带
同构的字段集合 —— `file_hash` / `session_id` / `chunk_count` / `window` /
`connection_window` / `udp_port` / `tcp_port` / `chunk_size` / `file_exists` /
`security_level` / `security_suite`；下载方向的 `file_exists` **必须**为 0。
数据面端口与 `chunk_size` **必须**出现在两个 accept 消息中：
缺端口则数据通路无法建立（Server 不得向未知端口发送 UDP，见 20 章），
缺 `chunk_size` 则接收方无法核算 `chunk_count = ceil(size / chunk_size)`。

### missing_chunks（`0x07`）

**定长区（24 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 1 | mode | enum8 | `0` = report，`1` = request |
| 9 | 1 | flags | u8 | bit0 = `missing_count` 有效；bit1 = 启动全量复核；bit2–3 = 修复代号（0/1/2，见 08、12 章）；bit4–5 保留；bit6 = 定点重读；bit7 = 发送方顺序流已走完（`mode=request` 时） |
| 10 | 2 | reserved | u16 | 保留 |
| 12 | 4 | missing_count | u32 | 位图中**尚未收到**的 **symbol 总数**（精确值）；`flags.bit0 = 0` 时**必须**为 0 |
| 16 | 4 | chunk_count | u32 | `chunks` 中的**完全缺失块**条目数 |
| 20 | 4 | partial_count | u32 | `partial[]` 中的**部分缺失块**条目数 |

**变长区（顺序固定）**

1. `chunks`：`chunk_list`，条目**必须**按 `chunk_id` 升序；单条**不得超过 4096 条**（见 18 章）。
2. `partial[]`：`partial_count` 条记录，每条 **12 字节**：

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 4 | chunk_id | u32 | 部分缺失的逻辑块 |
| 4 | 8 | received_mask | u64 | 块内**已收到** symbol 掩码：bit `i` = 1 表示第 `i` 个 symbol **已收到**（与块内位图同语义） |

`partial_count` **不得**超过 **1024**；`chunk_count` 与 `partial_count` 只统计
**本条报告**的条目，两者之和**不得**超过该会话当前未完成的块数。
缺失列表**可以**分批：未列入本条的块在后续报告中继续上报（见 18 章）。

**两级缺失语义（规范性）**：缺失以 **symbol** 为单位记账，以 **chunk** 为单位上报：

- `chunks`：**一个 symbol 都没收到**的块（完全缺失）；这些块按 `chunk_count` 列出。
- `partial[]`：**收到了至少一个、但未收全**的块；`received_mask` 精确指出收到了哪些 symbol
  （发送方取补集得到缺失）。

**掩码语义统一（规范性）**：块内位图、`partial[].received_mask` 与 chunk 完成判定
**使用同一语义** —— **bit `i` = 1 表示第 `i` 个 symbol 已收到**。

- 发送方**必须**按下式求缺失：`missing = full_mask ^ received_mask`，
  其中 `full_mask = (1 << S_chunk) − 1`；
  `S_chunk` 为该块的 symbol 数，末块由
  `ceil((size − chunk_id × chunk_size) / symbol_size)` 推出。
- `received_mask` **必须**非零，且**不得**等于 `full_mask`
  （等于 `full_mask` 时应作为已完成块，不进入 `partial[]`）。
- bit `i ≥ S_chunk` **必须**为 0；越界即按 `SERIALIZATION_ERROR` 丢弃该帧。
- `missing_count`：二者合计的**缺失 symbol 精确总数** =
  `Σ(完全缺失块的 S_chunk) + Σ(S_chunk − popcount(partial[].received_mask))`。
  其中 `S_chunk` **必须**取该块**实际**的 symbol 数：非末块 = `S`（= `chunk_size / symbol_size`），
  末块 = `ceil((size − chunk_id × chunk_size) / symbol_size)`（见上）。
  **不得**对末块套用满块 `S`，否则短末块（如 1 字节文件）会被高估。
  发送方据此推算对端已收数与在途量（见 11 章），因此该值**不得**是估计值。

**`chunks` / `partial[]` 的语义（规范性）**：二者恒为「**发布方自己尚未收到的部分**」，
而不是「我已有的部分」。

- `chunks`：**一个 symbol 都没收到**的完全缺失块。
- `partial[]`：**收到了一部分、尚未收全**的块；`received_mask` 指出收到了哪些 symbol。
- 上传方向 Server→Client：Server 报告「我还缺这些 symbol」，Client 收到后**重传**。
- 下载方向 Client→Server：Client 报告「我还缺这些 symbol」，Server 收到后**重传**。

两种方向下语义一致：**接收方报告缺失，发送方补发**。

| mode | 语义 | 载荷 | 收到方的处理 |
|------|------|------|--------------|
| `report` | **发布方**报告自己尚未收到的 symbol | `chunks` 与 `partial[]` | 按两级列表重传；两者皆空 **且未置复核轮标志**时表示「我这边没有缺失，可继续推进」；置复核轮标志时表示「全部块」（见下） |
| `request` | 发送方索要对端的缺失列表 | `chunks` 与 `partial[]` **必须**为空 | 按 `flags.bit7` 区分语义（见下） |

**`request` 的两种语义（规范性）**：`flags.bit7`（`stream_complete`）区分二者，
接收方**必须**区分处理：

| `flags.bit7` | 语义 | 收到方的处理 |
|--------------|------|--------------|
| `0` | **索要**：发送方在等信用 / 索要缺失清单 | **必须**出具一份 `mode=report`（受静默期约束，见 11 章「传输阶段」） |
| `1` | **阶段切换**：发送方顺序流已走完 | **必须**进入对帐阶段（见 11 章「传输阶段」），并出具一份 `mode=report`（受静默期约束） |

- 该标志**仅**在 `mode = request` 时有意义；`mode = report` 时**必须**为 0。
- 「索要」在**初次发送阶段**同样**必须**得到应答：初次阶段因丢失而窗口打满时，
  发送方会发「索要」，接收方若不应答，发送方永远等不到缺失信息、
  窗口永远开不了 —— **死锁**。
- 接收方**不得**在未收到 `mode=request` 时主动下发 `mode=report`
  （见 11 章「裁决的一问一答」）。

**按会话方向展开**（`direction` 见 09 章）：

| direction | `mode=report` 的发布方 | 载荷含义 | 收到方的处理 |
|-----------|------------------------|----------|--------------|
| `upload` | **Server**（接收方） | Server 尚未收到的 symbol | Client 重传这些 symbol |
| `download` | **Client**（接收方） | Client 尚未收到的 symbol | Server 重传这些 symbol |
| `peer` | **receiver_device_id**（接收方） | 接收方尚未收到的 symbol | `sender_device_id` 重传这些 symbol（经 Server 中继控制消息） |

发送方（上传方向 Client / 下载方向 Server / peer 方向的 `sender_device_id`）
**不得**发布 `mode=report`。
发送方要了解对端的缺失情况，**必须**使用 `mode=request` 索要。
发送方顺序流走完时**必须**发布 `mode=request` 且置 `flags.bit7` = 1，
该消息是**初次发送阶段 → 对帐阶段**的切换信号（见 11 章「传输阶段」）。

**`missing_count` 的取值（规范性）**：`missing_count` **必须**是位图中**尚未收到**的
**symbol 精确总数**（**不是** `chunks` 的条数，也**不是** `partial_count`）。
发送方据此推算对端已收数与在途量（见 11 章），因此该值**不得**是估计值或近似值。
`mode=request` 时**必须**为 0。

**复核轮标志 `flags.bit1`（规范性）**：`flags.bit1` = 1 表示本条裁决是**复核轮**
的启动裁决（见 12 章「复核轮」）。每条 report 都携带当前代号；
bit1 置位时必须为代号 2。其后同轮普通裁决只带代号、不再置 bit1。
request 不声明代号（bit2–3 必须为 0）。恢复时先同步代号的规则见 13 章。

- 该标志**仅**在 `mode = report` 时有意义；`mode = request` 时**必须**为 0。
- 复核轮中，接收方**必须**已清空位图，**必须**要求发送方**全量重发**：
  - `chunks` 与 `partial[]` **必须**为空（含义为「全部块」，而非「没有缺失」）；
  - `missing_count` **必须**等于该会话的 `symbol_count`（`flags.bit0` **必须**为 1）。
- 发送方收到该标志时**必须**按 12 章「复核轮」执行：
  重新打开源文件、从 `chunk_id` = 0 起全量重发，并重置顺序流与在途量基线。
- 发送方**必须**对同一会话**最多响应一次**复核轮
  （接收方的发起次数上限见 12 章「上限」；该上限按会话计，**不随连接重建而重置**）。

**定点重读标志 `flags.bit6`（规范性）**：`flags.bit6` = 1 表示接收方在**停滞升级**时要求
发送方对 `chunks` 与 `partial[]` 涉及的 symbol **重新读取源文件**后重发
（见 12 章「停滞检测与升级」）。

- 该标志**仅**在 `mode = report` 时有意义；`mode = request` 时**必须**为 0。
- 发送方收到置位本条时**必须**重新打开源文件并读取对应 symbol 区间，
  **不得**复用页缓存或内存缓冲中的旧副本，然后重发这些 symbol。
- 每会话的定点重读**至多一次**（计数与位图一同持久化，见 12 章）。
- 定点重读与摘要对帐、复核轮是**相互独立**的机制，各有各的次数上限。

**裁决与窗口推进（规范性）**：窗口推进由**信用**完成 —— 接收方按 11 章
「窗口推进信用」在收到新块时下发 `window_update`；`missing_chunks`（`mode=report`）
携带的 `missing_count` 同样构成一次信用。发送方以两者中**最新**的计数推进窗口。
缺失列表为空时**不承担**周期性推进职责；活性由 11 章的 **1000 ms** 索要机制保证。

> **为什么需要 `request`**：上传方向的发送方（Client）无法自行表达「我还缺什么」——
> 它并不缺任何块。`request` 是它向接收方（Server）索要缺失裁决的唯一途径，
> 也是 11 章兜底索要机制与 12 章看门狗的载体。

**空列表的两种含义（规范性）**：`chunks` 与 `partial[]` 皆为空时，其含义由**复核轮标志**区分：

| 复核轮标志 | 含义 | 发送方动作 |
|-----------|------|-----------|
| `flags.bit1` = 0 | 本会话**没有缺失 symbol** | 继续推进新数据 |
| `flags.bit1` = 1 | **复核轮**：全部块都需要重发 | 按 12 章「复核轮」全量重读重发 |

**裁决的触发（规范性）**：接收方**不得**在未收到 `mode=request` 时主动下发
`mode=report`。裁决只在收到 `mode=request` 时出具，一份 request 换一份裁决
（见 11 章「裁决的一问一答」）。
「立即裁决（推荐性）」已**取消**：周期或立即下发会让发送方把同一批 symbol
反复排进重传队列，线路字节成倍放大（实测 50 ms 周期下放大率达 42x）。

### window_update（`0x1C`）

**定长区（16 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 1 | generation | u8 | 修复代号；取值对应 DATA 的 `flags.bit4–5`（0 初传、1 摘要对帐定点修复、2 全量复核） |
| 9 | 4 | received_symbols | u32 | 本代内**已收到**的不重复 **symbol 数**；在当前代号内**单调不减** |
| 13 | 2 | max_ok_payload | u16 | 最近成功收到的**最大载荷长度** `L`（字节）；`0` = 未知。供发送方选择 `K`（见 11 章） |
| 15 | 1 | reserved | — | 保留 |

无变长区。

**语义（规范性）**：`received_symbols` 是接收位图在**当前代号**下的精确 symbol 计数，
与 `missing_chunks.missing_count` 满足
`received_symbols + missing_count = symbol_count`，其中
`symbol_count = ceil(size / symbol_size)`。发送方以最近收到的 `received_symbols`
（`window_update`）或由 `missing_count` 推出的 `symbol_count − missing_count`
（`missing_chunks`）更新已收 symbol 数 `R`；两者表达同一事实，
在任一代号内取值**必须**一致。

**代号（规范性）**：`generation` 与 DATA 的修复代号同域。接收方清零位图并切换代号后，
`received_symbols` **必须**从该代号的新基线重新计数；发送方**必须**忽略所有
`generation` 与其当前代号不符的 `window_update`，按 12 章「数据修复代号」处理。

**为何需要独立消息（说明）**：`missing_chunks` 同时承担「推进窗口」与「指认丢块」两职，
把两者的触发条件绑在一起 —— 缺失列表为空时也要按裁决节奏下发，
且吞吐被固定的墙钟周期封顶。
把窗口推进拆成一条只带计数的轻量消息后，信用可以按**收到的数据量**事件驱动地下发，
发射频率随吞吐增长，与固定墙钟周期解耦（见 11 章「窗口推进信用」）。

### resume_session（`0x08`）

**定长区（20 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 4 | next_chunk_id | u32 | 恢复提示（**仅接收方提供**）；`flags.bit0 = 0` 时**必须**为 0 |
| 12 | 4 | missing_count | u32 | 恢复提示（**仅接收方提供**）：缺失 **symbol 总数**（精确值）；`flags.bit1 = 0` 时**必须**为 0 |
| 16 | 1 | flags | u8 | bit0 = `next_chunk_id` 有效，bit1 = `missing_count` 有效；bit2-7 保留 |
| 17 | 3 | reserved | — | 保留 |

**恢复提示的方向规则（规范性）**：`resume_session` **恒由 Client 发起**。
Client 是会话对端，Server 不主动发起恢复。

| direction | Client 的身份 | 恢复提示 |
|-----------|---------------|---------|
| `upload` | **发送方** | `next_chunk_id` 与 `missing_count` **必须**未携带（Server 用自己的位图计算） |
| `download` | **接收方** | `next_chunk_id` 与 `missing_count` **必须**携带（Server 没有 Client 的位图） |

> `resume_session` 用于**显式暂停后的恢复**（同一连接内）；
> 断线重连的恢复走 `login` 的恢复列表（见 13 章）。

### resume_ack（`0x09`）

**定长区（28 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 1 | result | enum8 | `0` = fail，`1` = success |
| 9 | 3 | reserved | — | 保留 |
| 12 | 4 | next_chunk_id | u32 | **续传顺序起点**：**接收方**位图中**第一个尚未收全的 chunk_id**；位图已全真时为 `chunk_count` |
| 16 | 4 | missing_count | u32 | **接收方**位图中尚未收到的 **symbol 总数**（精确值） |
| 20 | 2 | udp_port | u16 | 数据面 UDP 端口；会话重建后端口可能变化，**Client 必须使用回执中的端口** |
| 22 | 2 | tcp_port | u16 | 数据面 TCP 端口；`0` 表示数据层是 UDP（见 07 章「数据层模式」） |
| 24 | 4 | connection_window | u32 | **连接级**在途 **symbol** 上限；由 Server 下发（见 11 章） |

**变长区（顺序固定）**

1. `code`：`str`。失败时的机器可判定错误码（见 19 章）；成功时**必须**为空串。
   取值包括 `SESSION_NOT_FOUND`、`SESSION_ABORTED`、`INVALID_STATE`。

**`next_chunk_id` 的定义（规范性）**：**接收方**位图中**第一个尚未收到**的 `chunk_id`。

本协议显式支持乱序写与随机访问，位图可能出现「空洞」——即存在低于最大已收 id 的缺失块。
若以 `max_received_id + 1` 作为续传起点，**空洞块将永远不会被重传**，
文件级 Blake3 校验必然失配。因此续传起点**必须**是**第一个缺失块**。
空洞块的精确集合以 `missing_chunks`（`mode=report`）裁决为准，
两者互补：前者决定顺序发送流从哪里继续，后者决定哪些块需要补发。

### progress_update（`0x0A`）

**定长区（24 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 8 | received | u64 | 已接收的 **symbol 数量**（不是字节数） |
| 16 | 8 | total | u64 | 本会话的 `symbol_count` |

**发布方（规范性）**：`progress_update` 由**接收方**发布 ——
上传方向是 Server，下载方向是 Client，peer 方向是 `receiver_device_id`。
原因：`received` 表达的是**本端已接收**的 symbol 数，只有持有位图的接收方才知道该值；
发送方需要它来估算链路丢包率并驱动 AIMD（见 11 章）。

- 周期：接收方约每 **500ms** 发布一次。

`progress_update` 与 `missing_chunks` 是**两种不同的消息**，不得混淆：

| 消息 | 触发 | 作用 | 方向 |
|------|------|------|------|
| `missing_chunks`（`mode=report`） | **按需**（收到 `mode=request`） | 缺失裁决，驱动补发 | 接收方 → 发送方 |
| `progress_update` | 周期（500ms） | 进度统计，供 AIMD 估算丢包率 | 接收方 → 发送方 |

### udp_ready（`0x0B`）

**定长区（12 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 2 | udp_port | u16 | 本次 PROBE 确认的 Server 端口，必须匹配当前待探测的端口；不得以就绪消息改写端口（见 14 章） |
| 10 | 2 | reserved | u16 | 保留 |

### upload_complete（`0x0C`）

**定长区（12 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 1 | result | enum8 | `0` = fail，`1` = success |
| 9 | 1 | flags | u8 | bit0 = `file_hash` 有效；bit1-7 保留 |
| 10 | 2 | reserved | u16 | 保留 |

**变长区（顺序固定）**

1. `code`：`str`。失败时的错误码（见 19 章）；成功时**必须**为空串。
2. `file_hash`：`hash32`，**仅当** `flags.bit0 = 1` 时存在。
3. `asset_id`：`str`。Server 为本次素材分配的记录 ID，用于后续 `asset_recall`；
   未建立记录时**必须**为空串。

### download_complete（`0x0D`）

**定长区（12 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 1 | result | enum8 | `0` = fail，`1` = success |
| 9 | 1 | flags | u8 | bit0 = `file_hash` 有效；bit1-7 保留 |
| 10 | 2 | reserved | u16 | 保留 |

**变长区（顺序固定）**

1. `code`：`str`。失败时的错误码（见 19 章）；成功时**必须**为空串。
2. `file_hash`：`hash32`，**仅当** `flags.bit0 = 1` 时存在。

**完成消息由接收方发布（规范性）**：

- 上传方向接收方是 Server → Server 发布 `upload_complete`；
- 下载方向接收方是 Client → Client 发布 `download_complete`。

原因：只有接收方持有位图与临时文件，能完成「校验 hash → 原子重命名」，
也只有接收方能判定完成与否。发送方通过收到该消息得知会话已提交。

### complete_ack（`0x1B`）

**定长区（8 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 已持久化最终结果的会话 |

无变长区。上传由 Client 应答 `upload_complete`，下载由 Server 应答
`download_complete`；peer 由**发送方**应答 `peer_complete`（经 Server 中继）。
只确认结果已记录，不表示传输成功；重发与清理规则见 13 章。

### peer_start（`0x1D`）

**定长区（36 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 可为 0；由 Server 生成并在 `peer_accept`/`peer_relay_plan` 中回填 |
| 8 | 8 | size | u64 | 文件大小 |
| 16 | 8 | mtime | u64 | 文件修改时间 |
| 24 | 4 | chunk_size | u32 | 期望的逻辑块大小（`symbol_size` 的整数倍，`1 ≤ S ≤ 64`） |
| 28 | 1 | mode | enum8 | `peer_mode`：`0` = push，`1` = pull |
| 29 | 1 | transport_pref | enum8 | `transport_pref`：`0` = auto，`1` = direct，`2` = relay |
| 30 | 2 | udp_port | u16 | 发起方数据面 UDP 端口；`0` = 稍后声明 |
| 32 | 2 | tcp_port | u16 | 发起方数据面 TCP 端口；`0` = 不支持 |
| 34 | 2 | reserved | u16 | 保留 |

**变长区（顺序固定）**

1. `target_device_id`：`str`。对端设备。
2. `file_hash`：`hash32`。
3. `file_name`：`str`。

**发布方（规范性）**：恒由 **Client** 发布；Server 校验 share grant 与对端在线状态。
同一 `(sender_device_id, receiver_device_id, file_hash)` 的活跃传输**必须**复用。

### peer_offer（`0x1E`）

**定长区（64 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | Server 生成的会话 ID |
| 8 | 8 | size | u64 | 文件大小 |
| 16 | 8 | mtime | u64 | 文件修改时间 |
| 24 | 4 | chunk_count | u32 | 总块数 = `ceil(size / chunk_size)` |
| 28 | 4 | window | u32 | 会话级在途 **symbol** 上限 |
| 32 | 4 | connection_window | u32 | 连接级在途 **symbol** 上限 |
| 36 | 4 | chunk_size | u32 | 逻辑块大小 |
| 40 | 16 | transfer_token | token16 | 会话秘密：lv1 直接作为 PROBE token；lv2/lv3 作为 PROBE/数据密钥的派生根（见 07、20 章） |
| 56 | 1 | transport | enum8 | `0` = direct；`1` = relay_r2（S 转发） |
| 57 | 1 | role | enum8 | **接收方**在本会话中的角色：`0` = sender，`1` = receiver |
| 58 | 1 | security_level | enum8 | 本会话选定的安全等级（`1`/`2`/`3`） |
| 59 | 1 | security_suite | enum8 | lv3 套件：`0` = 无，`1` = AES-256-GCM，`2` = ChaCha20-Poly1305 |
| 60 | 4 | reserved | u32 | 保留 |

**变长区（顺序固定）**

1. `sender_device_id`：`str`。
2. `receiver_device_id`：`str`。
3. `file_hash`：`hash32`。
4. `file_name`：`str`。

**发布方（规范性）**：恒由 **Server** 发布给**未发起**的那一端。
接收方必须显式接受或拒绝（`peer_response`）。

### peer_response（`0x1F`）

**定长区（16 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 对应 `peer_offer` 的会话 |
| 8 | 1 | result | enum8 | `0` = fail（拒绝），`1` = success（接受） |
| 9 | 1 | reserved | u8 | 保留 |
| 10 | 2 | udp_port | u16 | 本端数据面 UDP 端口（接受时有效） |
| 12 | 2 | tcp_port | u16 | 本端数据面 TCP **监听**端口（peer 直连时由**接收方**监听）；`0` = 本端不提供 TCP 端点 |
| 14 | 2 | reserved | u16 | 保留 |

**变长区（顺序固定）**

1. `code`：`str`。拒绝原因（`PEER_DECLINED` / `ACL_DENY` / `STORAGE_FULL` 等）；
   接受时**必须**为空串。

**约定（规范性）**：接受方**必须**在发送本条**之前**打开数据面 socket，
并填入其端口；S 将据此组成端点。

### peer_accept（`0x20`）

**定长区（96 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 8 | size | u64 | 文件大小 |
| 16 | 8 | mtime | u64 | 文件修改时间 |
| 24 | 4 | chunk_count | u32 | 总块数 |
| 28 | 4 | window | u32 | 会话级在途 **symbol** 上限 |
| 32 | 4 | connection_window | u32 | 连接级在途 **symbol** 上限 |
| 36 | 4 | chunk_size | u32 | 逻辑块大小 |
| 40 | 16 | transfer_token | token16 | 会话秘密：lv1 直接作为 PROBE token；lv2/lv3 作为 PROBE/数据密钥的派生根 |
| 56 | 1 | transport | enum8 | `0` = direct；`1` = relay_r2（S 转发） |
| 57 | 1 | role | enum8 | 本端角色：`0` = sender，`1` = receiver |
| 58 | 1 | peer_addr_family | u8 | `4` / `6`；`0` = 未知（relay 时可为 0） |
| 59 | 1 | security_level | enum8 | 本会话选定的安全等级（`1`/`2`/`3`） |
| 60 | 2 | peer_udp_port | u16 | 对端数据面 UDP 端口 |
| 62 | 2 | peer_tcp_port | u16 | 本会话 peer 直连的 TCP 数据面端口（**接收方**的监听端口）；`0` = 本会话走 UDP |
| 64 | 16 | peer_addr | bytes | 对端数据面地址（IPv4 用前 4 字节，其余 0） |
| 80 | 1 | security_suite | enum8 | lv3 套件：`0` = 无，`1` = AES-256-GCM，`2` = ChaCha20-Poly1305 |
| 81 | 7 | reserved | — | 保留 |
| 88 | 8 | reserved | u64 | 保留 |

**变长区（顺序固定）**

1. `file_hash`：`hash32`。
2. `file_name`：`str`。
3. `peer_device_id`：`str`。对端 `device_id`。

**发布方（规范性）**：恒由 **Server** 发布给**双方**；双方各自收到 `role` 不同的同一布局。
Server **必须**校验端点来源（见 07 章）。
本消息**也用于恢复**：成功 `login` 后，Server **必须**对每个恢复的 peer 会话重发本条，
携带最新端点、`transfer_token` 与已选定的 `security_level` / `security_suite`（见 13 章）。
**安全等级在会话生命周期内不可变**；恢复时**必须**与首次 `peer_accept` 一致，否则会话失败。

**端点的含义（规范性）**：

- `transport = direct`：`peer_addr` / `peer_udp_port` / `peer_tcp_port` 是**对端设备**的数据端点。
- `transport = relay_r2`：它们是 **Server 的中转端点**（见 07 章）；
  发送方把数据发给它，接收方只接受来自它的数据。
- `peer_addr_family = 0` 时端点未知；`transport = relay_r2` 时**不得**为 0。
- `peer_tcp_port` 的方向与 C↔S **相反**：peer 直连是**接收方监听、发送方连接**
  （见 07 章「绑定帧（FLAG_BIND）」），因此该字段对**双方**都是**接收方**的
  监听端口；`0` 表示本会话的 peer 直连走 UDP 数据面。
  Server **必须**在 Server 是 TCP 数据面模式、接收方上报了非 0 的
  `peer_response.tcp_port`、且路径为 `direct` 时下发非 0 值。

### peer_relay_plan（`0x21`）

**定长区（48 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | transfer_id | u64 | Server 生成的传输关联 id |
| 8 | 8 | upload_session_id | u64 | C1→S 的上传会话 |
| 16 | 8 | download_session_id | u64 | S→C2 的下载会话 |
| 24 | 8 | size | u64 | 文件大小 |
| 32 | 4 | chunk_size | u32 | 逻辑块大小 |
| 36 | 4 | reserved | u32 | 保留 |
| 40 | 8 | reserved | u64 | 保留 |

**变长区（顺序固定）**

1. `file_hash`：`hash32`。
2. `sender_device_id`：`str`。
3. `receiver_device_id`：`str`。
4. `file_name`：`str`。

**发布方（规范性）**：恒由 **Server** 发布给双方。
本条只做**关联**；随后 Server **必须**分别下发标准的 `upload_accept`（给发送方）与
`download_accept`（给接收方），端口/窗口等参数以标准 accept 为准。
R1 不建立 `direction = peer` 的数据面；它是两段既有会话。

### peer_complete（`0x22`）

**定长区（12 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 1 | result | enum8 | `0` = fail，`1` = success |
| 9 | 1 | flags | u8 | bit0 = `file_hash` 有效；bit1-7 保留 |
| 10 | 2 | reserved | u16 | 保留 |

**变长区（顺序固定）**

1. `code`：`str`。失败时的错误码；成功时为空串。
2. `file_hash`：`hash32`，**仅当** `flags.bit0 = 1` 时存在。

**发布方（规范性）**：恒由**接收方**发布，经 Server 中继给发送方。
发送方持久化结果后回 `complete_ack`（同样经 Server 中继）。

**peer 控制中继（规范性）**：`direction = peer` 的会话，其控制消息由 Server 在
两条控制连接之间转发：

- 接收方 → 发送方：`missing_chunks`（`mode=report`）、`window_update`、
  `progress_update`、`peer_complete`、`reconcile_request`；
- 发送方 → 接收方：`missing_chunks`（`mode=request`）、`reconcile_response`、
  `complete_ack`；
- 双方：`session_pause`、`session_abort`（发布方权限见 10 章；Server 可终止）。

Server **必须**校验消息的发布方确实是该会话的对应角色；越权**必须**按 `ACL_DENY`
丢弃该消息并审计，且**必须**向**发布方**回 `session_abort`
（`reason` = `ACL_DENY`）—— 否则发布方不会知道自己的行为不被接受，
只会反复重发同一条越权消息。
**不得**建立 C↔C 的控制连接。

### peer_transport_switch（`0x23`）

**定长区（36 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 1 | transport | enum8 | 切换后的模式：`0` = direct，`1` = relay_r2 |
| 9 | 1 | reason | enum8 | `switch_reason` |
| 10 | 1 | peer_addr_family | u8 | `4` / `6`；`0` = 未知 |
| 11 | 1 | reserved | u8 | 保留 |
| 12 | 2 | peer_udp_port | u16 | 新数据面 UDP 端点（对端或 S 中转） |
| 14 | 2 | peer_tcp_port | u16 | 新数据面 TCP 端点；`0` = 不支持 |
| 16 | 16 | peer_addr | bytes | 新端点地址（IPv4 用前 4 字节） |
| 32 | 4 | reserved | u32 | 保留 |

无变长区。

**语义（规范性）**：

- 恒由 **Server** 发布给**双方**；切换**不改变** `session_id`、`sender_device_id`、
  `receiver_device_id`、`generation` 或会话状态。
- 收到后双方**必须**：
  1. 停用旧端点（发送方改用新端点；接收方按 13 章「停用旧端点的机制」处理旧端点数据报）；
  2. 清空在途量估计并按对端最新裁决重建信用基线；
  3. **保留**接收方位图与临时文件，从**第一个缺失 symbol** 继续；
  4. 按新端点重新绑定：direct 时重新 peer PROBE；relay_r2 时以 S 中转端点为对端。
- **direct → relay_r2**：`reason` 为 `direct_unreachable` / `direct_stalled` / `policy`；
  Server **必须**先确认中转端点与容量可用，否则**不得**切换（可改走 R1 或终止）。
- **relay_r2 → direct**：`reason` = `direct_recovered`；Server **必须**先确认直连可用
  （探测成功）再切换；切换**应当**加迟滞，避免抖动。
- 任一方未在超时内完成重绑定，Server **必须**以 `session_abort`
  （`reason` = `PEER_RELAY_UNAVAILABLE` 或 `TIMEOUT_NO_ACTIVITY`）终止。

### device_list（`0x24`）

**定长区（4 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 1 | flags | u8 | bit0 = 只列在线设备 |
| 1 | 3 | reserved | 3×u8 | 保留 |

无变长区。

**语义（规范性）**：

- 恒由 **Client** 发布；查询 Server 侧的设备清单。
- 这是**只读**查询：**不创建**任何传输会话（与 `material_list` 同性质）。
- 用途是「同事雷达」：Client 由此得知有哪些设备可作 C↔C peer 对端。
- `flags` 的 bit0 置位时，Server **只**返回在线设备。

### device_list_ack（`0x25`）

**变长区（顺序固定）**

1. `count`（u32，4 字节）：设备记录数。
2. `devices[]`：`count` 条设备记录记录（格式见「设备记录」）。

### 设备记录（设备清单用）

每条设备记录由**定长字段 + 自描述变长字段**组成，顺序固定：

1. `device_id`（`str`：u16 长度 + UTF-8 字节，不含 NUL）。
2. `name`（`str`：u16 长度 + UTF-8 字节，不含 NUL）：设备**显示名**；
   空串表示**未提供**（语义见「login」的「显示名 `name`（规范性）」）。
3. `flags`（u8，1 字节）：bit0 = **设备在线**；bit1-7 保留。
4. `connections`（u32，4 字节）：该设备的当前连接数。
5. `last_seen`（u64，8 字节）：最近出现时刻（UTC 秒）。

**语义（规范性）**：

- 恒由 **Server** 发布，作为 `device_list` 的应答。
- Server **只**返回设备标识、**显示名**、在线状态、连接数与最近出现时刻；
  **不得**返回控制连接地址、数据面端点、令牌或素材记录。
- `name` 是**展示属性**：接收方**不得**用它做身份判定，
  **应当**在空串时回落到 `device_id` 展示。
- 清单是**快照**：不订阅变化；Client 需要刷新时重新查询。

**兼容性（规范性）**：`name` 位于记录**中部**（`device_id` 与 `flags` 之间），
是**线格式变更**：按旧版解码的接收方会把 `name` 的长度字节读作 `flags`。
因此本字段要求**两端同步升级**（见 08 章「版本比较规则」、
26 章「修订记录」）。

### session_pause（`0x0E`）

**定长区（8 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |

**语义（规范性）**：暂停会话，双方停止发送数据面数据包，
会话转入 `PAUSED` 状态；位图与临时文件全部保留。

- **无独立 ack**：`session_pause` 本身即状态转移消息，
  对端转入 `PAUSED` 后**必须**停止发送数据面数据包；
  恢复见 10 章「暂停与恢复」。
- **不表示「切换」**：重复发布是幂等的（已处于 `PAUSED` 时不再产生状态变化）。
  恢复一律通过 `resume_session` / `resume_ack` 表达。
- 与 `session_abort` 的区别：暂停**可恢复**，中止**不可恢复**。
- 与 `resume_session` 的区别：`session_pause` 是**显式暂停**，
  `resume_session` 是**暂停后的恢复**；两者的恢复动作相同。

### session_abort（`0x0F`）

**定长区（12 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 2 | reserved | u16 | 保留 |
| 10 | 2 | reserved | u16 | 保留 |

**变长区（顺序固定）**

1. `reason`：`str`。机器可判定的错误码，取值见 19 章（如 `FILE_HASH_MISMATCH`）；
   **不得**填写自由文本。**必须**非空。
2. `detail`：`str`。可读补充说明，仅用于日志与 UI，不得被用于逻辑判断；无则为空串。

**错误码上线路（规范性）**：19 章定义的错误码**必须**通过本消息的 `reason` 字段上线路。
发送方与接收方**必须**按错误码做分支判断，不得解析自由文本。

`result` 字段（`success` / `fail`）用于「完成类」消息；
`code` 字段（19 章错误码）用于「结果可能成功也可能失败」的消息；
`reason` 字段（19 章错误码）用于「终止类」消息。
三者语义不重叠，实现**不得**混用。

### asset_recall（`0x10`）

**定长区（4 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 1 | flags | u8 | bit0 = `asset_id` 有效；bit1-7 保留 |
| 1 | 3 | reserved | — | 保留 |

**变长区（顺序固定）**

1. `file_hash`：`hash32`。要撤回的素材的 Blake3 摘要。
2. `asset_id`：`str`，**仅当** `flags.bit0 = 1` 时存在；
   素材记录 ID，为空时按 `file_hash` 定位。

资产撤回请求：Client 请求 Server 删除已接收的素材记录。
本消息不关联 session，可独立于传输会话使用。

**`asset_id` 语义**：Server 为每条已接收素材分配的**记录标识**，
由 Server 分配并在 `asset_recall_complete` 中回填
（新建素材时经 `upload_complete.asset_id` 交付）。
Client 可用 `file_hash` 单独定位，也可用 `asset_id` 精确定位到某一条记录。

**撤回语义**：删除的是 Server 侧的**素材记录**（索引条目及其引用），
不删除已被其他会话引用的物理文件；物理文件的回收策略由实现决定。

**幂等**：对同一 `file_hash` / `asset_id` 重复撤回**必须**是幂等的 ——
第二次撤回若记录已不存在，应回 `deleted = false` 且 `code` 为空串
（视作「已处于目标状态」），**不得**报错。

**权限**：Server **必须**校验发起方的 `device_id` 对该素材记录的所有权，
越权时回 `code = ACL_DENY`（见 19 章）。

### asset_recall_complete（`0x11`）

**定长区（4 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 1 | flags | u8 | bit0 = `asset_id` 有效，bit1 = `code` 有效，bit2 = `detail` 有效；bit3-7 保留 |
| 1 | 1 | deleted | bool | 是否已删除素材记录 |
| 2 | 2 | reserved | u16 | 保留 |

**变长区（顺序固定）**

1. `file_hash`：`hash32`。被撤回素材的 Blake3 摘要。
2. `asset_id`：`str`，**仅当** `flags.bit0 = 1` 时存在；未建立记录时为空串。
3. `code`：`str`，**仅当** `flags.bit1 = 1` 时存在；未删除时的机器可判定错误码
   （见 19 章）；成功删除时**必须**为空串。
4. `detail`：`str`，**仅当** `flags.bit2 = 1` 时存在；可读补充说明，仅用于日志与 UI。

资产撤回完成通知：Server 处理撤回后的回执。
`deleted` 表达成功与否，`code` 表达失败原因，**不再重复提供语义重叠的 `result` 字段**。

### asset_set_visibility（`0x26`）

**定长区（4 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 1 | flags | u8 | bit0 = `asset_id` 有效；bit1-7 保留 |
| 1 | 1 | visibility | enum8 | 目标可见性（见「可见性枚举」） |
| 2 | 2 | reserved | u16 | 保留 |

**变长区（顺序固定）**

1. `file_hash`：`hash32`。要变更的素材的 Blake3 摘要。
2. `asset_id`：`str`，**仅当** `flags.bit0 = 1` 时存在；为空时按 `file_hash` 定位。

变更归属方已有素材记录的可见性。

- **发布方恒为 Client**。
- **权限（规范性）**：Server **必须**校验发起方的 `device_id` 对该素材记录的所有权；
  越权、或对**预置素材记录**（`owner_device_id` 为空）发布，**必须**以
  `code = ACL_DENY` 拒绝；记录不存在**必须**以 `code = FILE_NOT_FOUND` 拒绝
  （见 21 章、19 章）。
- **目标值必须是 Server 已实现的可见性（规范性）**：Server **必须**拒绝它**尚未实现**
  的可见性值（当前实现只支持 `PRIVATE` 与 `SHARED`），回 `code = VISIBILITY_UNSUPPORTED`
  （见 19 章）；**不得**把未知值静默降级为 `PRIVATE` —— 那会让发起方误以为变更已生效。
- **不改变归属与撤回权**：`owner_device_id` **不得**变化；共享与私有都保留归属方撤回权。
- **不重分配 `seq` / `asset_id`**：`seq` 是增量水位与分页游标，变更可见性**不得**修改它，
  也**不得**改 `asset_id`。
- **幂等（规范性）**：目标值与现状相同**必须**回 `updated = true`，不写库、不报错。
- **对已建立会话与本地文件无影响**：会话引用的是内容 `file_hash`，不是清单条目；
  接收方**已经下载到本地**的副本**不受影响**（与 `asset_recall` 的既有约定一致）。
- **降为私有对非归属方的效果（规范性）**：该条目从共享清单中消失；
  非归属方后续 `download_start` **必须**以 `FILE_NOT_FOUND` 拒绝（见 19 章）。
- **不创建传输会话**：本消息与数据面无关。
- **能力协商（规范性）**：Client **不得**在未确认 Server 支持本消息前发送 `0x26`；
  不支持该消息的 Server 会按「未识别消息必须忽略」丢弃该帧且**不回执**，
  Client 将**无限等待**该回执。Client **必须**先检查 `login_ack.capabilities`
  的 bit0（见「能力位」）；未置位时**不得**发送，并**应当**向 UI 表达「服务端不支持」。

### asset_set_visibility_complete（`0x27`）

**定长区（4 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 1 | flags | u8 | bit0 = `asset_id` 有效，bit1 = `code` 有效，bit2 = `detail` 有效，bit3 = `visibility` 有效；bit4-7 保留 |
| 1 | 1 | updated | bool | 是否已处于目标状态（成功） |
| 2 | 1 | visibility | enum8 | 生效后的可见性，仅当 `flags.bit3 = 1` 时有效 |
| 3 | 1 | reserved | u8 | 保留 |

**变长区（顺序固定）**

1. `file_hash`：`hash32`。目标素材的 Blake3 摘要。
2. `asset_id`：`str`，**仅当** `flags.bit0 = 1` 时存在。
3. `code`：`str`，**仅当** `flags.bit1 = 1` 时存在；成功时**必须**为空串（见 19 章）。
4. `detail`：`str`，**仅当** `flags.bit2 = 1` 时存在；可读补充说明，仅用于日志与 UI。

可见性变更回执。

- **发布方恒为 Server**。
- `updated = true` 表示成功（含「已处于目标状态」的幂等情形）；此时**应当**回填
  `flags.bit3 = 1` 与生效后的 `visibility`，使 Client 无需再查询清单即可更新该行。
- 失败时 `updated = false`，`code` 给出机器可判定原因（`ACL_DENY` /
  `FILE_NOT_FOUND` / `VISIBILITY_UNSUPPORTED`），语义与 `asset_recall_complete` 一致。

### asset_thumbnail（`0x30`）

**定长区（4 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 2 | max_px | u16 | 期望缩略图长边像素；`0` 表示采用规范默认值 **256**；Server **必须**夹到 `[32, 512]` |
| 2 | 2 | reserved | — | 保留 |

**变长区（顺序固定）**

1. `file_hash`：`hash32`。目标素材的 Blake3 摘要；缩略图按内容寻址，同内容只需一张。

- **发布方恒为 Client**。
- **只读查询**：本消息**不创建**任何传输会话，也不改变素材记录、`seq` 或可见性。
- **按内容实测类型放行（规范性）**：Server **不得**按文件名后缀判断能否生成缩略图；
  只有实测类型为 `image` 的素材才生成。未探测出类型的素材视为不可生成。
- **幂等（规范性）**：同一 `file_hash` 与 `max_px` 的重复请求**不得**产生额外副作用；
  Server **可以**复用已生成的缩略图。
- **能力协商（规范性）**：Client **不得**在未确认 Server 支持本消息前发送 `0x30`；
  不支持该消息的 Server 会按「未识别消息必须忽略」丢弃该帧且**不回执**，
  Client 将**无限等待**应答。Client **必须**先检查 `login_ack.capabilities`
  的 bit2（见「能力位」）；未置位时**不得**发送，并**应当**向 UI 表达「服务端不支持」。

### asset_thumbnail_ack（`0x31`）

**定长区（4 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 1 | flags | u8 | bit0 = `code` 有效，bit1 = `detail` 有效，bit2 = `thumbnail` 有效；bit3-7 保留 |
| 1 | 1 | available | bool | 是否带可显示的缩略图 |
| 2 | 1 | media_kind | enum8 | 服务端实测素材类型（见「素材类型枚举」）；未找到时为 `unknown` |
| 3 | 1 | reserved | u8 | 保留 |

**变长区（顺序固定）**

1. `file_hash`：`hash32`。**必须**原样回显请求值。
2. `thumbnail`：`blob`，**仅当** `flags.bit2 = 1` 时存在；JPEG 字节，长度 **必须** ≤ **256 KiB**。
3. `code`：`str`，**仅当** `flags.bit0 = 1` 时存在；只允许终止类错误码（见 19 章）。
4. `detail`：`str`，**仅当** `flags.bit1 = 1` 时存在；可读补充说明，仅用于日志与 UI。

- **发布方恒为 Server**；`file_hash` **必须**回显请求值，Client 据此归属应答。
- **`available = true`** 时 **必须**置 `flags.bit2 = 1` 并携带 JPEG；`media_kind`
  **必须**为 `image`。`available = false` 时 **不得**携带 `thumbnail`。
- **不可见与不存在（规范性）**：素材不存在、或对发起设备不可见时，Server **必须**
  回 `available = false`、`media_kind = unknown`、`code = FILE_NOT_FOUND` ——
  **不得**区分「不存在」与「无权」以免泄露存在性。
- **可见但非图片**：回 `available = false`，`media_kind` 回填实测类型，无 `code`。
- **图片但生成失败**：回 `available = false`、`media_kind = image`，**可以**带 `detail`；
  **不得**新造错误码，也**不得**因此关闭控制连接。
- **长度上限**：`thumbnail` 超过 256 KiB 视为生成失败。

### biz_command（`0x32`）

**定长区（8 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 4 | request_id | u32 | 请求标识；`biz_command_ack` **必须**原样回显 |
| 4 | 2 | op | u16 | 操作码（见下表） |
| 6 | 1 | flags | u8 | 保留，须置 0 |
| 7 | 1 | reserved | u8 | 保留 |

**变长区（顺序固定）**

1. `payload`：`blob`。TLV 列表（`tag u16 | len u16 | bytes`，小端）。

**操作码 `op`**

| 值 | 名称 | 语义 |
|----|------|------|
| `0` | — | 保留 |
| `1` | `folder_list` | 列出一个文件夹（对某设备可见） |
| `2` | `folder_create` | 新建文件夹（逐级创建缺失的父目录） |
| `3` | `folder_delete` | 删除**空**文件夹 |
| `4` | `asset_move` | 移动 / 重命名一个素材 |
| `5` | `folder_move` | 移动 / 重命名一个文件夹（连同子树） |

- 未列出的 `op` **必须**原样保留为未知操作码，由 Server 回 `unsupported_op`，
  **不得**当成某个已知操作执行。
- **能力协商（规范性）**：Client **不得**在未确认 Server 支持前发送本消息；
  Client **必须**先检查 `login_ack.capabilities` 的 bit3（`BIZ_COMMAND`，见「能力位」）。
  不支持该消息的 Server 会按「未识别消息必须忽略」丢弃该帧且不回执，
  Client 将**无限等待**。
- **不关闭连接（规范性）**：Server 处理任何业务命令都**只**回
  `biz_command_ack`，应答失败**不得**关闭控制连接。

**载荷 TLV 的 tag**

| tag | 名称 | 内容 |
|-----|------|------|
| `1` | `PATH` | 文件夹路径（UTF-8；根为空串） |
| `2` | `TARGET_PATH` | 目标文件夹路径（移动用） |
| `3` | `ASSET_ID` | 素材 ID（移动用） |
| `4` | `NEW_NAME` | 新文件名（可选；移动 / 重命名用） |
| `5` | `RECURSIVE` | 是否递归（1 字节 `0`/`1`；**协议侧不开放**，当前 `folder_delete` 恒为仅空目录） |
| `6` | `LISTING` | 列目录结果（仅应答使用；编码见下） |

- 每个字段一个 tag；**未知 tag 必须跳过**；TLV 截断或长度越界时以
  `SERIALIZATION_ERROR` 拒绝并回 `result = rejected`。
- 请求字段按 `op` 取值：
  - `folder_list` / `folder_create` / `folder_delete`：`PATH`（缺省视为根）。
  - `asset_move`：`ASSET_ID` 必填，`TARGET_PATH`（缺省视为根），`NEW_NAME` 可选。
  - `folder_move`：`PATH` 为源路径，`TARGET_PATH` 为目标路径（二者均非根）。
- `folder_list` 的成功应答在 `payload` 中放一条 tag `6`（`LISTING`），其值编码为
  `biz_listing`（见下）。成功应答的 `payload` 对其它 `op` 可以为空。
- **语义（规范性）**：
  - 文件夹路径规则、冲突与可见性见 09 章「素材路径与文件夹」。
  - `folder_list` 只返回**对发起设备可见**的素材（可见性规则不变）。
  - `folder_create` 逐级创建缺失的父目录；根路径非法（`PATH_INVALID`）。
  - `folder_delete` 仅允许空文件夹；非空时拒绝；根路径非法（`PATH_INVALID`）。
  - `asset_move` 只有**归属方**可以移动自己的素材，越权回 `ACL_DENY`；
    不存在回 `FILE_NOT_FOUND`；目标位置已被不同内容占用回 `PATH_CONFLICT`；
    非法路径 / 非法文件名回 `PATH_INVALID`。目标文件夹不存在时**必须**自动建立。
    **移动不改变物理对象**（内容寻址，见 09 章）。
  - `folder_move` 不得移动根、不得移入自身或自身子路径（`PATH_INVALID`）；
    子树随文件夹一起移动；物理对象不变。
  - `folder_list` **不得**创建传输会话，也不改变素材记录、`seq` 或可见性。

**`biz_listing` 编码（`LISTING` 的值）**

字段依次为（全部小端）：

1. `path`：`str` —— 当前路径（根为空串）。
2. `folders_count`：`u32`。
3. 重复 `folders_count` 次：`path`（`str`）、`asset_count`（`u64`）、`size`（`u64`）。
4. `assets_count`：`u32`。
5. 重复 `assets_count` 次：
   `asset_id`（`str`）、`file_name`（`str`）、`folder_path`（`str`）、
   `seq`（`u64`）、`size`（`u64`）、`mtime`（`u64`）、`file_hash`（`hash32`）、
   `media_kind`（`u8`，见「素材类型枚举」）、`visibility`（`u8`，见「可见性枚举」）、
   `owner_device_id`（`str`；空串 = 归 Server）。

### biz_command_ack（`0x33`）

**定长区（8 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 4 | request_id | u32 | **必须**原样回显请求值 |
| 4 | 1 | result | enum8 | `0` = success，`1` = rejected，`2` = unsupported_op |
| 5 | 3 | reserved | — | 保留 |

**变长区（顺序固定）**

1. `code`：`str`。`result = rejected` 时**必须**给出错误码（取值见 19 章，
   如 `PATH_INVALID` / `PATH_CONFLICT` / `ACL_DENY` / `FILE_NOT_FOUND` /
   `SERIALIZATION_ERROR`）；成功或 `unsupported_op` 时为空串。
2. `payload`：`blob`。成功时的业务数据（如 `LISTING`）；失败时可为空。

- **发布方恒为 Server**。
- 未知 `result` 取值按 `rejected` 处理（fail closed）。
- `result = unsupported_op` 时 `code` 为空串、`payload` 为空。
- **`material_entry` 不因文件夹而改变**：文件夹不进入共享清单条目
  （见「素材条目记录」）；旧端按 `file_name` 平铺展示，**不得**因缺少路径字段而失败。

### reconcile_request（`0x14`）

**定长区（16 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 4 | range_count | u32 | 本次请求比较的区间数；**必须** ≤ 64（见 12 章「上限」） |
| 12 | 1 | flags | u8 | bit0 = **根轮**（本次携带的是覆盖整个文件的根区间）；bit1-7 保留 |
| 13 | 3 | reserved | — | 保留 |

**变长区（顺序固定）**

1. `ranges[]`：`range_count` 条记录，每条 **8 字节定长**：

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 4 | first_chunk | u32 | 区间起始 `chunk_id`（含） |
| 4 | 4 | chunk_count | u32 | 区间包含的 chunk 数 |

- 区间**必须**按 `first_chunk` **升序**排列。
- 区间的字节范围与摘要定义见 12 章「对帐区间」。
- **发布方恒为接收方**（见「消息与方向」）。

### reconcile_response（`0x15`）

**定长区（16 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 会话 ID |
| 8 | 4 | range_count | u32 | 本应答覆盖的区间数；**必须**等于对应请求的 `range_count` |
| 12 | 1 | flags | u8 | bit0 = **源文件已变更**；bit1 = **请求超限**（拒绝执行）；bit2-7 保留 |
| 13 | 3 | reserved | — | 保留 |

**变长区（顺序固定）**

1. `digests[]`：`range_count` 条记录，每条 **40 字节定长**：

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 4 | first_chunk | u32 | 与请求中对应区间一致 |
| 4 | 4 | chunk_count | u32 | 与请求中对应区间一致 |
| 8 | 32 | digest | hash32 | 该区间字节在**发送方侧**的 BLAKE3 摘要 |

- `flags.bit0`（源文件已变更）置位时，`digests[]` **必须**为空列表，
  `range_count` **必须**为 0。
- `flags.bit1`（请求超限）置位时同样**不**返回摘要。
- **发布方恒为发送方**（见「消息与方向」）。

### 素材条目记录（共享清单用）

共享清单的每个条目由**定长区 + 变长区**组成，
在 `material_available` 与 `material_list_ack` 中**共用**同一格式。

**条目定长区（32 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | seq | u64 | 单调递增序号；Client 的增量水位与分页游标 |
| 8 | 8 | size | u64 | 文件大小（字节） |
| 16 | 8 | mtime | u64 | 文件修改时间戳（UTC 秒） |
| 24 | 2 | name_len | u16 | `file_name` 字节数（UTF-8，不含 NUL） |
| 26 | 2 | asset_id_len | u16 | `asset_id` 字节数（UTF-8，不含 NUL） |
| 28 | 1 | flags | u8 | bit0 = **共享**；bit1 = `visibility` 有效；bit2 = `media_kind` 有效；bit3-7 保留 |
| 29 | 1 | owner_len | u8 | `owner_device_id` 字节数（UTF-8，不含 NUL） |
| 30 | 1 | visibility | enum8 | **原 `reserved[0]`**；仅当 `flags.bit1 = 1` 时有效 |
| 31 | 1 | media_kind | enum8 | **原 `reserved[1]`**；仅当 `flags.bit2 = 1` 时有效 |

紧随定长区之后依次是：`file_hash`（`hash32`，32 字节）、
`file_name`（`name_len` 字节）、`asset_id`（`asset_id_len` 字节）、
`owner_device_id`（`owner_len` 字节）。

- `seq` **必须**在 Server 侧**全局单调递增**且**不复用**（见 09 章）。
- `asset_id` 长度**必须**为 0 或大于 0（空串表示无素材记录标识）。
- `flags.bit1 = 1` 时，偏移 30 给出该条目的**可见性**枚举值（见「可见性枚举」）；
  `flags.bit1 = 0` 时接收方**必须**由 `flags.bit0` 派生（`1` → `SHARED`，`0` → `PRIVATE`）。
- `flags.bit0` **必须**等于 `(visibility == SHARED)`。二者不一致时**以 `visibility` 为准**；
  编码方**必须**在写出 `visibility` 时同步正确设置 `flags.bit0`，以保证旧接收方 fail closed。
- `flags.bit0 = 1` 表示该素材为**共享素材记录**（对所有已认证设备可见）；
  `flags.bit0 = 0` 表示**私有**（仅归属方可见）—— 这是旧端兼容视图，
  新实现**应当**以 `visibility` 为准。
- `owner_device_id` 为空串时表示该素材归 **Server** 所有（预置素材）；
  否则为素材的**归属 `device_id`**（见 09 章「素材可见性与共享清单」）。
- `flags.bit2 = 1` 时，偏移 31 给出该条目的**实测**素材类型（见「素材类型枚举」）；
  `flags.bit2 = 0` 时接收方**必须**按 `UNKNOWN` 处理 —— 旧 Server 恒为 0。
- **旧端兼容（规范性）**：偏移 31 原本是记录内的 `reserved`。旧接收方按「记录内
  `reserved` 非 0 **必须忽略**」处理（见「帧级错误处理」），故本字段对旧端透明。

### material_available（`0x16`）

**定长区（8 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 4 | count | u32 | 本条消息携带的条目数 |
| 4 | 1 | flags | u8 | bit0 = **末条**（本次通知的条目到此为止）；bit1-7 保留 |
| 5 | 3 | reserved | — | 保留 |

**变长区（顺序固定）**

1. `entries[]`：`count` 条素材条目记录（格式见「素材条目记录」）。

- **发布方恒为 Server**。
- 本消息是**至少一次**的提示，**不保证送达**；Client **不得**仅凭通知
  维护完整清单，**必须**另行查询 `material_list`（见 09 章「发现」）。

### material_list（`0x17`）

**定长区（16 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | since_seq | u64 | `0` = 全量；否则只要 `seq > since_seq` 的条目 |
| 8 | 4 | max_count | u32 | 本次期望的条目数上限；`0` = 规范默认 256 |
| 12 | 4 | reserved | — | 保留 |

- **发布方恒为 Client**。
- 本消息**不得**创建任何传输会话（见 09 章「发现」）。

### material_list_ack（`0x18`）

**定长区（16 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | max_seq | u64 | 本批**最后一条目**的 `seq`；空批时回显请求的 `since_seq` |
| 8 | 4 | count | u32 | 本批条目数 |
| 12 | 1 | flags | u8 | bit0 = **末批**（没有更多条目了）；bit1-7 保留 |
| 13 | 3 | reserved | — | 保留 |

**变长区（顺序固定）**

1. `entries[]`：`count` 条素材条目记录（格式见「素材条目记录」）。

- **发布方恒为 Server**。
- **分页（规范性）**：若 `flags.bit0` = 0，Client **必须**以本批**最后一个**条目的
  `seq` 作为 `since_seq` 再次查询，直到 `flags.bit0` = 1。
- **增量（规范性）**：Client **可以**用已知的最大 `seq` 作为 `since_seq`，
  只取新增条目；Server **必须**只返回 `seq > since_seq` 的条目。
- **水位的取法（规范性）**：Client **可以**直接用本应答的 `max_seq` 作为下一次
  查询的 `since_seq` —— `max_seq` 是**本批已返回条目**的最大 `seq`，
  不会超前于本批内容，因此不会跳过条目。
  未收到任何条目时 `max_seq` 回显请求的 `since_seq`，水位保持不变。

### delivery_offer（`0x19`）

**定长区（48 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | Server 分配的会话 ID（见 09 章「创建规则」） |
| 8 | 8 | size | u64 | 文件大小（字节） |
| 16 | 8 | mtime | u64 | 文件修改时间戳（UTC 秒） |
| 24 | 4 | chunk_count | u32 | 总块数 = `ceil(size / chunk_size)` |
| 28 | 4 | window | u32 | 滑动窗口大小（**会话级在途 symbol 上限**），见 11 章 |
| 32 | 4 | connection_window | u32 | **连接级**在途 **symbol** 上限，见 11 章 |
| 36 | 4 | chunk_size | u32 | 协商确定的**逻辑块**大小（`symbol_size` 的整数倍，`1 ≤ S ≤ 64`） |
| 40 | 2 | udp_port | u16 | 数据面 UDP 端口；Client **必须**向它发出 PROBE |
| 42 | 2 | tcp_port | u16 | **数据面** TCP 通道端口；**`0` 表示数据层是 UDP**（见 07 章「数据层模式」）。**不是**控制面端口 |
| 44 | 1 | flags | u8 | bit0-7 保留（接收方**必须**忽略未知位） |
| 45 | 1 | security_level | enum8 | 本会话选定的安全等级（`1`/`2`/`3`） |
| 46 | 1 | security_suite | enum8 | lv3 套件：`0` = 无，`1` = AES-256-GCM，`2` = ChaCha20-Poly1305 |
| 47 | 1 | reserved | u8 | 保留 |

**变长区（顺序固定）**

1. `file_hash`：`hash32`。待投递文件内容的 Blake3 摘要。
2. `file_name`：`str`。文件名（UTF-8）。

- **发布方恒为 Server**。
- 本消息**携带全套会话参数**：Client 接受后**必须**按这些参数工作，
  **不得**自行改动 `window` / `connection_window` / `chunk_size`。
- Client **必须**校验 `chunk_count == ceil(size / chunk_size)`，
  不一致即以 `delivery_response`（`result` = fail，`code` = `SERIALIZATION_ERROR`）
  拒绝。
- 本消息**不携带**任何认证凭据 —— 投递只**可能**发生在已认证的控制连接上。

### delivery_response（`0x1A`）

**定长区（12 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | session_id | u64 | 对应 `delivery_offer` 的会话 ID |
| 8 | 1 | result | enum8 | `0` = fail（拒绝）、`1` = success（接受） |
| 9 | 1 | flags | u8 | bit0 = `file_hash` 有效；bit1-7 保留 |
| 10 | 2 | reserved | u16 | 保留 |

**变长区（顺序固定）**

1. `code`：`str`。`result` = fail 时的机器可判定错误码（见 19 章，如
   `DELIVERY_DECLINED` / `STORAGE_FULL` / `ACL_DENY` / `SERIALIZATION_ERROR`）；
   `result` = success 时**必须**为空串。
2. `file_hash`：`hash32`，**仅当** `flags.bit0` = 1 时存在。
   接受时**必须**携带，且**必须**与 `delivery_offer.file_hash` 一致。

- **发布方恒为 Client**。
- `result` = success 时，Client **必须**打开数据面 socket 并发出 PROBE
  （见 09 章「流程」、07 章「接收方 socket 生命周期」）。
- `result` = fail 时，Client **不得**发出 PROBE。

### ping（`0x12`）/ pong（`0x13`）

**定长区（8 字节）**

| 偏移 | 大小 | 字段 | 类型 | 说明 |
|------|------|------|------|------|
| 0 | 8 | ts | u64 | 发送方的单调时钟毫秒值；**仅用于**日志与 RTT 统计，**不得**用于协议判断 |

## 非法行为

- 在同一条连接上使用**另一个** `device_id` 的会话
- Server 发布 `download_complete` —— 下载方向的接收方是 Client，
  完成消息只能由 Client 发布
- Client 发布 `upload_complete` —— 上传方向的接收方是 Server，
  完成消息只能由 Server 发布
- 在同一连接上重复握手（第二个 `login`）

**COMPLETED / VERIFY / COMMIT 状态下的应答义务（规范性）**：会话处于
`COMPLETED`、`VERIFY` 或 `COMMIT` 状态时，接收方**必须**应答
`missing_chunks`（`mode=request`），应答内容为**空列表**的 `mode=report`
（`VERIFY` / `COMMIT` 期间位图已全真；见 12 章「校验阶段的活性」）。

若最终回执尚未确认，接收方还必须重发该回执。空缺失列表只说明块已收齐，
**不证明提交成功**；断线后按 13 章交付原结果。

## 重要约束

1. **session_id**: **u64**，由 Server 生成（见 09 章）；控制帧、UDP 数据包与
   TCP 数据面帧**必须**使用同一取值域与同一字节序
2. **file_hash**: 一律为 **32 字节原始 Blake3 摘要**；**禁止**用十六进制串或 u64 承载
   （日志与 UI 展示时由实现自行转十六进制）
3. **Client 发送 upload_start / download_start 时 session_id 可为 0**，
   由 Server 生成并在 accept 中回填
4. **未识别消息必须忽略，保持幂等性**；重复投递**不得**改变协议语义
   （TCP 本身提供可靠有序投递，重复只可能来自实现层重发）
5. **一条控制连接只承载一个 `device_id`**；连接与设备的绑定在握手时确定，**不得**在连接存续期间变更
6. **完成消息由接收方发布**：`upload_complete` 由 Server 发布，`download_complete` 由 Client 发布
7. **`missing_chunks` 的两级缺失**：`chunks` 为**完全缺失块**、`partial[]` 为**部分缺失块的 symbol 掩码**，
   `missing_count` 为**缺失 symbol 精确总数**；请求对端缺失列表时用 `mode=request`
8. **错误码必须上线路**：19 章的错误码通过 `session_abort.reason` 与完成类消息的 `code` 字段承载
9. **数据面端口必须出现在 accept 消息中**：`upload_accept` 与 `download_accept` **必须**携带 `udp_port`
10. **控制消息必须幂等**：实现可能因超时重发而重复投递控制消息，
    重复投递**不得**改变协议语义
11. **定长区一旦发布即冻结**：新增字段只能追加在扩展区；既有字段的偏移与大小不得变更
12. **连接级在途上限**：同一控制连接上所有会话的数据面在途量之和**必须**不超过
    `connection_window`（见 11 章）；Client **不得**擅自修改该值
13. **摘要对帐消息**：`reconcile_request` 恒由**接收方**发布，
    `reconcile_response` 恒由**发送方**发布；每会话的摘要对帐**至多一次**
    （见 12 章「上限」）
14. **共享清单消息**：`material_available` 与 `material_list_ack` 恒由 **Server**
    发布，`material_list` 恒由 **Client** 发布；清单查询**不得**创建传输会话
    （见 09 章）
15. **投递消息**：`delivery_offer` 恒由 **Server** 发布，
    `delivery_response` 恒由 **Client** 发布；
    Server 在收到接受后**必须**等到该会话的 PROBE 才可发送数据面数据包
    （见 09 章、20 章）
16. **待决请求唯一**：Client 在同一控制连接上同一时刻**必须**只保留一个待决的
    `upload_start` / `download_start`；因此 Server 对该请求的拒绝
    （以 `session_abort` 表达，见 19 章 `FILE_TOO_LARGE`）**必须**能被 Client 唯一归属
17. **帧同步三项校验**：`magic`、`header_crc32`、`frame_len` 是帧边界可信的**充分必要条件**；
    任一失败即判定失步并**必须断连**（见「帧同步与失步处理」）。
    实现**不得**在未通过这三项校验的情况下解析帧体
18. **`magic` 恒定**：`0x574E414C` **不得**随版本变更；
    协议演进**只能**通过 `proto_version`（会话级）与 `body_version`（消息体级）表达
19. **首帧锚点**：控制连接的首帧**必须**是 `login`（见「首帧锚点」）；
    不满足**必须**关闭连接
20. **失步必须断连**：失步**不得**就地续解，**必须**按 13 章走断线重连恢复
21. **窗口推进信用**：`window_update` 恒由**接收方**发布，携带当前代号的
    `received_symbols` 与 `max_ok_payload`；`missing_chunks` 的 `missing_count`
    同样构成信用。发送方以两者中**最新**的计数推进窗口，二者在同一代号内**必须**一致
    （见 11 章「窗口推进信用」）
22. **C↔C peer 会话**：`direction = peer` 的会话绑定两个 Client
    （`sender_device_id` / `receiver_device_id`），两者各自有一条控制连接；
    Server 生成 `session_id` 并仲裁状态。**没有 C↔C 的 `login`**。
23. **peer 控制中继**：peer 会话的缺失/信用/进度/完成/对帐消息
    **必须**经 Server 在两条控制连接间转发；Server 校验发布方角色，越权按 `ACL_DENY`。
24. **R1 预选中转**：`peer_relay_plan` 只做关联；实际传输是
    `upload`（C1→S）与 `download`（S→C2）两段既有会话，参数以标准 accept 为准。
25. **peer 与 transport**：`transport` 支持 `direct` 与 `relay_r2`；Server **可以**在会话中途
    通过 `peer_transport_switch` 切换（direct ⇄ relay_r2），切换**不**改变 `session_id`、
    方向或 generation，位图/临时文件保留。
26. **设备清单查询**：`device_list` / `device_list_ack` 是**只读**查询，
    **不创建**任何传输会话（与 `material_list` 同性质）。Server **只**返回
    设备标识与在线状态，**不得**泄露地址、令牌或素材。

## 与状态机关系

- 映射以 10-state-machine 为准
- 状态转换必须符合合法状态转移规则
