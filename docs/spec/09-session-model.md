# 09 会话模型（Session Model）

## 会话参数

| 字段 | 类型 | 说明 |
|------|------|------|
| session_id | u64 | 会话唯一标识，Server 生成 |
| client_id | str | 客户端设备 ID；**必须**等于控制连接绑定的身份（见 21 章） |
| direction | enum8 | `0` = `upload`、`1` = `download`、`2` = `peer` —— **接收方 / 发送方角色** |
| sender_device_id | str | **仅 peer**：发送方 Client 的 `device_id` |
| receiver_device_id | str | **仅 peer**：接收方 Client 的 `device_id` |
| transport | enum8 | **仅 peer**：`0` = direct，`1` = relay_r2（S 转发）；R1 不是 peer transport |
| transfer_token | token16 | **仅 peer**：会话根秘密（lv1 直接作 PROBE token；lv2/lv3 派生 `probe_token` / `traffic_key`） |
| security_level | enum8 | 会话安全等级（`1`/`2`/`3`，默认 `1`，见 20 章）；生命周期内不可变 |
| security_suite | enum8 | lv3 套件（`0` = 无，`1` = AES-256-GCM，`2` = ChaCha20-Poly1305） |
| transfer_id | u64 | **仅 R1**：两段会话的关联 id |
| file_hash | hash32 | 文件哈希（**32 字节原始 Blake3 摘要**） |
| file_name | str | 文件名 |
| size | u64 | 文件大小（字节）；**必须**满足「文件大小上限」（见下） |
| mtime | u64 | 文件修改时间戳 |
| state | enum8 | 会话状态（见 10 章） |
| symbol_size | 常量 | 线缆/修复单位，**1200 字节**（见 08 章） |
| chunk_size | u32 | **逻辑块**大小（字节），`symbol_size` 的整数倍，`1 ≤ S ≤ 64` |
| window | u32 | 滑动窗口大小（**会话级在途 symbol 上限**，见 11 章） |
| connection_window | u32 | **连接级**在途 **symbol** 上限（见 11 章） |
| chunk_count | u32 | 总块数 = `ceil(size / chunk_size)` |
| symbol_count | u32 | 总 symbol 数 = `ceil(size / symbol_size)` |
| udp_port | u16 | UDP 端口号 |
| tcp_port | u16 | TCP 端口号 |
| last_activity | u64 | 最后活动时间戳 |

**`direction` 字段是必需的（规范性）**：本协议的 `missing_chunks` 是**双向**消息，
其含义依赖会话方向（见 06 章）。Server 侧的会话记录**必须**能区分
「我是接收方」还是「我是发送方」，否则无法正确解释对端的缺失报告。

| direction | 接收方 | 发送方 | 完成消息发布方 |
|-----------|--------|--------|----------------|
| `upload` | Server | Client | Server（`upload_complete`） |
| `download` | Client | Server | Client（`download_complete`） |
| `peer` | `receiver_device_id` | `sender_device_id` | 接收方（`peer_complete`，经 Server 中继） |

## 文件大小上限与块参数校验（规范性）

`chunk_count`、`symbol_count` 与 `chunk_id` 均为 **u32**（见 08 章），
因此单个文件的大小**必须**同时满足：

```
chunk_count  = ceil(size / chunk_size)  ≤ 2³² − 1
symbol_count = ceil(size / symbol_size) ≤ 2³² − 1     // symbol_size = 1200
size ≤ 1200 × (2³² − 1) ≈ 5.15 TB
```

- `chunk_size` **必须**是 `symbol_size`（1200）的整数倍，且
  `S = chunk_size / symbol_size` **必须**满足 `1 ≤ S ≤ 64`；规范默认 **64800**（S = 54）。
- **Client 必须**在 `upload_start` / `download_start` 中声明的 `size`
  **不超过 4 TiB − 1024 字节**（保守的全局上限，与本次协商结果无关）。
