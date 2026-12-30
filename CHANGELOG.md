# 更新日志（CHANGELOG）

所有对系统的显著迭代都会记录在本文件。格式：版本 → 改了什么 / 为什么 / 怎么验证的。

## 文档 · 训练证据固化：best.pt 内嵌记录导出（2026-12-30）

**做了什么**：新增 `docs/bestpt-training-record.md`（人读：train_args 全量超参 + 120 轮全量指标表 + 12 类类别表）与 `docs/bestpt-train-results.json`（机读同源）。导出方式=零安装 shadow unpickler（本机有 torch 无 ultralytics，替身类解包顶层记录，不装新包、不改动 best.pt）。

**为什么**：原训练输出目录 `runs/detect/lostfound_v8s_ciou` 与数据集 `dataset/final/` 已删除（checkpoint 的 train_args 路标指向它们），毕业论文的测试集 0.654 与 WIoU 消融（0.710→0.060 崩溃弃用）无原始日志文件佐证——checkpoint 是唯一幸存的原始凭证，本批把它固化成可查验文件。

**关键事实（与论文口径互相印证）**：epochs=120 跑满（patience=30 未触发）｜最终 val mAP50=**0.70912**（论文写 0.710）｜数据 `dataset/final/data.yaml`｜run 名 `lostfound_v8s_ciou`（最终选 CIoU，与论文弃用 WIoU 的结论一致）｜12 类（phone/wallet/keys/backpack/suitcase/laptop/campus_card/glasses/notebook/umbrella/bottle/other）｜训练日期 2026-08-04，ultralytics 8.4.98，累计约 37.7h（batch=8/imgsz=640/device=0/workers=0）。

**已知异常如实记录**：第 120 轮 `train/box_loss` 记录值 = Infinity（第 119 轮仍为 0.90751 正常；val/box_loss 全程正常收敛，best 按 fitness 选出自正常轮次）。溢出原因未查（推测与 AMP 训练侧损失聚合有关，不影响验证指标与最终模型）。

**仍缺（如实登记）**：测试集 0.654 的评估输出文件（runs/detect/val 目录 2026-08-29 骨架尚在但已空）与 WIoU 消融轮的日志文件均无幸存副本；产品照片训练集/验证集（10 类）在资产台账（2026-09-28）有录但目录已不在，去向未记录。

## v20 · 上线三件套：图片签名 URL + 备份 + 定时维护（2026-09-28）

背景：企业视角差距分析（联网对照 2026 企业 JD / 面试官信号 / 个保法合规）+ 既有上线瓶颈推演
（六大死点中的速修三件套）——三件都是"真实运营第一天就会出事"的硬伤，本轮一次清账。

### ① /uploads 签名 URL（原 known-tradeoffs C1 清账）

**做了什么**
1. 新增 `app/core/signed_url.py`：出口对 `/uploads/*` 路径附加过期时间 `e` 与 HMAC 签名 `s`
   （24h 有效；**按小时取整**——同一小时内 URL 稳定，浏览器缓存不被每次刷新击穿）；
   密钥复用 JWT_SECRET 但消息加 `uploads-sign:` 域前缀，与 JWT 跨用途隔离。
2. `app/main.py`：无条件 `StaticFiles` 挂载替换为验签路由——路径穿越拦截（resolve 后
   必须仍在 UPLOAD_DIR 内，不存在/越界一律 404 不泄露存在性）、验签失败 403、
   通过才 `FileResponse`（带 `Cache-Control: max-age=1800`，远小于最坏剩余有效期）。
3. 出口收敛在 `schemas/item.py` 两个 `from_model`（LostItemOut/FoundItemOut），
   DB 存储仍是裸路径，签名只在序列化层附加——存量数据零迁移。
4. 明确不做登录态强校验：`<img>` 标签无法携带 Authorization 头，签名 URL 即本场景的
   访问凭证（S3 预签名同思路）；泄露链接 24h 自动失效。

**解决了什么问题**：任何拿到图片路径的人（含演示站零门槛注册者）此前可无鉴权批量拉取
用户照片——失物照片常含人脸/证件，属个保法第 51 条访问控制义务范围。

**怎么验证的**：新增 `tests/test_uploads_security.py` 8 例全绿——未签名/篡改/过期 403、
合法签名 200 字节一致、路径穿越（`%2e%2e` 绕客户端规范化）404、发布接口出口 URL
自动带签名且全链路 roundtrip、签名小时级稳定、非 uploads 路径原样透传。

### ② 备份脚本（此前全项目零备份）

**做了什么**：新增 `scripts/backup.py`——SQLite 走标准库 backup API（在线逐页拷贝，
不直接 copy 活库防 WAL 中间态）；MySQL（compose 生产路径）调 mysqldump（密码经
MYSQL_PWD 环境变量传递，不进命令行防 `ps` 泄露）+ gzip；uploads 打 tar.gz；
`--keep N` 轮转（下限保护 1，防误传 0 清空备份）；`/backups/` 入 .gitignore。

**解决了什么问题**："RPO 无穷大"——磁盘一坏所有用户数据永久消失；服务器侧补一条
cron 即可每日备份（部署清单已有示例命令）。

**怎么验证的**：新增 `tests/test_backup_script.py` 5 例全绿——备份库行数一致、tar 含
文件、keep=1 轮转删旧留新、keep=0 下限保护、**WAL 活库备份一致性**（写入未
checkpoint 的行在备份中完整）。

### ③ 定时维护 worker（此前零定时任务，清理全靠管理员手动）

**做了什么**：新增 `app/services/maintenance_worker.py`（与 recognition_worker 同款
常驻线程模式，零新增依赖；启动延迟 2 分钟避开启动高峰，此后每 24h 一轮）：
1. 激活既有死代码 `purge_expired_im`——过期 IM 会话/消息物理删除（审计日志保留）；
2. 终态（完成/失败）且 finished_at 超 30 天的 RecognitionTask 删除（pending 永不删，防丢任务）；
3. 孤儿图片回收——uploads 里不被任何物品引用（含软删，保守）且 mtime 超 7 天宽限的
   文件移入 `uploads_trash/<日期>/`（可人工恢复，不直接删）；`/uploads_trash/` 入 .gitignore。
4. 明确不动 audit_log：审计是取证链，不进定时清理（写明理由，防后人好心办坏事）。
配置：`MAINTENANCE_ENABLED/MAINTENANCE_INTERVAL_HOURS/RECOGNITION_TASK_RETENTION_DAYS/
ORPHAN_FILE_GRACE_DAYS`（.env.example 已补）；conftest 置 false 与识别 worker 同口径。

**怎么验证的**：新增 `tests/test_maintenance.py` 4 例全绿——过期 IM 会话+消息清理且
未过期保留、终态旧任务删/新任务/pending 保留、孤儿移回收目录（被引用与宽限期内不动）、
连跑两轮幂等。

### 文档同步

- README：路线图第三条勾销（本三件套）；pytest 徽章/亮点/结构 411→486（实测
  484 通过/2 跳过，证据 `审查证据/pytest_v20_full.txt`）。
- `docs/numbers.md`：#1 更新为 486（484/2）+ 新证据文件；旧口径 411/447 入禁用表。
- `docs/known-tradeoffs.md`：原 C1 移入「已清账（v20 三件套）」表，C 区重编号；
  顶部最后更新日期同步。

**全量回归**：484 passed / 2 skipped / 0 failed（151.7s，证据 `审查证据/pytest_v20_full.txt`）；
ruff 全绿。

## 文档 · README 在线体验 + 仓库门面（2026-09-28）

**做了什么**：README 新增「🚀 在线体验」节（演示站 lost.caohaotian.top + 🎲 随机登录
免注册入口 + 自助注册说明 + DEMO_MODE 隐私安全口径）并加入锚点导航；GitHub 仓库
Homepage 字段填演示站；补打 tag v18/v19 并配 Release 摘要（此前 tag 停在 v17，
Release 页空缺）。
**为什么**：v18 专门为面试官做的 DEMO_MODE 演示站在 README 中零曝光（grep 实锤），
"点开就能玩"的第三信号断链；面试官 30 秒动线里最先要看到的就是在线入口。
**怎么验证的**：演示站 HTTPS 实测 200 + 301 强跳；homepage 字段 gh api 回读一致；
Release 两页可访问。

## 文档 · README 呈现升级（2026-09-26）

**做了什么**：仿产品级排版重构 README——新增居中标题区（口号 + 徽章墙 + 锚点导航）、「✨ 功能亮点」速览表（8 条硬数字）、「🙋 常见问题」、「🗺 路线图」、「🙏 致谢」四个新节。
**为什么**：初筛场景（HR/面试官扫 GitHub）需要 30 秒内看到核心数字（F1 78.0 / 411 用例 / 165→18ms / 盲集 57.1）；原正文（它解决什么/核心能力/架构/评测/可观测性/已知取舍）全部保留未删。
**怎么验证的**：所有数字逐项与《对外数字口径表》（唯一数字源）比对一致，未新增未修改任何数字；截图 3 张取自实机演示环境（公示栏 / 我的匹配 / 交接确认，逐张核对无真实姓名、电话、学号等隐私信息），存 `docs/screenshots/`。

## v19 · 开发端口固化：前端 5173 → 5175 + strictPort（2026-09-25）

**做了什么**：`web/vite.config.ts` 开发端口 5173 → **5175** 并加 `strictPort: true`；
`start_site.bat` 同步。原因：RAG 助手占 5174，两项目并行开发端口要互斥且固定；
此前 5173 是 Vite 默认值、无 strictPort，端口被占时会静默漂移，造成"地址变了"的困惑。

**验证**：`npm run dev` 实起确认服务落在 http://localhost:5175。

## v18 · 演示模式（DEMO_MODE）：演示站开放注册 + 管理侧手机号脱敏（2026-09-25）

### 背景

公网演示站（lost.caohaotian.top）原本只有种子演示账号可用——注册必须短信验证码，
而演示环境没有真实短信通道，访客（家人/面试官）无法自助注册体验；同时此前家人用真实
手机号注册过，演示投屏时管理员后台明文展示存在隐私风险。

### 做了什么

1. **`DEMO_MODE` 总开关**（`app/core/config.py`）：只允许 `.env`/代码切换，**无任何前端
   切换入口**；默认 False，真实流程零变化。
2. **注册流程分叉**（`auth_service.register`，schema 层 `UserCreate.phone/sms_code` 放宽为
   Optional，行为分叉收敛在 service 一处）：
   - 演示模式：手机号/验证码可不填——未填自动生成唯一占位号 `demo-<8位hex>`（带碰撞重试），
     跳过 OTP 校验（演示环境收不到短信）；ID 支持中文/数字/字母（`student_no` 唯一约束保留，
     重名 409）；密码沿用 6 位起。
   - 真实模式：两者必填（缺失在 service 层补拦 422，语义与旧版一致）+ OTP 恒时比较原样保留。
3. **管理员用户列表手机号脱敏**（`admin.py list_admin_users`）：演示模式下 `AdminUserOut.phone`
   走 `desensitize_phone`（138****8000），防演示投屏/截屏外泄亲友真实号码；切回真实模式即恢复
   明文取证（复用既有脱敏函数，对 demo- 占位号按短串掩码安全处理）。
4. **公开配置端点** `GET /api/v1/auth/public-config`：只读返回 `{"demo_mode": bool}`（无敏感信息、
   无需鉴权），前端据此渲染，且**只读跟随**——前端没有任何修改该开关的入口。
5. **前端**：注册页演示态（隐藏手机号/验证码输入，提示"当前为演示状态，无需手机号和验证码"、
   ID 框提示"中文、数字、字母均可，不可重复"、密码提示"演示状态选择最简单密码即可"、校验规则
   computed 动态切换）；管理页用户列表加**注销/恢复**操作列（对接安检期已落地的
   `POST /admin/users/{id}/ban|unban`，此前有接口无按钮）、合规提示与手机号列标题随演示态切换。
6. `.env.example` 补 `DEMO_MODE` 行（服务器演示站设 true）。

### 怎么验证的

- 新增 `tests/test_demo_mode.py` 9 例：免手机号注册+占位用户可登录 / 中文 ID / 重名 409 /
  占位号唯一 / 真实模式缺字段仍 422（行为不回退）/ public-config 两态 / 管理员列表演示态脱敏
  （真实号码不出现在响应）+ 真实态明文（取证能力不回退）。
- 全量回归 **447 passed / 2 skipped / 0 failed**（119.7s，含并行在途用例）；前端
  `vue-tsc + vite build` 通过（770ms）。

### 部署口径

服务器 `.env` 追加 `DEMO_MODE=true` 后重启即生效；切回真实运营时改 false 重启，注册恢复
短信 OTP 流程、管理员恢复明文。

## v17 · 工程化补强六项（2026-09-25）

### ① 评测脚本进 CI 门禁

