# OmniBench Agent 工作指南 (`AGENTS.md`)

本文件用于说明 AI Agent 在 OmniBench 仓库各目录中的职责边界、工作流程与操作规范。当前项目处于硬件方案与工程搭建阶段，`software/` 与 `tools/` 尚未展开，**现阶段重点规范 `hardware/` 与 `doc/` 的工作流程**。

---

## 1. 仓库目录结构

```text
OmniBench/
├── AGENTS.md                  # 本文件：Agent 全局与分目录工作规范
├── README.md                  # 项目简介与当前状态
├── doc/                       # 项目文档（英文 kebab-case 命名）
│   ├── development-plan.md    # 开发计划与候选选型基线
│   └── hardware-test.md       # 硬件测试与 EDA CLI 执行规范
├── hardware/                  # 硬件设计与嘉立创EDA工程
│   └── OmniBench/             # .eprj3 文件夹化工程目录
│       ├── OmniBench.eprj3    # 工程索引与元数据
│       ├── eprj3-intro.md     # .eprj3 格式说明
│       ├── sch/               # 原理图源码（.esch2 / .ecfg / .evar）
│       ├── pcb/               # PCB 源码（.epcb2）
│       ├── panel/             # 拼板源码（.epan2）
│       └── exports/           # 网表、BOM、Gerber、STEP、截图等导出产物
├── software/                  # （预留）固件与上位机软件，暂未开始
└── tools/                     # （预留）辅助脚本与工具，暂未开始
```

---

## 2. `hardware/` 目录工作流程

在 `hardware/`（或 `hardware/OmniBench/`）中执行硬件设计、原理图/PCB 操作或导出任务时，遵循以下流程：

### 2.1 工具与环境前置
- **客户端与 CLI**：使用本地已安装的 **嘉立创EDA(专业版)** 命令行 `lceda-pro`（默认安装路径 `C:\Program Files\lceda-pro\lceda-pro.exe`）。
- **参考规范**：
  - 优先遵循本地已安装的 `easyeda-cli` skill（`~/.gemini/antigravity/skills/easyeda-cli/SKILL.md`）。
  - 严格遵循官方 AI CLI 指南：`https://prodocs.lceda.cn/storage/texts/api/guide/cli-for-ai.md`。
  - 工程格式参考 [hardware/OmniBench/eprj3-intro.md](hardware/OmniBench/eprj3-intro.md)。

### 2.2 标准执行步骤
1. **环境检查与信息确认（动手前必做）**
   - 在 `hardware` 目录下执行 `lceda-pro doctor`，确认客户端与端点连接状态正常。
   - 向用户确认目标工程名称（默认 `OmniBench`，对应 `hardware/OmniBench/OmniBench.eprj3`）及本次任务范围后再开始修改。
2. **渐进式查询文档与 API**
   - 若需查询命令或编辑器 API / 文件格式，按 `--search <关键词>` → `--class-name <类名>` → `--method-name <方法名>` 渐进查询。
   - **禁止**一次性导出整个 `doc api` 或 `doc format` 命名空间，避免上下文溢出。
   - 一切命令参数与字段定义以当前安装版本的 `--help` 和 `doc` 输出为准。
3. **执行与校验**
   - 关键命令执行后，必须检查返回值中的 `ok` 字段是否为成功状态。
   - 必须核对磁盘上的实际产物（如 `.esch2` / `.epcb2` 变更、以及 `hardware/OmniBench/exports/` 下的导出文件）。
4. **收尾与汇报**
   - 确认设计变更已保存，并按需关闭会话。
   - 向用户汇报：**工程目录路径**、**导出产物路径**以及**会话关闭情况**。

### 2.3 硬件选型约束
- 修改原理图或 BOM 前，须核对 [doc/development-plan.md](doc/development-plan.md) 中已确认与待确认项；未经确认的器件或参数不得擅自锁定为最终方案。

---

## 3. `doc/` 目录工作流程

- 文档统一使用**英文 kebab-case 命名**（例如 `development-plan.md`、`hardware-test.md`）。
- 硬件选型、架构变更或测试流程调整时，同步更新 `doc/` 下对应文档，保持文档与 `hardware/` 工程状态一致。

---

## 4. `software/` 与 `tools/` 目录（预留）

- 当前两个目录仅保留 `.gitkeep` 占位，待硬件基线与固件/工具需求明确后，再补充对应的 Agent 工作流程、构建与测试规范。