- **Server 必须**在接受会话前校验：`chunk_size % 1200 == 0`、`1 ≤ S ≤ 64`、
  `ceil(size / chunk_size) ≤ 2³² − 1`、`ceil(size / 1200) ≤ 2³² − 1`；
  不满足时**必须**以 `session_abort`（`reason` = `FILE_TOO_LARGE`）拒绝该请求，
  且**不得**创建会话（见 19 章）。
- **Server 必须**在 `upload_accept` / `download_accept` 中下发的 `chunk_count`
  与 `size` / `chunk_size` **自洽**；Client **必须**核对
  `chunk_count == ceil(size / chunk_size)` 与 `chunk_size % 1200 == 0`，不一致即按
  `SERIALIZATION_ERROR` 视为协议错误。

> **为何必须显式声明上限（说明）**：`size` 以 u64 承载而 `chunk_count` / `symbol_count`
> 以 u32 承载，若不校验则会出现「声明的大小可表示、编号却溢出」的静默不一致。
> 上限必须由两端**共同**校验，而非仅由一端假定。

## 与控制连接的关系（规范性）

- 一个 `device_id` **可以**通过**多条**控制连接承载**多个并发会话**；
  `session_id` 用于区分（连接与设备的关系见 06 章）。
- **peer 会话横跨两条控制连接**：它同时计入 `sender_device_id` 与
  `receiver_device_id` 各自连接的并发会话数（各占 1 个名额）。
  两份权威快照都**必须**包含该会话（各自视角的 `role` 不同）。
- **单连接并发会话数上限（规范性）**：记 `max_sessions_per_connection` = **64**。
  一条控制连接上的**并发**会话数**必须**不超过该值。
  - 超限时，Server **必须**以 `session_abort`（`reason` = `TOO_MANY_SESSIONS`，
    见 19 章）拒绝**新发起**的会话请求；**不得**因此中断已有会话。
  - 断线重连时的权威快照（`login_ack.sessions[]`）**必须**包含
    该连接上的**全部**会话 —— 因此其条目数同样 ≤ 64
    （64 × 42 字节 = 2,688 字节，**远小于** `max_frame_len` = 1 MiB，见 06 章）。
  - 该上限**不**限制已终止会话的**历史**数量，只限制**并发**数量。
- Server **必须**为每个会话记录其所属的控制连接；
  连接断开时，该连接上承载的**未完成**会话进入**中断**处理（见 13 章）；
  **已完成**的会话**不**因此中断。
  **peer 会话的任一端断开**，整个 peer 会话进入中断；另一端**必须**收到通知。
  断开一条连接**只**影响**该连接承载**的会话 —— 同一 `device_id` 的**其他**
  连接上的会话**不**受影响。
- 会话**不得**跨连接迁移 —— 恢复只能通过 `login` 的恢复列表
  重新建立关联（见 06 章、13 章）。
  与此同时，**peer 会话在两端各自绑定一条连接**：接收方在**哪一条**连接上
  应答 `peer_response`，该会话就绑定**那一条**；后续信令按此投递
  （见 06 章「信令投递路由」）。
- **数据面端口可以被多个会话共用**：UDP 包头中的 `session_id` 足以区分（见 08 章）；
  该共用**仅限同一 Server 命名空间**（peer 直连使用独立端点，见 07 章）。
- **连接级在途预算作用于整条连接**：同一连接上所有会话的数据面在途量之和
  **必须**不超过 `connection_window`（见 11 章）。

## 素材可见性与共享清单（规范性）

Server 侧的每条素材记录都带一个**可见性**，决定谁能看到它、谁能拉取它。
其中**公开可见**的素材记录构成**共享清单**（catalog），
供已认证的 Client 发现并拉取。

### 三类素材记录（规范性）

| 类别 | 创建者 | 归属 | 可见范围 | 可拉取者 | 可撤回者 | 可变更可见性者 |
|------|--------|------|----------|----------|----------|----------------|
| **私有素材记录** | 客户端上传（`upload_complete`），未声明共享 | 上传方的 `device_id` | 仅归属方 | 仅归属方 | 归属方（`asset_recall`） | 归属方（`asset_set_visibility`） |
| **共享素材记录** | 客户端上传（`upload_complete`），声明共享 | 上传方的 `device_id` | **所有已认证设备** | **所有已认证设备** | 归属方（`asset_recall`） | 归属方（`asset_set_visibility`） |
| **预置素材记录** | Server | Server | **所有已认证设备** | **所有已认证设备** | 仅 Server | 无（仅 Server） |