**做了什么**
1. `evaluation/run_eval.py` 新增 `--fail-under <阈值>` 参数：所选数据集 F1（百分数）低于阈值时退出码 1，风格与既有 `--out`/`--force` 一致；判定逻辑抽为可单测的 `check_gate()`（等于阈值=通过，1e-9 浮点容差）。
2. 门禁阈值单一事实源：`app/core/config.py` 新增 `EVAL_FAIL_UNDER = 76.0`（= 主集 F1 78.0 − 2pp 容差），`--fail-under` 缺省取它，workflow 里不散落魔法数字。
3. `ci.yml` 后端作业新增 **Eval gate** 步骤（置于 pytest 之前，秒级快速失败）：跑主集 40 对，F1/召回率写入 `$GITHUB_STEP_SUMMARY`。
4. **红线落文件**：盲集 `dataset_blind.json` 不挂进常规 CI（每 commit 都跑会被「跑熟」失效）——workflow 注释与 run_eval docstring 双处声明，仅打 tag 时人工跑并归档。

**解决了什么问题**
匹配引擎精度劣化此前只能靠人肉记得跑评测发现；现在任何让主集 F1 跌破 76 的提交会被 CI 直接挡下，且门禁阈值收敛到 config 单点可调。

**怎么验证的**
- 新增 `tests/test_eval_gate.py` 6 用例全绿（单元级判定 4 条 + 子进程真实退出码 2 条）。
- 阈值 99 阻断实证（执行指令①验收项）：`python evaluation/run_eval.py --fail-under 99` → **退出码 1**，输出 `[门禁不通过] F1 = 78.0% < --fail-under 99`（证据 `审查证据/eval_gate_fail_under_99_block.txt`）；默认门禁 `--fail-under 76` → 退出码 0（`审查证据/eval_gate_default_76_pass.txt`）。
### ② 压测基线 + 开 WAL + 两库对比

**做了什么**
1. **压测脚手架入库 `evaluation/loadtest/`**（locust，独立 `requirements.txt` 不进 CI）：`seed_loadtest.py`（独立压测库播种：2 用户 / 300 物品 / 2000 候选 / 10000 交接码匹配）、`locustfile.py`（五场景：物品列表 / 发布含同步识别 / 匹配列表 / 交接码验证错码路径 / mixed 读写混合）、`run_one.py`（一条命令复现一个数据点：重置→播种→起服务→压测→收数→统计锁错误）。口径红线见 `evaluation/loadtest/README.md`。
2. **SQLite 开 WAL**（`app/core/database.py` connect 事件监听器，逐连接生效，MySQL 路径跳过）：`journal_mode=WAL` + `busy_timeout=5000` + `synchronous=NORMAL`；配套 `tests/test_sqlite_pragma.py` 3 用例。
3. **两库对比（默认动作）**：同一压测脚本、同一台机器，本机 Docker MySQL 8（3307）跑同五场景。
4. **压测护栏加固**（2026-09-25 事故复盘）：run_one 环境变量强制写入 os.environ + seed 硬护栏（DATABASE_URL 不含 loadtest 即拒绝 drop_all）。

**解决了什么问题**
「要不要迁 MySQL」从猜测变成实测裁决；SQLite 并发写从裸奔变为有 WAL+busy_timeout 兜底；压测可在任意时刻一键复现，数字有据可查。

**怎么验证的**
- **基线 vs WAL（SQLite，10 用户/60s/全场景 0 错误 0 锁错误）**：匹配列表 **52.1→61.3 QPS（p95 180→130ms，-28%）**；发布（含同步识别）**5.4→6.8 QPS（p95 1800→1400ms，-22%）**；交接码验证 **79.8→90.8 QPS（p95 37→17ms，-54%）**；物品列表 90.2 持平（p95 17→13ms）；mixed 持平（瓶颈在 YOLO CPU，非 DB——引出任务④）。
- **SQLite WAL vs MySQL 8（同脚本同机）**：MySQL 全场景落后（匹配列表 42.6 vs 61.3、交接码 65.9 vs 90.8、列表 84.9 vs 90.2、发布 6.0 vs 6.8、mixed 22.9 vs 27.6）。主因：单机部署下 MySQL 每查询一次回环 TCP 往返。
- **迁移决策（已写入 `docs/known-tradeoffs.md` B3）**：单机校园规模**不迁 MySQL**——实测后不迁比没测过硬；MySQL 支持保留，部署形态变化时用同一脚本重裁决。
- 数字入 `docs/numbers.md` #12/#13，复现命令齐备。

### ④ 识别链路异步化

**做了什么**
1. **任务表 `recognition_task`**（Alembic 迁移 0010，HEAD 前移）：`task_type`(yolo/clip) + `status`(pending/running/done/failed) + `retry_count` + `file_hash`（唯一索引幂等键）+ `parent_id`（子任务引用主任务）+ `error`（死信可查）+ `item_type/item_id` 关联物品 + `payload`（clip 的 match_ids）+ 推理结果缓存列；`lost_item/found_item` 补 `recognize_status` 列（存量行默认 DONE，老数据不显示识别中）。
2. **发布接口毫秒级返回**：`publish_lost/publish_found` 不再同步跑 YOLO——落库物品 → 幂等入队（同事务）→ 立即返回（响应含 `recognize_status=识别中`）；发布时类目按「视觉不可用」降级（与权重缺失同路径），worker 识别完成后 `apply_vision_result` 按「名词 → 视觉」优先级重解析类目/补标签/记纠错样本/增量补匹配，最终口径与同步时代一致。
3. **单线程 worker**（`app/services/recognition_worker.py`，lifespan 启动）：条件 UPDATE 原子领取（并发不重复执行）→ FIFO 消费；失败重试上限 3（`RECOGNITION_MAX_RETRIES`）→ failed 死信；启动时把遗留 running 任务复位重跑（崩溃恢复）。**单线程是有意选择**：SQLite 单写者，校园单机诚实规模，不装分布式。
4. **幂等语义**：首图 SHA-256 唯一索引——同一张图全库只推理一次；同哈希重复发布各拿一条子任务（parent_id 指向主任务），完成后复制结果，**同图两次发布 predict 恰好 1 次**。
5. **CLIP 精排迁入任务表**：`BackgroundTasks`（进程重启即丢）→ clip 任务入队由 worker 消费——这是「为什么不用 BackgroundTasks」的实证对比；附带收益：torch 模型加载从此只在 worker 单线程发生，**消除 v17② 实录的主线程 YOLO × 后台 CLIP 并发 load 段错误竞态**。
6. **前端**：物品卡片「AI 识别中…/识别失败」徽标（ItemCard）+ 公示栏/我的发布页有识别中物品时**每 4s 静默轮询**（新组合式函数 `useRecognitionPolling`，上限 15 次自停）；发布成功提示注明「AI 识别中」。
7. 测试环境 worker 线程关闭（conftest），单测直接驱动 claim/process；新增 `drain_recognition()` 助手供存量用例同步等识别完成。

**解决了什么问题**
发布接口被同步 YOLO 阻塞（压测 5.4 QPS / p95 1800ms）；CLIP 后台任务进程重启即丢；同图重复上传重复推理；torch 多线程并发 load 偶发段错误。

**怎么验证的**
- 新增 `tests/test_recognition_async.py` 8 用例：识别中→完成流转、**同哈希幂等（predict 恰 1 次）**、**主任务完成后同图发布即时回填（回归用例）**、**重试上限死信（error 可查 + 物品置失败）**、**并发领取恰好一次成功**、**崩溃恢复（running 复位后跑完）**、CLIP 任务表迁移（按 payload 调精排）、类目/标签/纠错样本回填。全绿。
- **压测实证揪出并修复一个真 bug**：首轮 60s 发布压测（5078 任务全 done）发现 4744 个物品仍停在「识别中」——时间线实查定位为「主任务完成后同图发布的缓存复用路径只复制任务结果、未应用物品」（任务 finished_at=入队时刻、started_at=NULL 铁证）；修复为发布路径同步应用缓存结果，复验 **任务与物品状态 100% 一致（仍 pending=0）**。这正是"压测不是跑个数字"的价值。
- 存量适配：纠错样本断言用例加 drain（语义随异步化迁移，CHANGELOG 声明）；迁移 HEAD 断言 0009→0010；元数据表数口径 12→13（测试纪律 A 类订正）。
- 前端：`vue-tsc` 零错 + vitest 8 passed。
- **发布接口延迟前后实测（回任务②同一压测，10 用户/60s）**：**5.4 → 74.4 QPS（13.8 倍），p95 1800ms → 68ms（-96%），中位 1600ms → 25ms**；0 错误 0 锁错误。证据 `evaluation/loadtest/_results/sqlite_baseline_publish.summary.txt`（改前）vs `sqlite_async_publish.summary.txt`（改后），复现命令见 numbers.md #14。
- 全量回归：`pytest tests/ -q` **426 passed, 2 skipped, 0 failed**（428 收集，139.47s）；附带收益：发布类测试不再各自跑同步 YOLO，**套件时长 325s → 115~140s**；`ruff check app tests evaluation` 0 错误。

### ⑤ 轻量可观测层

**做了什么**
1. **request_id 全链路**（`app/core/observability.py`，纯 ASGI 中间件）：每请求生成/透传 `X-Request-ID`（响应头回写，上游网关值优先）→ ContextVar → logging Filter 注入每条日志行；故障可用一条 id 捞全该请求的访问日志/慢 SQL 告警/报错堆栈。
2. **JSON 结构化日志**：标准库 `logging.Formatter` 实现（不引第三方日志库），`LOG_JSON` 开关切换 JSON/人类可读（均带 request_id）；装配幂等守卫（防 create_app 多次调用清掉 pytest caplog handler）。
3. **自研 `/metrics`**：进程内按 (方法, 路由模板) 聚合请求数/QPS/p95/错误率，耗时样本环形上限 1000 防内存膨胀；采集异常时返回空快照（观测不得拖垮业务）。
4. **慢 SQL 监听**：SQLAlchemy 游标事件，超过 `SLOW_SQL_MS`（默认 100ms）打 WARNING（含耗时/语句摘要/request_id）。
5. **故障演示端点 `/__demo/slow`**（`OBS_DEMO_ENDPOINT=true` 才挂载，默认关闭、生产禁开）：sleep 150ms + 900k 行递归 CTE 真实慢查询；README 附「演示」标注的证据日志与分钟级定位链路说明——**据此简历句允许加「故障可通过 request_id 分钟级定位（附演示）」**。
6. `.env.example` 补 LOG_JSON / SLOW_SQL_MS / OBS_DEMO_ENDPOINT 三项。

**解决了什么问题**
此前线上排查只能看裸文本零散日志，无请求维度串联；无任何指标暴露（连 QPS 都答不上）；慢 SQL 无感知。全部零外部依赖解决（诚实规模：单机项目不装 Prometheus）。

**怎么验证的**
- 新增 `tests/test_observability.py` 9 用例全绿：两次请求不同 request_id、日志行 request_id 与响应头一致（服务端日志断言——客户端侧 httpx 日志不在请求上下文，request_id 合理为 "-"，测试注释说明）、上游 id 透传、JSON 行可解析、/metrics 计数/p95/错误率、慢 SQL 阈值触发与不触发、演示端点开关。
- **真实服务演示实证**（`审查证据/obs_demo_evidence.txt`）：两次 /health 返回不同 request_id（`8e6986603048` / `caf67b107ce4`）；`/__demo/slow` 的 id `5b85684b1c4f` 把「慢 SQL WARNING 166.3ms」与「接口访问日志 319.2ms」串成一条线。
- 简历口径（基础句）：「请求 ID 全链路贯穿结构化日志 + /metrics 暴露 QPS/p95/错误率 + 慢 SQL 日志，零外部依赖」；含演示追加「故障可通过 request_id 分钟级定位（附演示）」。入 `docs/numbers.md` #15。
- 全量回归：`pytest tests/ -q` **435 passed, 2 skipped, 0 failed**（437 收集，129.56s，`审查证据/pytest_v17_task5.txt`）；`ruff check app tests` 0 错误。

### ⑥ 业务漏斗看板

**做了什么**
1. **后端聚合端点 `GET /api/v1/admin/stats/funnel`**（require_admin 守卫，聚合 SQL 全部下推 DB）：发布 → 匹配候选 → 认领 → 交接完成漏斗 + 找回率 + 滞留物品 Top 类别。口径写进 docstring 与前端脚注：候选=历史累计（含终态）、认领=进入过认领流程（完成/认领中/待自取）、完成=按失物去重、找回率=完成失物数/失物发布数、滞留=未解决且未软删失物按类目前 5。
2. **前端 AdminView「数据看板」tab**：五卡片（发布/候选/认领/完成/找回率）+ 纯 CSS 漏斗条形（不引图表库，零依赖原则）+ 滞留 Top 表格；tab 懒加载（首次切看板才请求）。
3. 类型 `FunnelStats` + `adminApi.getFunnel()`。

