# harbor测试deepswe & deepseek V4.1 flash模型官方测试结果 & deepswe 官方榜单比较
## 一、三方对比表

| 维度 | **我们：harbor + mini-swe-agent + Docker** | **DeepSeek 官方：pier(+dsh-minimal.patch) + mini-swe-agent + Docker** | **DeepSWE 榜单：pier + mini-swe-agent + Modal** |
|---|---|---|---|
| 框架 | harbor v0.21.0（你 fork，`offline`/`dsh` 分支） | pier 0.3.1 + 10 文件补丁（pin commit `0c802fc0`） | pier > 0.3.0（上游，无补丁） |
| 任务集 | DeepSWE tasks（Harbor task format，可直接 `-p` 读） | 同左，pin deep-swe commit `0b9fabbb` | 同左，v1.1 |
| 后端 | 本地 Docker（`DockerEnvironment`） | 本地 Docker（同左，默认后端） | Modal 云沙箱（gVisor/VM） |
| **Agent 提示词** | **原始 instruction**（[mini_swe_agent.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/agents/installed/mini_swe_agent.py#L650) `augmented_instruction = instruction`） | **额外追加 `RUNTIME_CONSTRAINTS`**（work in `/app`、别动 `/tests`、无网络） | 原始 instruction（无约束） |
| Agent 安装时机 | **运行时** `setup()` 联网装（`curl astral.sh` + `uv tool install mini-swe-agent`），可选你做的 `--agent-deps` 离线包短路 | **构建期**：`install_spec()` 声明式步骤 inline 进 Dockerfile build（补丁只把返回类型放宽为 `AgentInstallSpec \| None`） | 同 pier：构建期 inline（Modal 镜像构建） |
| Agent 自声明出网域 | **无此抽象**。靠 task 级 `NetworkPolicy` + `--allow-agent-hosts` 手工放行 | **有**：`network_allowlist()` 由 agent 自报 LLM 域名 | 同 pier |
| 网络隔断机制 | task 级 `network_mode`(public/no-network/allowlist) + egress sidecar（[network_policy.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/trial/network_policy.py#L105-L118)） | 同 task 级 + agent 级白名单双保险 | 同 pier |
| **IPv6 sysctl 修复** | **无**（grep `disable_ipv6` 零命中） | 有：`net.ipv6.conf.all.disable_ipv6=0` | Modal 上不存在该缺陷 |
| **CPU clamp 修复** | **无**（grep `GOMAXPROCS`/`NODE_OPTIONS` 零命中） | 有：`GOMAXPROCS`/`CARGO_BUILD_JOBS`/`NEXTEST_TEST_THREADS`/`PYTEST_XDIST_AUTO_NUM_WORKERS`/`NODE_OPTIONS=--require <preload>` | Modal 上不存在该缺陷 |
| mounts 语义 | 本来就是 additive（`BaseEnvironment._mounts` 合并日志挂载+用户挂载） | 原版是**替换**语义 → 补丁改成追加 + `mounts_override` 逃逸 | 同 pier 原版（Modal 无宿主 bind-mount 需求） |
| verifier 模式 | 支持 SEPARATE（[verifier_mode.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/models/task/verifier_mode.py#L24-L64)） | 支持（补丁改的 `mounts_override` 正是 verifier 环境那处） | v1.1 明确使用 separate verifier environment |
| 轨迹/指标 | ATIF-v1.7 + token/cost（[mini_swe_agent.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/agents/installed/mini_swe_agent.py#L634-L644)） | ATIF-v1.7（pier 侧同源转换） | 同 pier |
| 模型接线 | `openai/<model>` + `OPENAI_BASE_URL`/`OPENAI_API_BASE` + `MSWEA_API_KEY` | `deepseek/<model>` + `DEEPSEEK_BASE_URL`/`DEEPSEEK_API_KEY`（litellm 原生 provider） | 同 pier |
| 依赖钉版 | mini-swe-agent + `litellm[proxy]==1.96.2` + `pydantic==2.12.5`（[mini_swe_agent.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/agents/installed/mini_swe_agent.py#L577-L582)） | 由 pier 的 install 步骤决定（未钉同款） | 同 pier |
| 与榜单可比性 | 后端不同 + 无 Docker 修复 → **不可直接比** | 后端同为 Docker 但已修复 + 提示词加约束 → **与榜单不可直接比**，与其自家 dsh 可比 | **榜单自身口径（基准）** |

## 二、要让 harbor + mini-swe-agent + Docker 复现官方结果

### 目标 A：复现 **DeepSWE 榜单**（Modal 口径，无提示词约束）

1. **任务口径对齐**：checkout `deep-swe` 到 `0b9fabbb`，只用 v1.1 任务；确认走 **SEPARATE verifier**（harbor 原生支持，无需改代码）。
2. **提示词保持原样**：**不要**加 `RUNTIME_CONSTRAINTS`——榜单是原版 mini-swe-agent。harbor 当前行为已符合（[mini_swe_agent.py:650](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/agents/installed/mini_swe_agent.py#L650)）。
3. **模型接线改成本地 Docker 可跑的形式**：
   
   ```bash
   harbor run -p <deep-swe>/tasks -a mini-swe-agent \
     -m openai/deepseek-flash \
     --ak reasoning_effort=max --ak cost_limit=0 \
     --ae OPENAI_BASE_URL="$DEEPSEEK_BASE_URL" --ae OPENAI_API_KEY="$DEEPSEEK_API_KEY" \
     --allow-agent-hosts api.deepseek.com \
     -n 32 --no-delete
   ```
4. **断网任务下的 agent 安装**（DeepSWE 任务是 `network_mode = "no-network"`）：
   - 方案一（推荐）：用你已有的 **`--agent-deps` 离线包**（[setup() 短路](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/agents/installed/base.py#L931-L952)）；
   - 方案二：把 agent 预装进任务镜像（对齐 pier 的 build-time inline）。
   - 两者都要给 **agent 阶段**放行 LLM 域名，否则 API 调用会被 egress sidecar 掐掉。
5. **补齐三处 Docker 后端修复**（这是最关键的一步，否则本地 Docker 与 Modal 不同源）：
   - 在 compose 的 `main` service 注入 `sysctls: {"net.ipv6.conf.all.disable_ipv6": "0"}`；
   - 注入 CPU clamp 环境变量 + 挂载 Node preload（覆写 `os.cpus`/`os.availableParallelism`）；
   - 确认 `--mounts-json` 是追加而非替换（harbor 现状已是 additive，需回归验证）。
   - 注入点在 [docker.py 的 `_write_resources_compose_file`](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/environments/docker/docker.py#L465-L483)，与 pier 补丁同位置。
6. **资源配额对齐**：Modal 侧 vCPU/内存与本地 Docker 的 `--cpus` 必须一致，否则 `-n 32` 并发下 CPU 竞争程度不同，成本/步数不可比。
7. **对照组校验**：同一模型分别在本地 Docker 与 Modal 各跑一遍，量化残差；残差可接受后再用 Docker 批量跑。

### 目标 B：复现 **DeepSeek 官方跑法**（Docker 口径）

在 A 的基础上额外做两步：

8. **加回提示词约束**：把 `RUNTIME_CONSTRAINTS` 追加逻辑（work in `/app`、别动 `/tests`、无网络无镜像源）移植到 harbor 的 `BaseInstalledAgent`，并在 `MiniSweAgent.run()` 里调用（与补丁口径一致，两个 agent 都加）。
9. **若同时要跑 dsh-minimal**：还需把 DeepSeek Harness SDK 用**只读 bind-mount** 挂进容器（Modal 只有 `upload_file/upload_dir`，接不住宿主本地目录）+ 实现 runner 的 ATIF 轨迹落盘——**这部分 harbor 无法在 Modal 上做**，这是当初 DeepSeek 只能走 Docker 的原因。

### 硬约束（无法通过改造消除）

- **Modal 不可自托管**（cloud-only，无 on-prem 版），所以"本地 Docker 完全等价 Modal"不成立：底座是 gVisor/VM 沙箱 vs 共享宿主内核，即使补齐上面所有项仍是**近似复现**，不是严格复现。要严格对齐榜单，只能把 harbor 也指向 Modal（harbor 有 [modal.py](file:///d:/group_dev/adapt_harbor/harbor/src/harbor/environments/modal.py)），但那又回到"本地算力不可用"的死结。
- harbor 与 pier 的差异不会消失：harbor 是**任务级 + CLI 级**网络声明，pier 是**agent 自声明**；跨 agent 复用同一任务时，harbor 需要人工维护放行域名清单。

Sources:
- [deep-swe README（datacurve-ai/deep-swe）](https://github.com/datacurve-ai/deep-swe)
- [DeepSWE Leaderboard](https://deepswe.datacurve.ai/)
- [DeepSeek-V4.1-Flash evaluation README](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/evaluation/README.md)
- [DeepSeek-V4.1-Flash dsh-minimal.patch](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/evaluation/dsh-minimal.patch)