- **可见性在上传时确定，之后归属方可变更（规范性）**：Client 在 `upload_start` 中
  声明该素材的可见性（见 06 章「可见性枚举」）；Server **必须**按该声明登记。
  素材记录建立后，**归属方**可以通过 `asset_set_visibility`（`0x26`）变更其可见性；
  归属方以外的设备、以及对**预置素材记录**的变更，**必须**以 `ACL_DENY` 拒绝（见 21 章）。
  变更可见性**不改变** `owner_device_id`、**不改变**撤回权归属、**不重分配** `seq`。
- **共享清单（规范性）**：共享清单 = 全部**共享素材记录**与**预置素材记录**的集合。
  私有素材记录**不得**出现在共享清单中。
- **归属方始终保留撤回权**：归属方**可以**对**归属自己**的素材记录
  （私有或共享）发布 `asset_recall`；预置素材记录的归属者是 Server，
  Client **不得**对其发布 `asset_recall` —— 越权撤回**必须**以 `ACL_DENY` 拒绝
  （见 21 章）。
- 共享素材记录与预置素材记录**不得**出现在任何**非归属方**的私有素材视图中；
  归属方的视图中，共享素材记录与自己上传的私有素材记录并列。
- 所有素材记录沿用 `asset_id` 标识（见 06 章）。
- Server **必须**为每条素材记录维护：素材记录、`file_hash`、`size`、
  `mtime`、`file_name`、可见性、**实测的素材类型**，以及一个**单调递增**的 `seq`。
- **素材类型由内容实测（规范性）**：Server **必须**按文件**内容**探测素材类型
  （见 06 章「素材类型枚举」），**不得**由文件名后缀推断 —— 后缀可被任意改名，
  不构成类型依据；据此产出的准入判定同样以实测类型为准。
- `seq` **必须**在 Server 侧**全局单调递增**且**不复用**；
  Client 以它作为增量水位与分页游标（见下）。

### 变更可见性（规范性）

- **谁能改**：只有素材记录的**归属方**可以发布 `asset_set_visibility`（`0x26`）。
  Server **必须**校验发起方 `device_id` 与记录的 `owner_device_id` 一致；
  预置素材记录归 Server 所有，Client 一律**不得**变更 ——
  越权变更**必须**以 `ACL_DENY` 拒绝（见 21 章）。
- **改的是什么**：仅变更可见性枚举值（`PRIVATE` / `SHARED` 及后续预留值，见 06 章
  「可见性枚举」）。归属、`asset_id`、`seq` 与文件内容均**不得**改变。
- **幂等**：目标值与现状相同**必须**视作成功（`updated = true`），不写存储、不报错。
- **只能改成 Server 已实现的可见性**：Server **必须**拒绝它尚未实现的可见性值
  （当前只有 `PRIVATE` 与 `SHARED`），回 `code = VISIBILITY_UNSUPPORTED`（见 19 章）；
  **不得**静默降级为 `PRIVATE` —— 那会让发起方误以为变更已生效。
- **客户端门控（规范性）**：Client **必须**先检查 `login_ack.capabilities` 的 bit0
  （见 06 章「能力位」）再发送 `asset_set_visibility`；未置位时**不得**发送 ——
  不支持该消息的 Server 会丢弃该帧且**不回执**，Client 将无限等待。
- **对非归属方的效果**：降为 `PRIVATE` 后，该条目从共享清单中消失；
  非归属方后续 `download_start` **必须**以 `FILE_NOT_FOUND` 拒绝（见 19 章）。
- **对已建立会话与本地文件无影响**：会话引用的是内容 `file_hash`，不是清单条目；
  接收方**已经下载到本地**的文件**不受影响**（与「撤回」一致）。