**解决了什么问题**
管理端此前只能逐条翻匹配记录，答不出「平台整体运转健康度」：多少发布、多少被匹配、多少走到交接、什么东西滞留没人认领。

**怎么验证的**
- 新增 `tests/admin_tests/test_funnel.py` 3 用例：**端点数字与原始 SQL 实查逐项对照一致**（执行指令⑥验收项「数字抽查一致」的自动化形态：发布/候选/认领/完成/找回率/滞留 Top 六项全对照）+ 播种数据业务语义断言（2 失物/4 候选/2 认领/1 完成/找回率 50%）+ 非管理员 403 + 空库全 0 不除零。全绿。
- 前端：`vue-tsc` 零错 + vitest 8 passed。
- 全量回归：`pytest tests/ -q` **438 passed, 2 skipped, 0 failed**（440 收集，见提交说明审查证据）；`ruff check app tests` 0 错误。

### ⑦ 上传类目提示 + 训练数据积累（用户需求，2026-09-25）

**做了什么**
1. **上传区「只识别类目」提示**（拾物/失物两个发布表单）：列出 AI 目前可识别的 11 类（手机/钱包/钥匙/书包/行李箱/笔记本电脑/校园卡/眼镜/笔记本/雨伞/水杯），其余类型请用户在下方「分类」框自行填写；文案常量 `RECOGNIZABLE_HINT_TEXT` 从 `SEED_CATEGORIES` 派生（过滤「其他」——它是降级回退目标不是识别类），单一事实源不复制名字。
2. **训练数据积累路径**（回答"照片与输入的名字配对储存"）：**该配对数据从第一天就在积累**——每次发布照片落盘 `uploads/`、用户填写的 `category_name` 存物品表；v11 数据飞轮（CorrectionSample）额外记录"AI 预标 ≠ 用户最终分类"的纠错对。本次补上最后一环：**导出工具**。
3. **`scripts/export_training_data.py`**：把存量配对一键导出为 YOLOv8 分类训练要求的 ImageFolder 结构（`dataset/<类名>/<lost|found>_<物品id>.<ext>`，文件名可追溯回发布记录）+ `corrections.csv`（纠错样本）+ 每类样本数统计（升序提示先补稀缺类）+ 训练命令与采集建议（每类 ≥100 张）。`--include-other` 控制是否导出「其他」类（默认跳过）。输出目录 `training_dataset/` 已入 .gitignore（数据不进 git）。

**解决了什么问题**
用户不知道 AI 能识别什么、遇到不支持的物品无从下手；配对数据"存了但拿不出来"，训练扩类缺少从积累到训练就绪的通道。

### ⑧ 演示随机登录（用户需求，2026-09-25）

**做了什么**
1. **10 个预置演示账号池**（`app/core/seed.py` `seed_demo_random_accounts`，幂等）：学号/密码均为「1234567」随机组合的 7 位数字，**固定随机种子 1234567** → 账号清单永远可复现；`real_name="演示随机账号"` 作池标记；phone 用 v18 同款占位号。DEMO_MODE=true 时应用启动自动播种。
2. **随机登录端点 `POST /auth/demo-login`**：从池中随机取一个直接签发令牌（无凭据）；**仅 DEMO_MODE=true 可用（false 时 404，生产不暴露）**；每次发放写审计 `demo_random_login` 留痕（无凭据发令牌必须落审计）；限流复用认证档。
3. **前端登录页「🎲 随机登录（免注册）」按钮**（仅演示模式显示）：点一下从池中随机登录直接进入；正常注册不受影响（演示模式依旧免手机号/验证码）。

**解决了什么问题**
演示/答辩场景里观众要自己想 ID 注册一遍才能看系统——现在一键随机进入，10 秒上手；同时保留自助注册，两种路径并存。

**10 个账号清单（固定种子可复现，学号/密码）**
7252751/4566276 · 5423456/5347254 · 4657144/2465241 · 4641161/6766112 · 7621511/2772457 · 3435133/2576152 · 6375554/3115457 · 5713253/1637611 · 6425672/3743233 · 4412363/5743431

**怎么验证的**
- 新增 `tests/test_demo_random_login.py` 4 用例：seed 幂等（连调两次仍 10 个）+ 账号格式（7 位、字符全来自 1234567、学号不重复）+ 固定种子可复现；端点 roundtrip（随机登录 → 令牌调 /users/me 确为演示账号，普通用户不被误选）+ 审计落库；DEMO_MODE=false 时 404 且不播种。
- **端到端实测**：DEMO_MODE=true 起真实服务 → public-config 返回 demo_mode=true → 连续两次 demo-login 随机命中不同账号（4657144 / 7252751）→ 令牌签发正常。
- v18 既有 demo_mode 9 用例零回归（合计 13 passed）；前端 `vue-tsc` 零错 + vitest 8 passed。

### ⑨ 校园同义词词典（用户词典落地，2026-09-25）

**做了什么**
1. **新词典层 `app/services/synonym_dict.py`**（单一事实源）：
   - **等价组 31 组**：v18 前存量 11 组原样迁移（钥匙/水杯/雨伞/书包/校园卡…）+ 新增 20 组校园叫法（用户提供）——伞形态（坨坨伞=折叠伞、弯钩柄=钩形柄、枪型=像枪、武士刀形=刀形柄）、水杯部件（吸管杯=嘬嘬杯、弹跳盖=弹盖）、电子产品（充电宝=充电砖/移动电源、蓝牙耳机=耳机仓/airpods、U盘=优盘）、卡证（校园卡=饭卡/门禁卡/水卡）、包/帽/镜（帆布袋=托特包、鸭舌帽=棒球帽、近视镜）。
   - **俚语探测层**：token 内含俚语子串 → 注入标准词（"像枪一样的短收缩伞"整块长 token → 注入"枪型/折叠伞"）；**标准词自映射**解决动词黏连（"捡到折叠伞一把"黏成一整块 → 候选侧词集同样注入）；高危黏连组明确排除（手机壳/眼镜盒/笔记本电脑 ≠ 手机/眼镜/本子——只整词互查，不做子串）。
2. **match_service 接线**：`_split_attrs` 出口统一过俚语探测（文字/特征/语义标签全维度生效）；中文同义命中**脱离 USE_WORDNET 开关**——本地词典零外部依赖，离线服务器同样享受同义命中（WordNet 英文路径保持开关不变）。
3. **顺带根治一个性能劣化**（实测揪出）：run_eval/打分偶发慢至 372 秒——cProfile 定位为 `_ensure_wordnet` 无条件 `nltk.download`，其内部每进程联网校验包索引，网络抖动即阻塞。修复为两级策略：本地语料 `data.find` 零网络直查；真缺失转 **daemon 线程后台下载**（打分立即回退精确匹配，绝不等待网络，装好后自动升级）。**实测 372s → 1.9s（×3 稳定）**；上一版全量测试中 eval_gate 超时 2 例与 bestpt 偶发失败同为该网络阻塞的受害者，修复后消失。
4. 用户方案中「LLM 结构化提取」「向量检索/重排」评估后**暂不落地**（引付费 API/重构检索架构，违背单机诚实规模），登记 `docs/roadmap_pending.md` 待语料数据攒厚后作为升级方向。

**解决了什么问题**
「枪型/像枪」「坨坨伞/折叠伞」「饭卡/校园卡」这类同一物品的不同叫法互相认不出；整句无标点时特征词藏进长 token 全部失效；评测/打分偶发被 nltk 联网阻塞数分钟。

**怎么验证的**
- 新增 `tests/test_synonym_dict.py` 6 用例：等价组双向互查（含存量组不回归）、俚语子串注入/独立触发/通用词不误伤（"手机壳"不触发"手机"）、俚语标准词防悬空、中文同义脱离 USE_WORDNET、**端到端打分案例**（"枪型伞柄" vs "折叠伞,弯钩柄" keyword 维度得分；"一把坨坨伞" vs "捡到折叠伞一把" token 命中）。
- 三道门禁：主集 **F1 78.0% 持平**（词表只增召回不伤精度，≥76 门禁通过）；ruff 0 错误；全量 **460 passed, 2 skipped, 0 failed**（`审查证据/pytest_v18_synonym_final.txt`）。
- 性能修复实证：run_eval 三连计时 1.9s 稳定（修复前 372s/181s 抖动）。

### ⑩ 颜色与成色（新旧程度）双端优化（用户需求 + 业界调研，2026-09-25）

**做了什么**
1. **成色档位量化打分（核心变更）**：`scoring_refs.py` 新增 `CONDITION_LADDER` 八档梯（全新→99新→95新→九成新→八成新→七成新→六成新→五成新及以下，对齐二手交易行业五档口径）；`state_score` 对两侧都给出档位词的配对改按**档位距离**打分（同档 10 分 → 相邻 8.5 → 差两档 6 → 差三档 3.5 → ≥4 档保底 1）。修复旧口径两处不合理：「全新 vs 八成新」同侧满分（差两档不该等权满给）、「九成新 vs 破旧」一票否决 0 分（连续谱上的合理折旧不该硬冲突）。
2. **档位词补齐**：新侧补 99新/95新/七成新/六成新/五成新；破损侧补 缺件/缺配件（耳机缺仓、水杯缺盖是失物高频形态）。NEW/DAMAGED 强冲突与完好↔破损反义对**保持不变**——硬矛盾仍一票否决，只把"新旧连续谱"从冲突逻辑中剥离。
3. **前端交互重构**（PublishView 拾物+失物双表单）：「成色/状态」混杂单组拆为两区——**「新旧程度（单选）」**8 档（点新档自动替换，杜绝"全新+老旧"自相矛盾录入）+ **「外观状态（可多选）」**9 项（完好与具体缺陷互斥：点"完好"清空缺陷、点缺陷自动移除"完好"，"九成新+有划痕"合理共存）。点选词照旧拼接进 description 参与打分。
4. **颜色评估结论（不做算分改动）**：现有 13 色系 + 邻接色近似分 + 通配词 + 多归属词机制已覆盖搜索所得的业界做法（色系归一≈navy=深蓝的同义归并）；前端 15 色点选+多色组合录入（黑白拼色点黑+白，双归属词命中）已可用。仅保留 desc-tip 文案引导，不动算分避免评测波动。

**解决了什么问题**
"丢时全新、找回时八成新"被判同源满分（档位差异被抹平）；"丢时九成新、被捡到时显旧"被一票否决 0 分（合理折旧被硬冲突）；发布页能把"全新"和"破损"同时点上（录入自相矛盾）；"七成新"等中低档位无法表达。

**怎么验证的**
- 新增 `tests/test_condition_grade.py` 7 用例：档位提取（含缺陷词非档位）、距离矩阵全档位、state_score 集成（距离分/同档满分/单侧无档回退）、**混合场景回落**（{"全新","脏"} vs {"全新"} 不因距离 0 给满分，"脏"照常参与比例扣分）、存量反义组行为不变（完好↔破损 0+信号、中性分 3）、NEW/DAMAGED 强冲突保留（五成新+破损 合理共存不触发）、新档位词自然语言抽取（"键盘99新"/"水杯七成新"）。
- 存量测试 3 例**有意行为变更**随带订正（测试纪律 A 类，均注明 v18）：`test_state_conflict_and_partial_hit`（新旧组退出反义冲突改距离分，混合场景回落比例逻辑；冲突意图改由完好↔破损守护）、`test_same_grade_hits`（相邻档 8.5 替代满分）、`test_grade_conflicts_with_old`（距离保底 1.0 替代一票否决）。
- 三道门禁：主集 **F1 78.0% 持平**（档位变更未伤评测精度）；ruff 0 错误；全量 pytest **467 passed, 2 skipped, 0 failed**；前端 vue-tsc 零错 + vitest 8 passed。

**怎么验证的**
- 新增 `tests/test_export_training_data.py` 3 用例：类目名目录清洗、完整导出流程（统计口径/ImageFolder 结构/来源可追溯文件名/纠错 CSV 逐字段）、`--include-other` 行为。全绿。
- 真实环境端到端：对 dev.db 实跑导出（5 件演示物品无真实首图 → 如实跳过 5，不崩溃），产出目录结构与统计输出符合设计。
- **顺带修复**：dev.db 重建时用的 create_all，缺 v17④ 的 `recognize_status` 列导致 ORM 查询报 `no such column`——补跑 `alembic upgrade head`（→ `0010_recognition_task`），迁移 inspector 幂等判断在真实库上验证通过。**流程要点：重建 dev 库后必须跑 Alembic 迁移到 head，create_all 只保证旧表结构。**
- 前端 `vue-tsc` 零错 + vitest 8 passed；全量回归见提交说明。

### ③ 依赖扫描 + 锁文件

**做了什么**
1. **CI 依赖扫描双门禁**（`ci.yml`）：后端 `pip-audit`（环境审计，已知漏洞即失败）+ 前端 `npm audit --audit-level=high`（high 及以上阻断）。
2. **requirements.lock**（pip-compile 冻结，243 行）：CI 安装从范围约束改为 lock 精确版本（可复现构建）；`requirements.txt` 保留范围约束作上游源，升级流程＝改 requirements.txt → `pip-compile requirements.txt -o requirements.lock --allow-unsafe` 再生成。生成时曾自动写入本机镜像源行，已剔除并注明理由（镜像源是本机加速配置，不属于构建事实源；CI 用官方 PyPI）。
3. **漏洞清零动作**：
   - 前端：`npm audit fix --force` 跨大版本升级 **vite 5.4→8.3.1、vitest 2.1.9→5.0.1**（vitest 自带 CRITICAL、vite 自带 HIGH）+ brace-expansion/nanoid/postcss 非破坏修复，**8 漏洞（1C/3H/4M）→ 0**；
   - 后端：**nltk 3.10.0→3.10.3**（35 个 PYSEC → 剩 1）。
4. **显式豁免登记**：`pip-audit --ignore-vuln PYSEC-2026-3740`——nltk 3.10.3 已是最新、该漏洞上游暂无修复版本；本项目仅用 WordNet 同义词表（本地数据文件），修复发布后移除豁免（CI 注释写明）。torch/CLIP 为本地索引/git 包，pip-audit 自动跳过（不影响退出码，如实记录）。

**解决了什么问题**
依赖带 1 个 critical + 6 个 high 漏洞无人知晓；构建不可复现（范围约束漂移）；漏洞修复后再发版无守门机制。

**怎么验证的**
- 前端：升级后 `vue-tsc` 零错 + vitest **8 passed** + `vite build` 成功 + `npm audit --audit-level=high` **0 vulnerabilities**（退出码 0）。
- 后端：`pip_audit --ignore-vuln PYSEC-2026-3740` 退出码 **0**（`审查证据/pip_audit_gate_local.txt`）；nltk 升级后全量 pytest 无回归（数字见下）。
- lock 可复现性：lock 与实测环境同源生成（含 CLIP 锚定 commit、torch CPU 版本），CI 首次以 lock 安装跑绿即为最终验证（见 GitHub Actions）。

- 全量回归：`pytest tests/ -q` **418 passed, 2 skipped, 0 failed**（420 收集，325.16s，`审查证据/pytest_v17_task2_retry.txt`）；`ruff check app tests` 0 错误。**如实记录一次偶发段错误**（首跑 139 退出码，`审查证据/pytest_v17_task2.txt`）：torch 2.7.1 在 Windows 上主线程 YOLO 与后台线程 CLIP JIT load 并发的既有竞态（与本次改动无关，venv 环境未变），重跑即绿；v17④ 把 CLIP 迁入单线程 worker 后该竞态面自然消除。

## 审查 P2 长期项（2026-09-24）· 盲集实物 + 依赖治理 + 包体减半 + 面试防御文档

**做了什么**
1. **盲测集实物**：`evaluation/dataset_blind.json`——12 对全新实例（6 正 6 负，覆盖六类召回/六类压制场景），标注后**即冻结**、从未参与任何调参；`_meta` 内置使用协议（每大版本跑一次、据此回调参即失效）。
2. **MySQL 生产路径进 CI**：backend 作业挂 mysql:8.0 service（root 空密码 = db_tests 候选凭据第一优先），`tests/db_tests` 建表用例从「本地有 MySQL 才跑」变为 CI 实跑。**首次实跑即暴露陈旧断言**：`test_mysql_init_db_creates_10_tables` 仍断言 11 张表（v15 加 match_exclusion 后应为 12，本地无 MySQL 一直 skip 从未暴露）——口径订正为 12 并统一函数名/docstring（测试纪律 A 类：陈旧期望订正，非断言弱化；EXPECTED_TABLES 与 metadata 断言本就是 12）。
3. **依赖治理**：CLIP git 依赖锁 commit（`@d05afc4`，原 master 随上游漂移）；删除死依赖 passlib（代码直用 bcrypt，grep 全仓零引用）。
4. **Element Plus 按需引入**：unplugin-vue-components + ElementPlusResolver 取代全量 `app.use(ElementPlus)`；CSS 保持全局（ElMessage 等 JS-API 组件样式确定性，取舍记录在案）。
5. **文档三件套**：`docs/deploy.md` 整体重写（剔除 2026-08 本机环境快照，通用化）；新增 `docs/known-tradeoffs.md`（已知技术债与取舍：A~E 五类 15 条 + 已清账对照表）；新增 `docs/numbers.md`（对外数字口径表：10 项核心数字均可两步对账 + 禁用旧数字清单）。
6. `.env.example` 补 `MATCH_NEUTRAL_GAMMA` / `RATE_LIMIT_AUTH_STRICT_PER_MIN`（实际生效但此前缺失），阈值 80→78，停用字段显式标注。

**解决了什么问题**
「评测有乐观偏差」从口头声明变为可量化证据；生产数据库路径首次被 CI 覆盖；构建可复现；主包体积减半；新人/面试官拿到项目后的数字对账与取舍追问全部有单页答案。

**怎么验证的**
- **盲集首跑（冻结后一次）**：F1 **57.1%**（P 50.0/R 66.7，TP4/FP4/FN2/TN2）——与主集 20.9pp 差距即乐观偏差量化；按协议不据此调参，暴露的 4 类误配登记为后续议题（`results-blind-20260924.md`）。n=12 单对 8.3pp，置信区间宽。
- **包体**：主 chunk **1249KB→582KB（gzip 406→195KB，-52%）**；`vite build` + `vue-tsc` + vitest 8 passed 全绿。
- **依赖**：`pip` 侧无新装（passlib 移除/CLIP 仅加锚）；全量 pytest 见下（python 侧行为零改动，仅 security.py 文档串与 requirements）。
- 文档：deploy.md 重写后所有命令与 `.env.example`/compose 逐项对得上；numbers.md 每行数字都指向已存在的来源文件。

## 审查 P1 工程化补强（2026-09-24）· 性能改造 + 安全加固包 + mock 层拆除 + 前端门禁

**做了什么**
1. **匹配列表性能改造**（`routers/match.py` + `match_service.build_match_outs`）：过滤/去重/排序/分页全部下推 SQL（排除池改相关子查询 NOT EXISTS，P1-2 对端隐藏条件全量下推），两端物品改两条 `in_` 批量预取；新增基准脚本 `scripts/bench_match_list.py`（300 匹配场景计时 + SQL 语句计数）。
2. **P1 安全加固包**：兜底 Exception 处理器（统一 500/5001 信封 + 日志）；422 校验错误剥离 `input`（不回显用户输入）；OTP 比对改恒时比较；模拟短信 print → logging；失物/拾物详情补软删+过期过滤（与列表同口径）；IM 会话对方学号脱敏（新增 `desensitize_student_no`）；审计导出补分页（默认每页 200，此前全表 `.all()`）。
3. **演示态 mock 层整体拆除**：删除 mockAdapter/mockData/stores-demo/DemoBanner/utils-demo 五文件封闭集（约 2700 行，占 src 约 30%），断开六个活文件引用边；删 `match.auditLogs` 死接口与 `MOCK_ADMIN_APPLY_CODE='110'` 字面量；`API_ORIGIN` 迁至 request.ts。
4. **前端质量门禁进 CI**：vitest 2.x + jsdom 接入，request.ts 8 条单测；`ci.yml` 新增 web 作业（npm ci + vue-tsc + vitest）；web/Dockerfile `npm install` → `npm ci`。
5. **git tag 补版本锚点**：v13/v14/v15/v15.2b/v16（各版评测结果自此可 checkout 复现）。
6. **并发冒烟**：4 线程并发注册+登录冒烟用例（SQLite 并发提交不死锁、学号不串写）。

**解决了什么问题**
列表页数据量增长线性恶化（N+1 + 全量内存分页）；未预期异常破坏统一信封；用户输入回显；软删物品凭 ID 绕过撤销语义；学号可枚举抓取；审计导出必超时；生产包携带 2700 行死代码与弱码字面量；前端零测试零门禁；版本演进无法 checkout 复现。

**怎么验证的**
- **性能红-绿对照（bench_before/after_20260924.txt，300 匹配 × 10 轮均值）**：
  page_size=20 平均 **165.0ms → 18.0ms**、每请求 SQL **630 → 5 条**；
  page_size=200 平均 **256.2ms → 68.7ms**、SQL **829 → 5 条**；
  行为等价：test_mymatch_top10 + test_match + test_flow_v3 共 **64 用例零回归**。
- **安全包红-绿对照（p1tests_red/green_*.txt）**：新增 7 用例先跑 **6 failed**（并发冒烟本应过）→ 修复后同批 **68 passed**（含 errors/auth/soft_delete/admin_export/admin_tests/flow_v2 相邻套件）。
- **前端**：`vue-tsc` 零错；vitest **8 passed**；`vite build` 通过；全 src mock 关键词零残留（约 -2860/+1091 行）。
- **全量 pytest**：**409 passed, 2 skipped, 0 failed**（411 收集，288.95s，退出码 0；pytest_full_after_batch2.txt）。**口径变更声明（测试纪律 A 类）**：移除 4 条演示态 mock 镜像测试（`test_v6_mock_*` ×3、`test_f3_17_mock_adapter_*`）——被守护对象 mockAdapter/mockData 已按本版决策整体删除，属"功能删除随带测试删除"，非断言弱化；exclude_resolved 等真实行为由同文件 client 级用例继续守护且全部通过。
- git tag v13→v16 已推送 origin，`git checkout v16 && python evaluation/run_eval.py` 可复现当版评测。

## 审查 P0 修复（2026-09-24）· CI 转绿 + 令牌类型隔离 + 封禁闭环 + 口径对齐

**做了什么**
1. **CI 转绿**：修复 3 处 ruff 报错（`routers/match.py` 未使用变量、`services/brand_dict.py` 未使用循环变量、`tests/admin_tests/test_audit_export.py` 末尾缺换行）——此前 Lint 步失败导致 GitHub Actions 连续红叉，**pytest 步骤从未在 CI 执行到**。lint 清零后暴露第二层病根：CI 用裸 `pytest`，不把仓库根加入 `sys.path`，conftest 导入 `app` 包直接 `ModuleNotFoundError`（run 35948187551；本地裸 pytest 同样复现）——`ci.yml` 改为 `python -m pytest -q`（与本地文档口径一致）。
2. **令牌类型隔离（安全）**：access/refresh 的 JWT payload 增加 `type` claim；`get_current_user` 仅接受 `type=access`，`/auth/refresh` 显式校验 `type=refresh`。堵住「refresh token 当 access token 用」——此前两类令牌 payload 同构且网关不校验类型，登出仅吊销 refresh 的 jti，refresh 在 7 天有效期内仍可调用全部业务接口。
3. **封禁/解封闭环（安全）**：新增 `POST /admin/users/{id}/ban`、`POST /admin/users/{id}/unban`（require_admin 守卫 + 审计 `ban`/`unban`）。此前 deps 每请求校验封禁态但全系统无封禁入口，风控闭环缺失。管理员账号禁封（400）、目标不存在 404、重复操作幂等。
4. **口径对齐**：README 控制集 95.5%→**93.6%**（v16 实测，主动取舍）并补「主集参与调参、无盲集、存在乐观偏差」的诚实声明；「CHANGELOG 记录到 v15.2b」→v16；`config.py` 阈值注释 80→78。
5. **评测脚本防覆写**：`run_eval.py` 默认只打印不写文件；`--out` 显式归档且目标已存在时拒绝覆写（需 `--force`）——此前默认覆写 `results-v13.md` 历史证据（审查中实发，已还原）。

**解决了什么问题**
公开仓库 CI 全红（简历硬伤）、登出形同虚设、封禁死链路、对外数字与实测漂移、历史评测证据可被静默覆盖。

**怎么验证的**
- **红-绿对照（测试纪律）**：新增 7 条测试先跑红（5 failed：refresh 当 access ×1、封禁链路 ×4；2 条配套用例靠既有机制已绿，作纵深防御快照），修复后同批 **51 passed**（`tests/test_auth.py` + `tests/admin_tests/test_admin_ban.py` + `tests/test_v10_admin.py`）；证据：审查工作区 `审查证据-20260924/newtests_red_before_fix.txt` / `newtests_green_after_fix.txt`。
- **ruff**：3 errors → **0**（改前 `ruff_check_20260924.txt` / 改后 `ruff_check_after_lintfix.txt`）。
- **全量 pytest**：**406 passed, 2 skipped, 0 failed**（408 收集，286.89s，退出码 0；改前 399 passed 基线 `pytest_full_20260924.txt` / 改后 `pytest_full_after_20260924.txt`）——净增 7 用例零回归。
- **评测不变**：主集 F1 仍 **78.0%**（P76.2/R80.0，`run_eval_after_20260924.txt`）——打分引擎零改动；评测脚本已不写任何文件。
- **README 用例数**：401→408（collect 实测口径）。
- **断言口径声明（测试纪律 B 类）**：`test_bestpt_model_loads` 与 v12 家族召回 e2e 补「best.pt 权重缺失 → skip」护栏（22MB 本地训练产物不进 git，CI/裸仓无权重；消融实验证实：移走权重后 v12 e2e 本地同样失败——photo_cat 维只能拿缺失档 10 分，归一化 raw 上限 35 < 阈值 78，数学上不可达）。本地有权重时两用例照常真跑，防回归价值不变。
- **CI 首次转绿（历史首次完整跑通 pytest）**：run 35949297402（commit 0bbd6e9）conclusion=**success**——Lint「All checks passed!」+ **404 passed, 4 skipped, 0 failed**（Linux，113.85s；4 skip = MySQL×1 + 真实图×1 + 权重护栏×2，与本地 406+2 的差异全在环境依赖项，口径可对账）。