- **增量滞后（规范性）**：可见性变更**不得**重分配 `seq`，因此 `material_list`
  的**增量**查询（`since_seq > 0`）**看不到**既有条目的可见性变化。
  为此，Client **必须**在建立控制连接后至少做一次**全量**查询（`since_seq = 0`）；
  增量查询只用于「追加新条目」的优化，**不得**作为可见性的唯一数据来源。
- **无主动通知**：本规范当前**不要求** Server 推送可见性变更；
  非归属方**应当**在需要时重新做全量查询。

### 发现（规范性）

- Client **必须**通过 `material_list`（`0x17`）查询共享清单；
  Server **可以**在清单变化时主动发布 `material_available`（`0x16`）通知。
- 通知是**至少一次**的提示，**不保证送达**（Client 可能离线、连接可能中断），
  因此 Client **不得**仅凭通知维护完整清单；
  Client **必须**在建立控制连接后查询一次，并**建议**在收到通知后再查询一次。
- Client **必须**按 `seq` 去重：重复的条目**必须**被幂等忽略。
- **增量水位（规范性）**：Client **可以**直接用应答的 `max_seq` 作为增量水位 ——
  `max_seq` 是**本批已返回条目**的最大 `seq`（空批时回显请求的 `since_seq`），
  不会超前于本批内容，因此不会跳过尚未收到的条目。
  Client **必须**按 `seq` 去重（见上），因此重复水位也无副作用。
- 清单查询**不得**创建任何传输会话 —— 它与数据面完全无关。
- **条目字段（规范性）**：清单条目**必须**携带素材的**可见性**与**归属 `device_id`**
  （见 06 章「素材条目记录」），供 Client 区分「自己上传的」与「他人共享的」。
- 清单条目被 Server 移除后，Client 的本地视图**可能滞后**；
  此时拉取该条目**必须**被 Server 以 `FILE_NOT_FOUND` 拒绝（见 19 章）。

### 拉取（规范性）

- Client 对清单条目**可以**发起 `download_start`（`0x05`），
  走**既有**的下载流程 —— 数据面、位图、缺失裁决、恢复与提交机制
  **完全复用**，**不引入**任何新的传输路径。
- Server 在处理 `download_start` 时**必须**校验该 `file_hash` 存在且可拉取；
  不存在时**必须**以 `session_abort`（`reason` = `FILE_NOT_FOUND`）拒绝。
- 共享清单条目的拉取**必须**遵循与会话恢复、权威快照、秒传相同的既有规则
  （见 09、10、13 章）。

### 撤回（规范性）

- Client **可以**对**归属自己**的素材记录（私有或共享）发布 `asset_recall`；
  Server **必须**校验发起方的 `device_id` 对该记录的所有权，
  越权时回 `code = ACL_DENY`（见 21 章）。
- Client **不得**对预置素材记录发布 `asset_recall` ——
  预置素材记录的归属者是 Server；越权撤回**必须**以 `ACL_DENY` 拒绝
  （见 21 章）。
- 素材记录被 Server 移除后，**已建立**的会话**不受影响** ——
  会话引用的是**内容**（`file_hash`），不是清单条目。
- Server 移除素材记录**不得**影响任何 Client 的本地文件；
  Client 本地文件的生命周期由**实现**决定。

## 素材路径与文件夹（L2）

文件夹是**逻辑**命名空间：它决定素材在界面上如何组织，与物理落盘解耦
（物理位置由内容寻址的 `file_hash` 决定）。文件夹与路径是纯加法能力：
不改变 `file_hash`、不改变传输语义，也不进入共享清单条目（见 06 章
「素材条目记录」）。

### 路径规则（规范性）

- `folder_path` 是**相对路径**，用 `/` 分隔，**不得**有前导 `/` 或尾随 `/`；
  根目录用**空串**表示（不是 `"/"`）。