## v16（2026-09-24）· 安检回归修复：γ 中性分 + 阈值重标定

**做了什么**
- **γ 中性分**（match_service.py）：归一化分子对「失主提供、但候选侧未提及」的文本五维（qty/color/state/place/keyword）按 `γ×满分`（γ=0.5，`MATCH_NEUTRAL_GAMMA` 可调）中性计入——"对方没提到"≠"不符"；候选提到了则照实计分（不符照罚，不虚高）。photo_category（图片证据维）与 time（自有衰减语义）不参与。γ=0 一键回滚。
- **阈值重标定**：`MATCH_THRESHOLD` 80→78——分子口径对称化后分数系统性下移约 4 分，阈值随新分布重标定。

**解决了什么**
- 09-24 归一化口径修复（防"只填类目+颜色=86 分虚高"）把主集 8 条压线正样本拉下阈值，F1 78.0→66.7、召回 80→55 的回归；本版恢复主集 F1 **78.0%**（P76.2/R80.0）且虚高场景不回弹。

**怎么验证的**
- 主集 @78：TP16/FP5/FN4/TN15，与 results-v15.2b.md 逐项一致（`evaluation/results-v16.md`，可复现）；
- 控制集 @78：F1 93.6%（对照 v15.2b 95.5，-1.9pp 为语义修正代价；逐条对照仅 G2-D/G9-C/G10-C 三条边缘负样本翻转，强冲突主样本仍全部压制）；
- 新增 3 条单测：γ 中性分生效 / 候选提及不符不被抬分 / γ=0 回滚（tests/test_match.py）；
- 全量 pytest 396+ 通过（见安检报告）。**已知取舍**：控制集 -1.9pp 与「部分匹配」类场景分数上移（如纯标签用例 40→60，仍远低于阈值），已在用例注释与口径表说明。

## 匹配归一化口径修复 + 交接并发加固 + 死代码清理（2026-09-23，安检复核）

### 改了什么
1. **动态归一化分子分母口径对齐（match_service._evaluate）**：分子从「全部七维之和」
   改为「只累计失主**已提供**维度」——未提供维度返回的 *_MISSING/state 中性分只作展示，
   不再进分子被 k=100/max(W_provided,50) 放大；品牌冲突/状态冲突/数量超供/互斥属性
   四类扣罚全额跟随分子。`MATCH_NORMALIZE=False` 回滚开关保持旧行为（k=1，raw 含缺省分）。
2. **交接 verify 行锁（handover_service.verify）**：查当前轮次行加 `with_for_update`，
   「读-判-写」成为临界区，修复「双方并发验证 → 各自读到对方未验证 → both 双 False →
   status 永卡 VALID → 双方永远收到『你已验证，请等待对方确认』」的交接卡死
   （SQLite 测试库下为 no-op，MySQL 生产为行级互斥）。
3. **感知哈希死代码链整删**：`app/services/perceptual_hash.py` 整文件删除
   （`hamming_sim` 全仓零调用，`image_hash` 算了几万次从未比对）；
   发布链路停止计算/写入 `image_hash`（DB 预留列保留，无需迁移）。
4. **测试库并发隔离（tests/conftest.py）**：测试库文件按进程 PID 隔离
   （`_mvp_qa_<pid>.db`），进程退出自清理——此前固定共享一个库且 import 时先删后建，
   两个 pytest 进程并发互删（实测并发 37 failed / 隔离 0 failed）。
5. **.env 管理员码轮换**：`ADMIN_APPLY_CODE` 由弱码 `110` 换为 6 位随机码。

### 解决了什么问题
- 「失主只填类目+颜色 → 43×2.0=86 ≥80 直接进疑似」的误报放大器（审计 §3.1）：
  同输入现为 80×… 即 40×2.0=80（分子分母同口径）；「仅填类目封顶 40 分」的 config
  注释承诺首次真正成立。
- 双端同时交接确认导致永久卡死、需重新生成码解锁的并发缺陷（审计 §3.4）。
- 死代码与测试卫生：发布热路径每单一次无谓 DCT 计算；测试不可并发 + 4 万个占位图/
  残留库文件的磁盘污染源之一。

### 怎么验证的
- **单元验证（审计原始场景）**：只填类目+颜色 → raw 43 → total **86.0 → 80.0**；
  仅填类目 → total=40.0（与 config 注释「封顶 40 分」一致）。
- **主评测集（40 对）**：P 73.3%→**84.6%**（FP 4→2）、R 55.0% 持平、F1 62.9%→**66.7%**；
  结果归档 `evaluation/results-20260923-normalize-fix.md`（历史文件 results-v13.md 未动）。
- **控制变量集（30 条）**：P/R/F1 = 95.5/95.5/95.5，与修复前完全一致（零回归）。
- **全套件**：398 收集 / **396 passed / 0 failed / 2 skipped**（隔离串行 312 秒，实测退出码 0）（26 处旧口径数值期望
  已按新口径逐一重算更新，行为级断言——阈值守护、信号、不归零——全部未动且全部通过；
  flow_v3 的「total == raw×k」恒等式按新语义弱化为「total ≤ raw×k」上界关系）。

## 安检遗留三连修复 + 卫生扫尾（2026-09-23，卡#8）

### 改了什么
1. **LoginView.vue 删除验证码硬编码兜底（安检 L 级遗留）**：`onSendSms` 中
   `devCode.value = res.dev_code || '123456'` 改为 `res.dev_code ?? ''`——验证码展示
   一律以后端返回为准，前端绝不造码；同步改写提示条文案（去掉「验证码固定为
   123456」表述）；`mockAdapter.ts` 演示模式 send-sms 由固定码字面量改为随机 6 位
   （演示注册本就不校验验证码，展示体验不变）。前端全仓 `123456` 字面量清零。
2. **新增 GET /users/me 本人自查全量出口**：新 Schema `UserMeOut`（`app/schemas/user.py`，
   手机号明文 + 注释约束「仅本人 token 可达」）+ 端点挂在 `app/routers/items.py`
   （与既有 /users/me/items 同处，`get_current_user` 守卫）。「本人自查全量、他人视角
   脱敏」：公开场景（注册/绑手机响应走 UserOut、物品列表/详情不含手机号）不动。
   读现状修正：后端此前**不存在** /users/me 端点（卡面猜测"走了脱敏序列化器"不成立），
   属补建而非改道。
3. **scripts/seed.py `--admin-pwd` 改必填**：删除弱口令默认值 `admin123456`，缺失时
   `parser.error` 报错（EXIT=2）并提示用
   `python -c "import secrets; print(secrets.token_urlsafe(12))"` 生成随机密码；
   docstring 用法示例同步改为 `<随机密码>` 占位。
4. **删除 tests/test_zz_diag.py**（自述"验证完毕即删"的临时诊断文件，卡#2 遗留裁决项）。
5. **tests/test_auth.py 补断言** `test_users_me_self_full_others_masked`：本人
   /users/me 返回明文手机号；注册响应（他人视角 UserOut）保持脱敏形态；无 token 401。
6. **README 用例数修正**：395 → 398 个用例（398 = 399 − 2 诊断 + 1 新增，collect-only
   实测口径；396 passed + 2 skipped）。

### 为什么
卡#3 安检报告 3 条遗留（前端验证码硬编码兜底、/users/me 自查出口、--admin-pwd 默认
弱口令）+ 卡#2 遗留卫生项（临时诊断文件）+ 卡#6 发现的 README 数字出入，用户授权
"修到底"。定性说明：`'123456'` 兜底在生产（SHOW_SMS_CODE=False）下会因后端不返回
dev_code 而生效，页面弹出「演示验证码：123456」——后端真码为 secrets 随机 6 位，
填 123456 注册会被拒，实际危害是生产页挂错误万能码提示并泄漏演示约定，非注册绕过；
但硬编码兜底属安检红线，一律清除。

### 怎么验证的
- `grep -rn "123456" web/`（排除 node_modules/dist）：无匹配；`admin123456` 生产代码
  （scripts/app/web/src）无匹配；
- 代码走查：LoginView.vue 展示条 `v-if="devCode"`，SHOW_SMS_CODE=False 时 dev_code
  缺省 → devCode 留空 → 提示条不显示、验证码框为空，无任何自动填码路径；
- `pytest tests/test_auth.py`：14 passed（含新增断言）；
- seed.py 缺参：`error: --admin-pwd 为必填项（安全要求：管理员禁止使用默认/弱口令）`
  EXIT=2；带随机密码 + 临时 sqlite 库跑通 EXIT=0（dev.db 未触碰）；
- `pytest` 全量串行单进程：**396 passed, 2 skipped, 0 failed**（7m37s），EXIT=0；
- `py_compile`（user.py/items.py/seed.py/test_auth.py）EXIT=0；零 git 写操作；
  变更仅限：web/src/views/LoginView.vue、web/src/api/mockAdapter.ts、
  app/schemas/user.py、app/routers/items.py、scripts/seed.py、tests/test_auth.py、
  README.md、本 CHANGELOG、删除 tests/test_zz_diag.py。

## 同步推理移出事件循环 — 三个 async 路由 to_thread 化（2026-09-23，卡#7）

### 改了什么
1. **`app/routers/vision.py`（POST /vision/predict）**：`get_vision_service().predict(data)`
   改为 `await asyncio.to_thread(get_vision_service().predict, data)`——YOLO 推理移入线程池。
2. **`app/routers/items.py`（POST /lost-items、POST /found-items）**：
   `PublishService(db).publish_lost/publish_found` 两个调用点分别包 `asyncio.to_thread(...)`
   ——发布编排内部的 YOLO 推理 + 感知哈希随之移出事件循环（调用点包裹，符合卡#7 第④条：
   推理入口在 service 且被多处 async 调用时优先调用点 to_thread）。
3. 不动项：CLIP 精排 `reorder_match_ids` 本就是同步 BackgroundTask（Starlette 自动
   run_in_threadpool，已在循环外）；限流/魔数校验等轻量 IO 不动；其余路由本就是同步
   `def`（FastAPI 自动线程池），无需改。

### 为什么
安检 P3 架构：`async def` 路由跑在单线程事件循环上，内部同步执行秒级 YOLO 推理会
阻塞整个循环——期间所有请求（包括登录）都在排队。三处命中点（视觉预识别 1 + 发布 2）
是仅有的 async 路由重活。Session 跨线程安全性：SQLite 已配 `check_same_thread=False`
（database.py），且 to_thread 期间事件循环侧不触碰同一 Session（顺序使用，无并发）。

### 怎么验证的
- 全量 grep `async def`：仅 3 条路由命中重活（vision/predict、lost-items、found-items）；
  其余 async（异常处理器 ×3、body_limit 中间件、lifespan）均为轻量路径，不动；
- py_compile 两文件 EXIT=0；视觉接口回归 22 passed（vision_tests + 白名单 + 发布打标）EXIT=0；
- `pytest` 全量串行单进程：**397 passed, 2 skipped, 0 failed**（7m43s），EXIT=0；
- 不改推理模型与阈值、不动业务逻辑、零 git 写操作；变更仅限 vision.py / items.py / 本 CHANGELOG。

## 考古清理 — 废弃权重/旧公式/配置文档三方对齐（2026-09-23，卡#6）

### 改了什么
1. **config.py 下线三套历史权重 + 旧交接码 TTL（共 14 个字段）**：
   `MATCH_W1/W2/W3/W4`（v2 旧公式）、`MATCH_W_TAG`（v4 containment）、
   `MATCH_W_PHOTO/CAT/TEXT/LOC/TIME/APP/FEAT/OTHER`（flow-v2 五维+旧六维+「其他」特殊路径）、
   `HANDOVER_TTL_MIN`（旧单码模型 30 分钟）。同步把 flow-v2 旧公式注释块改写为
   现行 v2 七维口径的段头说明；`TIME_DECAY_TAU_DAYS` 注释由 [deprecated] 改为
   legacy 兼容说明（它仍被保留的 `time_decay_factor` 使用，见下「为什么」）。
2. **match_service.py 整函数下线 3 个零引用方法**：`photo_sim_factor`、
   `photo_sim_factor_with_bytes`（打分已走 photo_category 维，两函数全仓零调用）、
   `tag_jaccard_factor`（零调用）；随之移除仅为它们服务的两个 import
   （`PerceptualHash`、`clip_service.image_similarity`），并更新模块 docstring 的
   旧公式说明。功能级删除合计约 50 行。
3. **tests/test_match.py**：`test_weights_and_threshold_config` 中 14 行对已删字段的
   存续断言移除（它们本身就是 [deprecated] 兼容墓碑，不是行为测试），
   用例更名 `test_threshold_config`，继续守护 MATCH_THRESHOLD/MATCH_LOW_SCORE/OTHER_CATEGORY_NAME。
4. **`.env.example` 对照 `app/core/config.py` 逐项重写**：删掉 config 不存在或已下线的
   `MATCH_W1..W4`、`TIME_DECAY_TAU_DAYS`、`HANDOVER_TTL_MIN`、`DEFAULT_REGION_CODE`
   （幽灵项：Settings 无此字段，extra=ignore 静默吞掉）；修正语义漂移项
   （`YOLO_COCO_MODEL` yolov8n.pt→best.pt、`YOLO_CONF_THRESHOLD` 0.25→0.12、
   `IM_RETENTION_DAYS` 7→30、`ADMIN_APPLY_CODE` 示例值→留空禁用）；
   补全用户可调对外项（`HANDOVER_TTL_SEC`、三档 `RATE_LIMIT_*_PER_MIN`、
   `REQUEST_BODY_MAX_MB`，卡#3 新增的 `SHOW_SMS_CODE`/`SEED_DEMO`/`JWT_SECRET` 已在，
   另补 `MATCH_LOW_SCORE`/`MATCH_TOP_N`/`MATCH_SUSPECT_MAX`/`MATCH_NORMALIZE`/
   `MATCH_NORM_MIN_WEIGHT`/`MATCH_TIME_TAU_DAYS`/七项 `MATCH_W2_*`、`ADMIN_RETENTION_DAYS`、
   `IM_POLL_INTERVAL_MS`、`UPLOAD_DIR` 注释项）。全部占位符，无真实密钥。
5. **README 算法宣称以代码为准修正**：七维权重表（20/20/15/15/10/10/10）与
   `MATCH_W2_*` 一致，不动；CLIP 表述三处修正——CLIP 不参与打分，仅在发布后台对候选
   做图像相似度精排（写 `clip_sim` 作列表同分 tie-break，见 clip_reorder.py /
   routers/match.py 次排序），避免读者误以为 CLIP 相似度进了匹配分。

### 为什么
安检 P2「AI 尸体现场」：配置里同时躺着五套打分权重（三套已废 + 现行 + 兼容残留）
全标 deprecated 没人敢删；match_service 里旧打分因子与 .env.example 教用户配的参数
一半不存在或语义已变——照 README+example 配出来的行为与文档宣称的不是同一个版本。
git 历史可查所有旧值，旧代码不需要躺在生产里陪葬。删除边界：仅删**全仓零引用**的
字段/整函数；凡有存量测试行为断言引用的（`time_decay_factor`、`tag_containment_factor`、
`color_conflict`、`location_hit_factor`、`keyword_jaccard_factor`、`category_hit`、
`text_match_rate`、`appearance/feature/location_factor` 及 score_detail 旧键映射契约）
一律保留，见卡#6 盘点清单。

### 怎么验证的
- 盘点先行：grep `deprecated|废弃|旧版|legacy` 全量定位 + 每个字段/方法逐个 grep 调用点
  确认零引用才删（清单落 `docs/pipeline/cards/卡6_考古清理.md`）；
- `pytest` 全量串行单进程 0 failed（统计与 EXIT 码见卡#6 验收记录）；
- `grep -rn deprecated app/` 仅剩合理残留（score_detail 旧键映射注释、
  schemas/match.py 契约字段注释），逐条说明见卡#6；
- `.env.example` 每行与 config.py 字段对照表见卡#6；py_compile 通过；
  git status 变更仅限本卡清单；全程零 git 写操作；现行匹配算法零改动。

## IM 会话串线修复 — 第二联系者获得独立会话（2026-09-23，卡#5）

### 改了什么
1. **复用查询加参与者维度（核心，最小修复）**：`app/routers/im.py` `create_session`
   的 found_id「联系」路径，复用条件由「`found_id==X AND status==0`」收紧为
   「`found_id==X AND status==0 AND (lost_user_id==当前用户 OR finder_user_id==当前用户)`」
   （SQLAlchemy `or_`，全程 ORM 参数绑定）。查到**别人的**活跃会话时不复用，为当前用户
   新建独立会话——同一拾物允许多条一对一私聊线（每个失主候选与拾得者各一条）；
   自己与自己历史会话的复用行为不变（回归覆盖）。
2. **参与者字段核实**：`IMSession` 双方参与者为 `lost_user_id` / `finder_user_id`
   （`app/models/im.py`）。match_id 路径不受影响：进入复用查询前已有
   「当前用户 ∈ {lost.publisher_id, found.finder_id}」校验（im.py 既有逻辑），不存在串线。
3. **唯一约束核实**：`im_session.found_id` 仅有普通索引（模型 `idx_im_found` +
   迁移 0003 的 `ix_im_found`），**无唯一约束** → 同一 found_id 多会话本就允许，
   无需迁移，修复直接生效。
4. **测试**：`tests/test_v4_manual_match.py` 新增
   `test_v4_contact_second_user_gets_independent_session`（用户 A、B 先后联系同一拾物 →
   各得独立会话、双方各自发消息 200、互不可见（B 读 A 会话 403 / A 读 B 会话 403）、
   A 再次发起仍复用自己的原会话）。

### 为什么
安检 P1 功能缺陷：发起联系时「复用同一拾物下仍开启的会话」只按 `found_id + status==0`
查询，没有过滤当前用户是否为会话参与者——第二个用户联系同一件拾物时会拿到第一个用户
的会话，随后参与者权限校验永远拒绝（403 死会话），且第二人的联系入口被彻底堵死。

### 怎么验证的
- 双用户场景实测（新增用例，TestClient 全 HTTP 栈）：B 得独立新会话（id 不同、
  lost_user_id=B）；A/B 各自发消息均 200；B→A 会话 403、A→B 会话 403；
  A 复用回归返回原会话 id —— 全部断言通过；
- 既有 IM 回归：`tests/test_v4_manual_match.py` + `tests/test_v3_incremental.py`
  共 18 passed（含门控 403、禁链接 422、审计镜像、增量轮询、非参与者拒绝、双保险）；
- `pytest` 全量：`397 passed, 2 skipped, 0 failed in 458.92s`，PYTEST_EXIT=0
  （串行单进程；较上版 +1 = 本卡新增用例）；
- py_compile（im.py / test_v4_manual_match.py）通过；git status 变更仅限本卡清单；
  全程零 git 写操作。

## 交接码加固 — role 服务端推导 + 错 5 次锁定 + 恒时比较（2026-09-23，卡#4）

### 改了什么
1. **role 服务端推导（核心）**：`app/routers/match.py` `handover_verify` 在既有身份校验
   （user.id ∈ {lost.publisher_id, found.finder_id}）基础上推导 `real_role`，请求体 `body.role`
   降级为对账字段——不一致一律 422（"角色与身份不符"，code 9001）；传给 service 的一律是
   推导出的真实角色。`handover_service.verify` 签名不动（最小改动），语义变为"必然是真实角色"。
2. **错 5 次锁定**：`HandoverCode` 模型新增 `attempts`（Integer NOT NULL DEFAULT 0）列 +
   新迁移 `migrations/versions/0009_handover_attempts.py`（接续 0008，inspector 幂等，
   手写 upgrade/downgrade，server_default 0 兜底存量行）；verify 错码时 attempts+1 并立即
   commit 落库，达 5 次（`HANDOVER_MAX_ATTEMPTS=5`）整行 status 置 2（复用现有 EXPIRED，
   不新增枚举值）；验证入口先查行是否已失效，锁定后明确报"验证码错误次数过多已锁定，
   请双方重新生成交接码"；重新 generate 产生新 seq 行（attempts 归零）天然解锁。
3. **恒时比较 + 顺序**：码比对由 `!=` 改 `hmac.compare_digest`（与同文件邀请码同标准，
   消除时序侧信道双标准）；调整为先查过期、再比对码，错误信息不区分"码对但过期"。
4. **测试正向修正（非凑绿）**：`tests/test_handover_audit.py` 新增
   `test_handover_verify_role_spoof_rejected_422`（攻击路径 422 + 不计尝试次数 +
   不污染 verified 标记 + role 一致正向不受影响）与
   `test_handover_verify_lockout_after_five_wrong_attempts`（错 5 次锁定 + 第 6 次正确码
   亦拒 + DB 断言 status/attempts + 重新 generate 天然解锁）；既有迁移链断言
   （`test_v6_board_filter.py` head、`test_v7_migration.py` 两处 version_num）随链前移
   0008→0009 正向修正。
5. 回填 `docs/pipeline/安检报告.md` L1-9 为已修复（含三项安全验证证据）。

### 为什么
安检 L1 第 9 项阻断（卡#3 移交）：① role 由请求体自报，失主可自报 role="finder" 输入
自己屏幕上的码冒充拾得者，单方刷满双方 verified 把匹配打成 COMPLETED（越权完成交接）；
② 4 位码 1 万组合且无尝试限制，可在线穷举；③ 普通字符串比较存在时序侧信道（双标准）；
④ 先比对后查过期会泄露"码对但过期"信号。原则：角色是身份的属性不是请求的可声明字段、
防穷举上限落在权威存储（DB 行）而非内存、错误信息只给处置指引不给码正确性信号。

### 怎么验证的
- 三项安全验证（独立临时库实跑，等价 curl 证据）：攻击路径 `HTTP 422 {"code":9001,
  "message":"角色与身份不符"}` 且匹配仍认领中；错 5 次后第 6 次正确码 `HTTP 400` 报锁定
  （DB：status=2、attempts=5），双方重新 generate 后验证恢复 200；正向双验证
  both_verified→COMPLETED(2)→失物已解决(3) 全链不变；
- 迁移：`alembic upgrade head` → 0009（PRAGMA 确认 attempts 列）→ `downgrade -1`
  （列删除）→ `upgrade head`（列恢复），三步 EXIT=0；
- `pytest` 全量：`396 passed, 2 skipped, 0 failed in 451.22s`，EXIT=0（串行单进程）；
- py_compile 全部改动文件通过；git status 变更仅限本卡清单；全程零 git 写操作。

## 安全配置与凭据治理 — 安检 L1 五项阻断修复（2026-09-23，卡#3）

### 改了什么
1. **JWT_SECRET 弱默认废除（L1-1）**：`app/core/config.py` 默认值改空串；新增
   `validate_security_config()`（空值 / `dev-` 前缀 / 占位符 → `RuntimeError` 拒绝启动），
   在 `create_app()` 最先调用；本机 `.env` 写入 `secrets.token_hex(32)` 随机新密钥；
   `.env.example` 只留占位符；compose 增加 `JWT_SECRET: ${JWT_SECRET:?}`。
2. **管理员工具码出库（L1-2）**：`ADMIN_APPLY_CODE` 默认 `"110"` 改空串（空=管理员邀请
   通道禁用，启动打 WARNING 说明）；本机 `.env` 保留 `110`（用户"好记"需求，只走环境变量）；
   前端 `MOCK_ADMIN_APPLY_CODE` 核实仅演示 mock 层使用，注明用途不改码。
3. **DEBUG 连坐拆除（L1-3，一个开关只管一件事）**：`ratelimit.py` 移除 `or settings.DEBUG`
   （DEBUG=True 不再豁免限流）；验证码显隐从 DEBUG 解耦为独立开关 `SHOW_SMS_CODE`
   （默认 False，本机 .env 置 True 保留"家人自助注册"）；新增 `SEED_DEMO`（默认 False）
   门控 `scripts/seed.py` 演示账号/示例物品播种（L1-12，指控核实属实）；
   测试基建 conftest 显式声明 `RATE_LIMIT_ENABLED=false` / `SHOW_SMS_CODE=true` /
   随机 `JWT_SECRET` 与 `ADMIN_APPLY_CODE`（测试零字面量凭据）。
4. **compose 收敛（L1-4）**：MySQL 3306 映射改 `127.0.0.1:3306:3306`（redis 6379 同原则）；
   `MYSQL_ROOT_PASSWORD` / `MYSQL_PASSWORD` / `DATABASE_URL` 口令段全部 `${VAR:?}` 环境变量化；
   healthcheck 去除 `-plf` 字面量；顶部 `name: lostfound` 修复中文目录名派生空项目名。