- Server **必须**先归一化（去除首尾空白与首尾 `/`）再校验；归一化后为空串即根目录。
- **禁止**：`.` 或 `..` 段、空段（含连续 `/`）、控制字符、保留字符
  `<` `>` `:` `"` `|` `?` `*`（以及文件名中的 `/` 与 `\`）。
- 单段长度 **≤ 255 字节**，总长 **≤ 1024 字节**。
- 非法路径**必须**以 `PATH_INVALID` 拒绝，**不得**把越界路径原样写入存储。
- 同一归属方下 `(folder_path, file_name)` 已被**不同内容**占用时，
  **必须**以 `PATH_CONFLICT` 拒绝，**不得**覆盖已有素材。
  同一归属方同一 `file_hash` 的重复上传按幂等处理（复用 `asset_id` 与 `seq`）。

### 文件夹操作与语义（规范性）

文件夹操作通过 `biz_command`（`0x32`）/ `biz_command_ack`（`0x33`）完成
（见 06 章「biz_command」），`op` 为 `folder_list` / `folder_create` /
`folder_delete` / `asset_move` / `folder_move`。

- **文件夹存在**独立于「文件夹里有东西」：空文件夹也**必须**留有记录，
  否则重启后会凭空消失。
- `folder_create` **必须**逐级创建缺失的父目录；根路径非法（`PATH_INVALID`）。
- `folder_delete`（协议侧）**只**允许删除**空**文件夹；非空时拒绝；
  递归删除仅管理面可用，协议侧不开放。
- `asset_move` 只有**归属方**可移动自己的素材，越权以 `ACL_DENY` 拒绝；
  不存在以 `FILE_NOT_FOUND` 拒绝；目标文件夹不存在时**必须**自动建立；
  目标位置冲突以 `PATH_CONFLICT` 拒绝。
- `folder_move` 移动文件夹时**必须**连同子树一起移动；**不得**移动根、
  **不得**移入自身或自身子路径（`PATH_INVALID`）。
- **移动 / 重命名不改变物理对象**：字节仍按内容寻址存放，文件夹只改变
  逻辑位置（`folder_path` / `file_name`）；`asset_id`、`seq` 与 `file_hash` 不变。
- **可见性规则不变**：私有素材只在归属方视图中出现，共享 / 预置素材对所有
  已认证设备可见；`folder_list` **不得**返回对发起设备不可见的素材。
- **只读查询不建会话**：`folder_list` 不创建传输会话，也不改变素材记录、
  `seq` 或可见性。

### 旧端兼容（规范性）

- 旧端（不认识文件夹）**必须**按 `file_name` 平铺展示共享清单；
  **不得**因缺少路径字段而失败（`material_entry` 格式未变）。
- 旧端上传的 `upload_start` 不带扩展区（见 06 章「upload_start」的扩展区），
  其素材**必须**落在根目录。
- 文件夹相关消息与字段均为纯加法：旧端按「未识别消息必须忽略」处理，
  连接保持，版本号不变。

## 主动投递（Delivery）

Server **可以**在 Client 未请求的情况下，向一个**在线**的 Client 投递文件。

### 前置条件（规范性）

- 投递只**可能**发生在**控制连接存续**期间 —— Server **必须**通过该连接投递；
  Client 离线时**不得**投递。
- 投递方向恒为 **download**（Server → Client）：
  完成消息恒为 `download_complete`（**接收方发布**），
  缺失报告恒由接收方发起（见 10 章「视角定义」）。
- Server **不得**对**已有活跃会话**的同一 `file_hash` 发起投递。
- 投递**不得**要求目标文件在共享清单中；
  投递也**不得**隐式在共享清单中创建条目
  （两条发现路径相互独立，见下）。

### 流程（规范性）

1. Server **必须**生成 `session_id` 与全套会话参数
   （`chunk_size` / `window` / `connection_window` / `udp_port` / `tcp_port`），
   创建会话（状态 `NEGOTIATING`），并发布 `delivery_offer`（`0x19`）。
2. Client 收到 `delivery_offer` 后**必须**作出决定（二选一）：
   - **接受** → 发布 `delivery_response`（`result` = success），
     并**必须**打开数据面 socket、向 `delivery_offer.udp_port` 发出
     `UDP_PROBE`（见 07 章「接收方 socket 生命周期」）；
   - **拒绝** → 发布 `delivery_response`（`result` = fail，
     `code` 填拒绝原因），**不得**发出 PROBE。
3. Server 收到接受后**必须**等待该会话的 `UDP_PROBE` ——
   **未收到 PROBE 前不得发送任何数据面数据包**（见 20 章）；
   收到后**必须**从 `udp_port` 发出 `UDP_PROBE_ACK`，随后开始推送数据。
4. Client 收到 `UDP_PROBE_ACK` 后即可接收数据；
   传输过程**完全遵循**既有的下载流程
   （位图、缺失裁决、断点恢复、文件级校验与原子提交，**无一例外**）。
5. Client **必须**发布 `download_complete`（接收方发布完成消息）。

### 拒绝与失败（规范性）

- Client 拒绝时，Server **必须**发布 `session_abort` 并清理资源。
  `delivery_response.code` 为终止类时沿用；过程类（如 `SERIALIZATION_ERROR`）
  或未知诊断一律映射为 `reason = DELIVERY_DECLINED`。原始诊断保留在应答和日志中。
- Client 未在会话超时内应答（60 秒，见 09 章「超时与回收」）时，
  Server **必须**将该会话置为 `ABORTED`。
- 同一文件对同一 `device_id` 的**重复投递必须被幂等忽略**；
  Client **不得**因收到重复的 `delivery_offer` 而重复落盘同一内容。
- Server **不得**在收到拒绝后**立即**重复投递同一文件
  （退避策略由实现决定，但**必须**有）。

### 与共享清单的关系（规范性）

主动投递与共享清单是**两条独立的发现路径**：

| | 主动投递 | 共享清单 |
|---|---|---|
| 触发方 | Server | Client |
| 频次 | 一次性 | 持续可查 |
| 携带内容 | **全套会话参数** + 文件元数据 | 仅文件元数据 |
| 是否创建会话 | **是**（`NEGOTIATING`） | 否 |

## C↔C peer 会话（Stage 1）

### 握手（规范性）

1. 发起方 Client 发送 `peer_start`（`peer_mode` = push/pull）给 Server。
2. Server **必须**校验：share grant、双方在线、`file_hash`/`size`/`chunk_size` 合法、
   对端设备存在且未与该文件有冲突的活跃会话。
3. Server 给**未发起**的一端发送 `peer_offer`（`session_id`、`transfer_token`、
   会话参数、该端的 `role`）。
4. 对端回 `peer_response`；接受时**必须**先打开数据面 socket 并携带其端口
   （`udp_port`）；若 Server 是 TCP 数据面模式，还**必须**同时**监听**一个
   TCP 端口并携带 `tcp_port`（见 07 章「绑定帧（FLAG_BIND）」的 peer 条款）。
5. 接受后：
   - **direct**：Server 下发 `peer_accept` 给双方（含对端端点、token）；
     `peer_tcp_port` 非 0 即表示本会话的直连走 **TCP 数据面**
     （接收方监听、发送方连接），此时**不**执行 peer PROBE；
     `peer_tcp_port = 0` 即走 UDP 数据面，双方执行 peer PROBE，成功后开始数据。
   - **relay_r2**：Server 分配中转端点，下发 `peer_accept`（`transport = relay_r2`，
     端点为 S 中转端点）；C1 向 S 中转端点 PROBE，S 校验后转发给 C2。
   - **R1 预选中转**：Server 下发 `peer_relay_plan`，随后分别下发标准的
     `upload_accept`（给发送方）与 `download_accept`（给接收方）；
     **不**建立 `direction = peer` 的数据面。
   - TCP 直连**连不上**时**可以**回退 UDP 直连（UDP 直连本身还有中转兜底）；
     UDP 直连探测失败时**不得**再改走 TCP 通道 —— 承载在会话建立时已选定
     （见 07 章「绑定帧（FLAG_BIND）」）。若策略不允许中转 → `PEER_UNREACHABLE`；
     中转不可用（无端点/容量/策略）→ `PEER_RELAY_UNAVAILABLE`（见 19 章）。
6. 拒绝：Server **必须**以 `session_abort` 清理；**不得**建立数据面。

### 角色与权威（规范性）

- `direction = peer` 的会话**必须**同时记录 `sender_device_id` 与 `receiver_device_id`；
  二者都是 Client，且各自绑定一条控制连接。
- Server 生成 `session_id`，仲裁状态、超时与终止；接收方是位图/临时文件/
  文件级 Blake3/`peer_complete` 的权威。
- 会话绑定**两条**控制连接；任一条断开 → 会话进入中断（见 13 章）。
- 同一 `(sender_device_id, receiver_device_id, file_hash)` 的活跃传输**必须**复用。

### 数据面（规范性）

- **direct**：C1 → C2，复用 07/08 的 UDP/TCP 数据面、symbol/chunk、位图、
  缺失裁决、信用与 K 策略；`session_id` 由 Server 生成。
  `transfer_token` 用于 **peer PROBE/端点确认**，数据包按端点做源地址校验；
  每包 keyed MAC 属于后续安全增强。
- **relay_r2**：S 转发同一会话的数据包；接收方仍按 symbol 记账。
  S 只保有界转发队列，不存整文件；收到/发往两段 leg 的端点、token 与源地址
  必须校验。容量不足时不得建立或切换。
- **transport 切换**：Server **可以**通过 `peer_transport_switch` 在同一会话内
  direct ⇄ relay_r2；`session_id`/方向/generation 不变，接收方位图/临时文件保留。
- **R1**：两段既有会话；Server **必须**建立**临时中转素材记录/授权**，
  使接收方能够合法 `download_start`；完成后回收。`transfer_id` 关联两段结果。

### 控制中继（规范性）

- peer 会话的 `missing_chunks` / `window_update` / `progress_update` /
  `peer_complete` / `reconcile_request` / `reconcile_response` / `complete_ack` /
  `session_pause` / `session_abort` **必须**经 Server 转发到对端（见 06 章）。
- Server **必须**校验发布方是该会话的对应角色；越权按 `ACL_DENY` 丢弃并审计。
- **不得**建立 C↔C 的控制连接；**不得**要求 C↔C 的 `login`。

### 授权（规范性）

- peer 传输**必须**落在 share grant
  `(sender_device_id, receiver_device_id, file_hash, expiry)` 内。
  - **push** 的 `peer_start` 由发送方发起，Server **可以**据此创建/刷新 grant；
  - **pull** 的 `peer_start` 由接收方发起，**必须**命中已存在的 grant
    （由之前的 push 或实现/管理面预置）。
- 未授权：`ACL_DENY`；接收方拒绝：`PEER_DECLINED`。
- 私有素材归属不变；peer 传输不改变 Server 侧归属（R1 的临时素材除外，完成后回收）。

### 持久化（规范性）

- peer 会话元数据**必须**持久化：`session_id` / `direction = peer` /
  `sender_device_id` / `receiver_device_id` / `transport` / `transfer_token` / 参数；
  R1 还**必须**持久化 `transfer_id` 与两段会话 id。
- **不**持久化数据面内容（R2 无存储；R1 由 S 的临时素材承载）。

## 创建规则

1. **session_id 由 Server 生成**
   - Server **必须**保证 `session_id` 在**跨进程重启**后**也不被复用**，
     且在同一时刻**全局唯一**。
   - **`session_id` 的位宽为 u64**（见 06、08 章）。
     32 位空间在会话数达到百万量级时必然出现碰撞
     （生日界：约 2³² 次分配即有 50% 碰撞概率），
     且跨重启复用会让**迟到的旧数据包**命中新会话（见 20 章「重放保护」）。
   - **生成方式（规范性）**：Server **必须**采用**时间有序**的分配方式，
     使「跨重启不复用」成为**构造性保证**而非依赖外部状态。
     推荐结构（Snowflake 式）：

     ```
     | 1 位恒为 0 | 41 位毫秒时间戳 | 10 位机器位 | 12 位同毫秒计数器 |
     ```

     - **机器位**：Server 首次启动时随机生成，并**必须持久化**；
       重启后**必须**沿用同一机器位。
     - **计数器**：同一毫秒内自增，上限 4095；溢出时**必须**等待下一毫秒。
     - **时间戳部分**：**必须**使用单调不回退的毫秒时钟；
       因此进程重启后分配到的 `session_id` **必然大于**重启前的全部取值。
   - 实现**可以**采用其他方案，但**必须**同时满足：
     ①同一时刻全局唯一；②跨进程重启不复用；
     ③**必须**能区分「同一 Server 实例的不同进程」，
     即同一台机器上多个 Server 实例**不得**分配到相同 `session_id`。
   - 冲突后果严重：`session_id` 同时是控制面关联键、UDP 头字段与 TCP 数据面帧字段
     （见 06、07、08 章），串号会导致跨会话数据污染。
2. **同文件正在同步 → 返回现有会话**
   - 活跃会话的判定键为 `(client_id, direction, file_hash)`；先复用同方向活跃会话，不重复创建素材或执行秒传。
   - 返回现有会话时，`upload_accept` **必须**复用既有的 `session_id`，
     并重新下发当前的 `window` / `connection_window` / `chunk_size` / `udp_port`。
3. **已存在完整文件 → 秒传**
   - 仅当该设备已有权读取相同内容（设备自己的素材记录或对其可见的预置记录），且既有文件校验通过时，`upload_accept.file_exists = 1`（bool 真），
     走 10 章定义的秒传路径（**不进入 TRANSFERRING，不产生位图**）。
   - 此处指接收侧跳过数据传输；发送侧仍等待最终回执。仅有其他设备的私有记录时，
     必须与文件不存在时一样返回 `file_exists = 0` 并正常接收、校验；不得凭哈希创建授权记录。
     完成提交时可以在存储层去重，但素材归属与回执必须按本次会话独立处理。
4. **否则新建会话并生成新的 session_id**

## 持久化（规范性）

接收方**必须**持久化以下状态，使其在进程重启或设备重启后仍可恢复：

- **临时文件**（含已写入的数据）
- **两级位图**：块完成位图 + 未完成块的 `u64` symbol 掩码（见 18 章）
- **会话元数据**（`session_id` / `direction` / `chunk_size` / `chunk_count` / `symbol_count` / 临时文件路径）
- **复核轮计数**（见 12 章）：已执行的复核轮次数
- **对帐计数**（见 12 章）：已执行的摘要对帐次数
- **定点重读计数**（见 12 章）：已执行的停滞定点重读次数

- 位图**必须**能写入持久化副本并从该副本恢复；
  持久化格式与存储位置由实现决定。
- 写入与位图更新的**先后顺序**由实现决定，但必须保证：
  位图标记为「已接收」的块，其数据**已经**落在临时文件中
  —— 否则恢复后会把未落盘的块当作已接收，导致空洞永不重传
  （见 13 章「空洞块的补发」）。

## 超时与回收

- **会话活动超时**：会话连续 **60 秒**无控制面交互或数据面活动时，Server 停止并回收
  数据传输。对已接受的下载，Server 是发送方，不能仅凭超时判定 Client 的提交结果；
  必须保留设备绑定、会话标识、方向与结果记录，处理 13 章的迟到回执。未提交的上传
  可终止并清理临时数据；已存在提交意图的先按 13 章恢复提交，不得删除待交付回执。
- **超时层级（规范性）**：控制连接的空闲超时（**30 秒**，见 06 章「心跳与超时」）
  **必须**早于会话活动超时（60 秒）触发。
  即：连接先断开（会话转为**中断**，可恢复），
  随后才由会话超时兜底清理传输资源。
- 客户端在超时前可经 `login` 的恢复列表恢复；超时后不再恢复数据传输，
  但终态回执仍可交付。
- 该阈值对应 19 章的 `TIMEOUT_NO_ACTIVITY`。
- **校验阶段的例外（规范性）**：`VERIFY` / `COMMIT` 期间以大文件哈希或提交为主，
  接收方**必须**通过应答控制面请求维持活动；哈希与提交**不得**阻塞控制循环或心跳
  （见 12 章「校验阶段的活性」）。停滞检测（`TRANSFER_STALLED`）**不**在该阶段评估。