5. **请求体护栏（新增）**：`app/core/body_limit.py` 按 Content-Length 超限 413，
   `REQUEST_BODY_MAX_MB=100`（与上传上限 9×10MB 联动），`main.py` 装配。
6. 配套测试对齐：`test_v13_security_tagging.py` 的 DEBUG 豁免用例改为
   `test_debug_no_longer_bypasses`（新语义反向断言）；`test_auth.py` 验证码用例改为
   SHOW_SMS_CODE 双分支断言。新增 `docs/pipeline/安检报告.md`（L1 第 1/2/3/5/7/8/9/12 项结论+证据）。

### 为什么
安检 L1 五项阻断：弱默认 JWT 密钥、硬编码管理员码、DEBUG 一个开关拖垮限流+验证码两道
防线、compose 将 MySQL 暴露宿主机且 root 口令字面量、演示账号播种未门控。原则：
凭据只走环境变量（源码/示例/测试零字面量）、宁可拒绝启动也不带弱密钥上线、
用户既有使用习惯（验证码页面显示、邀请码 110、DEBUG=True）全部保留。

### 怎么验证的
- fail fast：清空 / `dev-` 前缀 / 占位符三种 JWT_SECRET 启动均 `RuntimeError` 拒绝（EXIT=1）；
  恢复后 `/health` 200；
- 连坐解除：`SHOW_SMS_CODE=false + DEBUG=true` 实启动，send-sms 无 `dev_code`，
  同 IP 第 11 发请求 429（限流在 DEBUG 下生效）；
- `pytest` 全量：`394 passed, 2 skipped, 580 warnings in 453.95s`，EXIT=0（串行单进程）；
- `grep -rn "dev-secret\|\"110\"" app/ --include="*.py"` 清零；`docker compose config` EXIT=0
  （3306 `host_ip: 127.0.0.1` 确认）；py_compile / ruff 通过；服务进程清零；
- 遗留项记录：`/users/me` 全量自查出口缺失、`LoginView.vue:246` dev_code 兜底 `'123456'`
  在生产模式会误导、`scripts/seed.py --admin-pwd` 建议改必填（详见安检报告）。

## 测试复核 — "全量 55 failed"判定为环境假象，双向顺序实测全绿（2026-09-23）

### 改了什么
1. **零代码/零测试改动**（外科纪律：无可修之败，不动测试基建）。
2. 记档订正：`docs/pipeline/cards/卡2_测试隔离修复.md` 写入复现实测证据；本条目如实说明。

### 为什么
上一轮（收尾）记档称"全量 pytest 通过"，随后另一次实测记录为 55 failed / 339 passed /
2 skipped 并初步判为"测试顺序依赖"。本轮按卡 #2 复现取证：同一工作区、项目 `.venv`、
串行单进程，**正序与 42 个测试文件全倒序各跑一轮全量**，均 394 passed / 2 skipped /
**0 failed**；卡面点名 3 个"失败"用例另抽 2 例，单跑 5/5 通过。结论：55-failed 未复现，
最可能是与"被中断的上一派遣"并发运行、进程间互删共享测试库 `tests/_mvp_qa.db` 所致
（与 conftest 注释记载的随机 401/StaleDataError 同源症状）；非业务 bug，亦无顺序依赖。
此前"全量通过与实测不符"的矛盾就此澄清：**通过为真，55-failed 为一次性环境假象**。

### 怎么验证的
- 全量正序：`394 passed, 2 skipped, 580 warnings in 681.00s`，EXIT=0；
- 全量倒序（跨文件顺序全反转）：`394 passed, 2 skipped, 580 warnings in 529.93s`，EXIT=0；
- 单跑抽查 5/5 通过（test_im_send_message_success_and_audit_mirror、test_exclude_batch、
  test_v4_manual_match_requires_owner、test_handover_e2e_and_audit、test_register_login_success）；
- 本轮新增改动仅 `CHANGELOG.md` 本条目与卡 #2 文档（工作区在此前已有收尾卡未提交改动：
  app/main.py、README.md、LICENSE 等，与本轮无关）。

## 收尾 — LICENSE + CORS 收敛 + 仓库清扫（2026-09-23）

### 改了什么
1. 新增 `LICENSE`（MIT，Copyright (c) 2026 CaoHT），README「许可证」一节同步指向。
2. `app/main.py` CORS 收敛：`allow_origins` 由 `["*"]` 收紧为本地前端开发源
   `["http://localhost:5173", "http://127.0.0.1:5173"]`（与 web/vite.config.ts 的 dev 端口
   5173 核实一致）；`allow_credentials / allow_methods / allow_headers` 保持不动。
3. 仓库清扫：删除 `_dbg_v13.db`、`nul`（Windows 保留名残留文件）、`_ccache_backup/`
   （pip 缓存备份）；`deliverables/paper-figs/` 下 3 个下划线开头临时脚本
   （`_scan_shuangduan.py` / `_scan_usecase.py` / `_fix_shuangduan.py`）归档至
   `docs/attic/paper-figs/`。

### 为什么
代码侧收尾：补齐开源许可证；通配符 origin 与 `allow_credentials=True` 同用属 CORS 配置
缺陷（星号会禁用凭据且扩大攻击面）；根目录杂物影响工程观感与检索。

### 怎么验证的
- 全量 pytest 通过（见卡验收输出）；`/health` 探活 200 后进程已杀净；
- `grep '"\*"' app/main.py` 确认 CORS origin 通配符已消失（仅余 allow_methods/headers 的
  方法级通配，属刻意保留）。

## v13 — 安全加固 + 词边界修复 + 匹配评测集（2026-09-07）

### 改了什么

**安全（P0）**
1. API 限流（新增 `core/ratelimit.py`）：固定窗口计数器复用 redis_client.kv（Redis 优先/
   内存兜底），零新依赖；auth 三接口按 IP 10/分钟，发布按用户 10/分钟，预览/识别 30/分钟；
   DEBUG 或 RATE_LIMIT_ENABLED=False 时放行（测试套件依赖豁免）。
2. 图片魔数校验（新增 `utils/image_validator.py`）：JPEG/PNG/GIF/WEBP/BMP 字节层白名单
   + IMG_MAX_SIZE_MB 大小校验（孤儿配置首次接线）；伪装 .png 的文本文件返回 422。

**引擎修复（全部由评测集证据驱动）**
3. 词边界：地点先抽并消费（「图书馆」不再拆出「书」）；名词消费式（「钥匙串」不再重复
   「钥匙」）；「笔记本电脑」入名词典。
4. CAMPUS_RE 老 bug：「捡到一张蓝色的**校园**卡」被整段吞成假校区（连带吃掉颜色/量词）
   → `(?!卡)` 前瞻 + 前缀口语虚词黑名单。
5. 地点 building 级跨侧包含：「学生食堂」vs「食堂」不再 0 分。
6. 状态词否定表达：「无划痕/没有任何破损」不再被当正面状态词。
7. 品牌冲突：双方品牌词无交集 → `brand_conflict` 信号 + raw 扣 10 分（iPhone vs 华为
   此前 86.6 分误配）。

**评测基建**
8. `evaluation/dataset.json`（40 对人工标注：20 正/20 负，含同族/歧义桥/品牌推断/
   同色不同物等难点）+ `evaluation/run_eval.py`（precision/recall/F1 + 逐对判定表）。

### 为什么
上轮评审确认的三大缺口（限流/图片校验/评测集）+ 「图书馆→书」子串误抽取，一次做完；
引擎修复不拍脑袋——先建评测集拿基线（F1 58.8%），每个修复都在评测上验证收益。

### 怎么验证的
- v13 新增 22 用例全过；全量回归通过（含 v10 黄金用例）；
- 评测：**F1 58.8% → 62.9%**（精确率 71.4→73.3%，召回率 50.0→55.0%），逐对比对留痕
  `evaluation/results-v13.md`；阈值扫描确认 80 维持合理（65 分最高 F1 但属放水）。

### 已知局限
4 个剩余误配均为文字天花板（同款不同物需照片区分；成色跨组冲突/量词权重需拍板后调）；
9 个漏配集中在 70~80 分带（前端弱化疑似展示带已覆盖）。

## v12 — 类目家族匹配 + 发布体验重塑（2026-09-07）

### 改了什么

**算法侧（不涉及模型重训）**
1. 新增 `app/services/category_service.py`：类目家族表（11 族 130+ 词）+ 歧义桥。
   - 「银行卡 ↔ 学生证 ↔ 校园卡」等同族不同词的自定义类目，此前类目分 0、召回也不放行；
     现在打分给 **15 分家族档**（介于精确 20 与子串近似 10 之间），召回对称放行。
   - 歧义桥解决「笔记本（本子）vs 笔记本电脑（电脑）」跨族词对。
   - 刻意不用 CLIP/向量语义：中文短词向量阈值不稳 + 推理成本高，词典方案 O(1) 且可复现。
2. `scoring_refs.STATE_WORD_PAIRS` 扩充：成色词（九成新/八成新/九五新 → 归"新"侧）、
   缺陷词（磨损/划痕/掉漆/褪色 → 归"破损"侧），点选录入的词可被既有抽取管线直接命中。

**接口**
3. 新增 `POST /api/v1/tags-preview`：发布前标签预览，与正式发布共用 `TaggingService`
   同一套抽取管线（名词→颜色→地点→品牌→属性），纯只读不落库。

**前端**
4. 发布表单重塑（`PublishView.vue`）：
   - 外观/特征/颜色三栏自由文本 → **一栏描述 + 颜色/成色点选 chips**（录入规范化，
     点选词在提交时并入描述前缀，后端零改动即可命中）；
   - 新增**智能确认卡片**：输入防抖 600ms 实时展示「系统识别到的标签」，用户提交前
     就能看到自己的描述会被如何理解；
   - 后端 `appearance`/`features` 列保留收空值，历史数据兼容。
5. 全局视觉升级（`style.css` 设计令牌）：主色换深青绿 `#0f766e`（含 Element Plus
   衍生色全套），双层阴影，毛玻璃顶栏，页面入场动画（尊重 prefers-reduced-motion），
   焦点环，等宽数字。

### 为什么

- 类目是匹配的门槛维度：同族不同词的组合在 v11 前两端（召回/打分）都漏，是召回率
  最大的一块短板；自定义类目词表外输入恰是用户真实习惯。
- 原表单"描述/外观/特征"三栏在打分引擎里本来就是拼成一整段文本处理的（`_raw_text`），
  分三栏只制造填写负担，不产生信息增量。

### 怎么验证的

- 新增 `tests/test_v12_category_family.py` 16 个用例：家族纯函数 / 打分档位 / 歧义桥 /
  状态冲突语义（完好 vs 磨损冲突、九成新 vs 磨损不冲突）/ 预览接口鉴权与返回 /
  **端到端**：失主"银行卡"能召回拾主"校园卡"。
- 全量回归：**365 passed, 2 skipped, 0 failed**。
- 前端 `npm run build` 通过；浏览器实测（登录→发布页）：chips 点选、成色选中态、
  智能卡片实时抽取（雨伞/黑色/图案:星星/…、iPhone→手机→苹果）全部符合预期。
- 修复一个实测发现的 bug：el-tag 内置过渡动画在内嵌浏览器卡在初始帧导致标签不可见，
  改为自绘胶囊样式。

### 已知局限（下版候选）

- 名词抽取是子串匹配：「图书馆」会误抽出「书」；智能卡片会把这些 quirk 暴露给用户，
  后续可升级为词边界匹配。
- 打分权重（20/15/20/10/15/10/10）仍无评测集支撑，v13 计划先建 30~50 对人工标注
  评测集再调参。
- `尺寸:小` 来自"小缺口"的误抽取（属性抽取器已有行为），暂不处理。

## v14 — 三类强冲突信号 + 控制变量测试集（2026-09-07）

### 改了什么

**引擎（全部由控制变量测试集 30 对证据驱动，曹灏天设计）**
1. 数量非对称冲突：捡到多于丢失（同类）→ 非唯一性冲突信号 + raw 惩罚 20
   （丢2捡1 不能否定同源——轻处理；丢1捡3 才重罚。G4-C/D 92.9→72.9）
2. 新物 vs 破损跨反义组强冲突：全新/完好系 对 破损系 → raw 惩罚 15
   （根因：两词分属不同反义组，原逻辑跨组不判冲突。G5-D 89.9→74.9）
3. 互斥属性冲突：双方描述命中同一互斥组内不同成员词（长柄 vs 折叠）→ raw 惩罚 15
   （G6-C 97.7→81.0，进入人工确认带）

**测试基建**
4. `evaluation/dataset_control.json`：控制变量测试集 30 对（10 组 × 每组 A 基准 + B/C/D 单维度变量），
   曹灏天自主设计——覆盖类目/颜色/数量/状态/地点/关键词/时间/照片/口语化/异常输入
5. `run_eval.py` 新增 `--dataset` / `--out` 参数，多评测集互不干扰

### 为什么

控制变量测试暴露「所有维度只是加分项，没有否决项/强冲突项」——数量不符、状态强冲突
只靠维度内扣分不够。参考品牌冲突先例（信号 + raw 惩罚），以最小改动补三类强冲突。

### 验证

- 控制变量集：G4-C/D 92.9→72.9、G5-D 89.9→74.9（全部压出自动配对带）；其余 24 对零退化
- 原 40 对基准：F1 62.9% → 66.7%（FP 4→2），零误伤真配对

## v15 — 「不是我的」候选排除与重返（2026-09-07）

### 新功能（曹灏天提出并设计交互闭环）

1. **单条排除**：匹配列表每条候选可点「不是我的」→ 进入用户级排除池，从列表隐藏（幂等）
2. **批量排除**：「重新匹配」= 当前一批全部排除 → 重跑召回补位 → 排除后按分数展示下一批
3. **重返匹配池**：排除池中每条可一键恢复（防误判拉回）
4. **自动失效**：候选被解决 / 软删 / 到期 → 排除记录自动失效（查询层过滤，不物理清理）
5. **TOP_N 扩容 10 → 50**；SUSPECT_MAX 同步 50 → 60（疑似撑破保底能力保留）

### 实现

- 新表 `match_exclusion`（per-user × 物品对，唯一约束幂等；排除的是物品对而非 match_id——重算后 match_id 会变）
- 新接口：exclude / exclude-batch / excluded 列表（对端失效自动消失）/ 重返 delete
- 匹配列表与 refresh 响应均过滤排除项；排除是 per-user 视图，不影响对端

### 验证

- 新增 `test_v15_exclusion.py` 6 用例全绿（排除隐藏/幂等/重返/批量/权限/对端无感）
- TOP_N 扩容连锁更新：mymatch top10、v10 切片、flow_v3 保底等 8 处断言适配

## v15.1 — P2 口语化归一化（第一期）：地点数字别名 + 状态缺失中性分

### 改了什么（G9 口语化三连漏配 79.9/66.9/79.9 的归因与修复）

1. **地点数字别名**（tagging_service.LOCATION_ALIASES）：真实用户写「5教401」而非「五教」，
   数字形式教学楼简称归一化缺失 → lost 自身 building 层抽取为空（G9-C 对「5教」无处命中 →
   place 0 分）。补 1教~12教 → 第X教学楼 全量映射。G9-C 66.9→76.9（+10 building 命中）
2. **状态缺失中性分**（scoring_refs.STATE_SCORE_MISSING 0 → 3）：候选未填状态 ≠ 状态不符，
   按 0 分严罚导致「描述弱但同一件」的候选被误杀。G9-B/D 78.9→81.9 进入配对带。

### 为什么

控制变量测试集 G9 组证据：漏配主因不是同义词缺失，而是 ①地点口语数字形式未归一 ②状态
缺失被零分严罚。两者均为小改动大收益。

### 验证（双回归）

- 控制变量集 30 对：G9-B/D 78.9→81.9 进入配对带；G9-C 79.9（信息最少的诚实分，人工确认带）；
  F1 87.2% → 92.7%
  > ⚠️ 口径注记（2026-09-16 复核发现）：这两组数字实测时控制集**只有 27 对**（设计 10 组，
  > 组8 从未提交），故 `87.2% → 92.7%` 是 **27 对口径**下的对比，仍然成立。
  > 2026-09-16 补齐组8 后为 **30 对口径、F1 93.3%**，见文末「数据集规模对齐」一节。
- 原 40 对基准：F1 66.7% → **78.0%**（召回 55% → 80%，v13 遗留同族词漏配大面积治愈）；
  精确率 84.6% → 76.2%（FP 换 FN 的取舍：失物招领场景漏配成本 > 误配成本）

### 遗留（P2 后续）

- 关键词子串部分命中（「星星」⊂「星星图案」当前 0 分）——需防短词滥匹配，单独设计
- 精确率回调：FP 样本回流分析后考虑「图案语境颜色词不进颜色集合」（「金色星星」误抽物品色）

## v15.1 补充 — 前端「不是我的」UI + conftest 清理修复

- 前端 MatchesView：失主待处理候选「不是我的」按钮（确认弹窗）、页头「重新匹配」
  （按失物分组批量排除+逐失物刷新补位）、「排除池」弹窗（按失物选择查看+重返按钮）
- match.ts：excludeMatch / excludeBatch / listExcluded / restoreExcluded 四接口
- conftest：_BUSINESS_TABLES 清理清单补 match_exclusion（v15 遗漏导致跨文件测试
  顺序依赖——v5/v6/v7 组合跑时被残留数据污染，9 个失败）
- 回滚说明（已由下一节取代）：test_match/v10_scoring_v2/v8_qa_independent/flow_v2 四文件的
  golden 断言期望值需按 v14/v15.1 新分数逐个精确更新（+3/+6 模式，STATE_MISSING 0→3 所致），
  盲脚本更新有错位风险已回滚

## v15.1 测试对齐 — 27 处过期断言人工精确订正（2026-09-16）

### 背景

v14/v15.1 引入两类口径演进后，测试套件停在旧期望值上，实跑
`27 failed / 366 passed / 2 skipped`（收集数 395 未变）。性质是**测试落后于代码**
（断言过期）而非代码 bug，故一律改测试、不动打分逻辑。

根因两条，均只影响期望值：
1. `state` 维度在**双方均未填状态**时由 0 改给中性分 3.0 → `raw_total` 整体 +3，
   归一化后表现为 +3.75 / +6（取决于该失物的 `k`）；
2. 用例名与注释里仍写着 v9 五维公式的旧算式（`text = 词集比率 × 40`、"总分 52.5" 等）。

### 订正清单（5 文件 27 处）

- `test_match.py`（13）：40→46、60→66、60.03→66.03、80→86、86.67→90.67 等；
  `test_score_detail_parent_category_dimension` 的 raw 明细补 `state == 3.0` 断言
- `test_v8_qa_independent.py`（4）：用例 A 60→66（raw 30→33）+ 新增 `state==3.0` 断言、
  对照 60→66、用例 B 66.67→71.67（raw 40→43）、用例 C 86.67→90.67（raw 65→68）
- `test_v10_scoring_v2.py`（8）：黄金用例 A/B/C 的 raw 45/69/78→**48/72/81**、
  total 56.25/86.25/97.5→**60/90/100**（C 的 81×1.25=101.25 被 clamp 到上限）；
  逐维表 `state` 0→3；A6 纯图护栏 40→**46**；A8 kill switch 78→**81**
- `test_flow_v2.py`（2）：`text` 18/35→**21/38**、`total` 54.29/78.57→**58.57/82.86**；
  空词集 `text` 0→**3**、「其他」类 20→**26**
- `test_flow_v3.py`（1）：F3-9 **按用例自身「前置条件失效则改语料」的既定约定改语料**，
  而非放宽断言 —— 失主描述补一个候选侧不命中的区分性特征词（`带小熊挂件`），
  `W_provided` 65→75、`k` 1.538→1.333，场景最高分 81.54→**71.28**，
  重新满足「全部非疑似」前置条件，`len(matches)` 回到 `MATCH_TOP_N`=50

### 顺带的语义订正

- `test_flow_v2.py::test_luggage_text_40_over_20_and_total_67_5_over_52_5` 更名为
  `test_luggage_text_compat_view_and_normalized_total`：原名里的 40/20、67.5/52.5 是 v9
  产物，v10 起 `text` 已是兼容视图，旧名会让后来人把它当回归看
- `test_v10_scoring_v2.py::test_a5`：`scores["A"] < MATCH_LOW_SCORE` 改为 `<=` 并加精确值
  断言 —— A 由 56.25 升到**恰好 60.0**，与前端低分阈值重合（前端判定为严格小于
  `score < 60`），A 已不在低分档内而是卡在其边界，属评分口径演进的既有事实，非回归

### 验证

`pytest -q` 全量：**393 passed, 2 skipped**（0 failed，耗时约 9m50s）。

---

## v15.1 数据集规模对齐 — 补齐缺失的组8（2026-09-16）

### 背景

对齐复核发现：控制变量集 `_meta.size` 与 CHANGELOG 三处都写「30 对」，但
`evaluation/dataset_control.json` 实测**只有 27 对**——**组8 整组从未提交**（git 历史证实：
自 v14 引入该文件的首次提交起就是 27 对 + size=30，不是后来丢失的）。

七维打分引擎里，颜色/地点/数量/状态/关键词/时间各有专属组（G2/G3/G4/G5/G6/G7），
**只有 `photo_category`（照片/类目）没有**——组8 正是它的专属组。`_meta` 原文也印证：
「组1C/组8 的『照片有无』在离线评测中测不出（pHash/CLIP 需真实图片字节）」。
即：组8 当初按「照片」设计，因离线不可测而整组未落地。

### 改了什么

**补齐组8 三对（G8-B/C/D）**，以离线可测的 `category_name` 覆盖同一维度的三个档位：

| 对 | 类目关系 | photo_category 档 | 实测分 | label | 判定 |
|---|---|---|---|---|---|
| G8-B | 雨伞 / 雨伞 | 满分档 | 99.9 | 1 | ✅ 配 |
| G8-C | 雨伞 / 遮阳伞（同族不同词） | 近似档 | 91.6 | 1 | ✅ 配 |
| G8-D | 雨伞 / 保温杯（跨类） | 归零档 | 66.6 | 0 | ✅ 不配 |

- 三对共用统一基准 lost（与 G2/G3/G4/G7/G10 同一条），颜色/地点/时间/状态保持一致，
  使差异集中在物品身份上；G8-D 的量词「把→个」随名词自然变化，是附带扰动，已在 note 标注
- `_meta` 补 `revision` 字段记录本次变更，并把 `note_about_photos` 订正为
  「照片有无离线测不出，离线集内该维度改以类目三档覆盖（组8）」

**口径订正（同批复核出）**
- CHANGELOG v14 段「其余 23 对零退化」→ **24 对**（27 − 3 改动的 = 24，原为算术笔误）
- README 主集基线由 `58.8%` 统一为 **62.9%**（与简历一致，且指向可核查的
  `evaluation/results-v13.md`）；补上被漏掉的 v13 归因，并注明 58.8% 起点基线的指标
  存放在 `docs/prd/v13-安全加固与评测集.md`
- README `389 个用例` → **395**；`CHANGELOG 记录到 v15` → **v15.1**

### 验证

- 控制变量集 **30 对**：TP=21 FP=2 FN=1 TN=6，精确率 **91.3%** / 召回 **95.5%** / F1 **93.3%**
  （27 对口径为 90.5% / 95.0% / 92.7%，旧结果留存于
  `evaluation/results-control-v15-27pairs.md` 以便对照）
- 主集 40 对未受影响（本次只改数据集、未改引擎，`results-v15.md` 的 78.0% 不变）
- 组8 三对实测分数与设计预期一致（满分档 > 近似档 > 归零档，跨度 99.9 → 91.6 → 66.6，
  合计 33.3 分梯度），且 G8-D 正确落在阈值下方——说明类目维度确实具备否决力


## v15.2b — code-review 双轴审查修复（精确率回调）

### 修复（双轴审查 evidence）

1. **发布兜底自毁**（硬性）：主发布先 commit 落库，反向匹配失败只回滚匹配记录
   （原兜底在未提交事务上 rollback+refresh 必抛 InvalidRequestError）
2. **状态零命中与真缺失语义拆分**：候选未填状态词 → 中性 3 分；双方均填但零命中 → 0 分
   （修复 v15.1 中性分波及非缺失路径：N10/N16/N18 新晋误配收回）
3. **互斥属性惩罚加重**：15 → 20（G6-C 长柄vs折叠 84.4 仍误配 → 压出自动配对带）
4. **DAMAGED 词集补齐**：开裂/陈旧/老旧（与 STATE_WORD_PAIRS 破损侧同步）
5. **排除接口幂等加固**：并发双击撞唯一索引的 IntegrityError 捕获
6. **演示开关入口移除**：真实模式面向面试官（demo store 保留可回退）

### 验证

- 控制变量集 30 对：精确率 95.5%、F1 95.5%；G6-C 78.8 不配 ✓；四类缺陷全部压出自动配对带
- 原 40 对基准：F1 78.0%（召回 80%）保持，零回退
- 前端 build + vue-tsc 零错误

## v15.2 补丁 — 聚合接口排除泄露修复（用户实测反馈）

- 「我的匹配」聚合接口 /matches 的 as_lost 分支补 MatchExclusion 过滤——
  此前排除项只在单失物列表过滤，聚合视图刷新后"复活"（用户实测反馈）
- 新增防回归测试：排除项在聚合接口同样隐藏、排除池保持可见

## 安检 L2（2026-09-23）
- L2 上线前档本地可跑项全部检查通过（容器非root/固定版本、认证端点独立严限流、日志脱敏、pip-audit 高危0、.dockerignore 补 .env 排除）
