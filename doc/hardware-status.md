# OmniBench 硬件当前状态

> 更新日期：2026-12-15。本文记录硬件设计的**进行中状态**，不是已验证 BOM；所有器件均为候选基线，选型依据与待确认项见 [development-plan.md](development-plan.md)。

## 1. 原理图进度

工程：`hardware/OmniBench/OmniBench.eprj3`（单原理图 `Schematic1`，8 个图页）

| 图页 | 状态 | 内容 / 计划 |
| --- | --- | --- |
| `01_Power` | ✅ 已完成（2026-12-14） | 电源管理：国产充放电 SoC + 国产 LDO，输出 5V / 3.3V |
| `02_Core` | ✅ 供电部分完成（2026-12-15） | 核心板模组 U3 + `+3.3V`/`GND` 供电 + C7/C8/C9 去耦；**IO 网络标签与 GPIO 引脚分配待做** |
| `03_USB_Dual` | ⬜ 空页 | 两个 USB-C：#1 烧录/供电、#2 接 P4 USB HS OTG，含角色识别与 VBUS 开关 |
| `04_Display_Touch` | ⬜ 空页 | 4.3 寸 MIPI-DSI 屏（GC9503）+ GT911 触控 + 背光驱动 |
| `05_Camera_MIPI` | ⬜ 空页 | GC2145 2 MP MIPI-CSI 模组接口 |
| `06_Audio` | ✅ 完成（2026-12-16） | 单声道音频链路：麦克风 → ES8311 → NS4150B → 喇叭接口，参考/去耦电容齐全 |
| `07_UART_Debug` | ⬜ 空页 | 4 路 TTL 串口（1 日志 + 3 调试）、ESD 保护、5V 电平转换预留 |
| `08_Sensors_Current_SD` | ⬜ 空页 | AHT20 温湿度、INA226 电流检测、microSD |

## 2. `01_Power` 电源方案（候选基线）

### 拓扑

```text
输入 5V（接口暂不做，留全局网络 VIN_5V）
   └─> U1 IP5306 VIN ──充电──> 电池 VBAT（J1 PH2.0-2P）
                     SW ── L1 1µH ── BAT（单电感充放电）
   U1 VOUT ──> +5V ──> U2 ME6211 ──> +3.3V
                     CE 经 R1 10k 上拉到 +5V
```

### 选型

| 位号 | 型号 | 立创编号 | 封装 | 作用 |
| --- | --- | --- | --- | --- |
| U1 | IP5306（英集芯） | C181692 | ESOP-8 | 单节锂电充放电 SoC：5V 充电 + 电池升压 5V + 过充/过放/过流/短路保护 |
| U2 | ME6211C33M5G-N（南京微盟） | C82942 | SOT-23-5 | 3.3V / 500mA LDO，输入取 +5V |
| L1 | CKCS4030-1uH/N（岑科） | C5291823 | 4040 | 1µH / 4.14A（Isat 5.26A），接 SW–BAT |
| C1–C5 | CL10A106KP8NNNC（三星） | C19702 | 0603 | 10µF 去耦（VIN / BAT / VOUT / LDO 进出） |
| C6 | 0603B104K500NT（风华） | C30926 | 0603 | 100nF 高频去耦 |
| R1 | 0603WAF1002T5E（厚声） | C25804 | 0603 | 10kΩ，LDO CE 上拉 |
| J1 | PH2.0-2P | ⚠️ C9900095162（社区伪编号） | PH2.0 2.0mm | 电池接口，下单前须替换为真实料号 |

阻容全部 0603，符合本次约束。

### 未做（按要求推迟）

- 5V 输入接口（预留为全局网络 `VIN_5V`，后续放同名电源符号即可接入）。
- LED 电量显示（U1 的 LED1–3）与 KEY 按键，刻意悬空。
- 电池连接器最终选型。

### `02_Core` 主控（2026-12-15 新增）

- **U3 = PCBA-ESP32-P4-Core-A**（立创 **C56143689**，VIEWE 优奕视界）：核心板模组，板载 ESP32-P4NRW32 + ESP32-C6FH4（Wi-Fi 6）、Flash、PSRAM、晶振；封装 `COMM-SMD_80P-L27.0-W27.0-P1.27-JC-ESP32P4-M3`（80P / 27×27 mm / P1.27），符号 80 引脚，**系统库本地可得**（不依赖个人在线库）。
- 已接：`ESP_3V3`（77/78 脚）→ 全局 `+3.3V`；9 个 `GND` 引脚（1/3/7/25/32/41/44/79/80）→ `GND`；C7、C8 = 10µF 与 C9 = 100nF 去耦（0603），均为 `+3.3V` ↔ `GND`；供电来自 `01_Power` 的 `+3.3V` 全局网络。
- 未接（下一步）：全部 GPIO 以及 DSI / CSI / USB / C6-UART 等 IO 的网络标签与引脚分配；`CHIP_PU`、`C6_CHIP_PU`、`ESP_LDO_VO4`、`LAN_OUT` 悬空，须按模组数据手册确认外围要求。

### `06_Audio` 音频（2026-12-16 新增，单声道）

| 位号 | 型号 | 立创编号 | 封装 | 作用 |
| --- | --- | --- | --- | --- |
| U4 | ES8311（顺芯） | C962342 | WQFN-20 | 单声道 codec：MIC 输入 ADC + I2S DAC 差分输出，I²C 配置（CCLK= SCL、CDATA= SDA、CE 定地址） |
| U5 | NS4150B（纳芯威） | C189961 | MSOP-8 | 3W D 类单声道功放，差分模拟输入，VDD 3.0–5.0V（接 `+5V`） |
| MK1 | WMM7027ABSN0-4/TR（韦尔） | C2931972 | LGA-4 | 模拟 MEMS 麦克风，1.5–3.6V，输出经 1µF 入 MIC1P |
| J2 | ZX-PH2.0-2PWZ-Y（兆星） | C22388589 | PH2.0 2P 弯插 | 喇叭接口（真实料号） |
| LS1 | FS-3013（福声） | C482323 | TH ⌀30 | 8Ω 1W 喇叭 |
| C10–C12, C18–C22 | 1µF | C15849 | 0603 | VMID/ADCVREF/DACVREF 参考滤波、麦克风耦合与 MIC1N 交流地、功放 Bypass、OUTP/OUTN 输入耦合 |
| C13, C23 | 10µF | C19702 | 0603 | AVDD、功放 VCC 储能 |
| C14–C17, C24 | 100nF | C30926 | 0603 | DVDD/PVDD/麦克风/功放去耦 |

- 信号链：MK1 →（C18 耦合）→ ES8311 `MIC1P`/`MIC1N` → 差分 `OUTP`/`OUTN` →（C21/C22）→ NS4150B → `SPK_P`/`SPK_N` → J2 → LS1。
- 供电：ES8311 与 MK1 用 `+3.3V`（来自 01_Power），NS4150B 用 `+5V`；`CTRL` 接 `+5V` 上电使能（低电平关断，需要静音时可改接 GPIO）。
- **新增跨页全局网络**：`I2S_MCLK` / `I2S_BCLK` / `I2S_WS` / `I2S_DIN` / `I2S_DOUT`、`I2C_SCL` / `I2C_SDA`、`SPK_P` / `SPK_N` —— 尚未映射到 U3 的 GPIO（随 02_Core 引脚分配一起做）。

## 3. 校验结果

- **06_Audio（2026-12-16）**：DRC **0 错误**、8 条 `SHOWDANDLING` 悬空线端警告（参考电容引出线，外观性质）；网表逐脚核对 U4（21 脚）、U5（8 脚）、MK1/J2/LS1 与 C10–C24 全部正确，四处耦合电容两侧网络已分离（`MIC_RAW`↔`MIC_P`、`AOUT_P`↔`AMP_INP`、`AOUT_N`↔`AMP_INN`、`AMP_BYP`↔`GND`）；截图目视无重叠。会话 `close --destroy` 已复核。
- **02_Core（2026-12-15）**：DRC **0 错误**、4 条警告（U3 一条 `ATTRMATCHCODE` 属性匹配提示 + 未接 IO 的 `CHECKFLOATPIN`）；网表逐脚确认 U3 的 1/3/7/25/32/41/44/79/80 = `GND`、77/78 = `+3.3V`，C7/C8/C9 = `+3.3V` ↔ `GND`；截图目视核对无重叠。会话已 `close --destroy`。
- **01_Power DRC（2026-12-14）**：0 错误；1 条 `CHECKFLOATPIN` 警告 = U1 的 LED1–3 / KEY、U2 的 NC（刻意未接）。
- **01_Power 网表逐脚核对**：7 个网络 `VIN_5V` / `VBAT` / `SW_NODE` / `+5V` / `+3.3V` / `LDO_EN` / `GND` 全部正确，L1 确认接在 SW–BAT 之间。
- **磁盘核对**：`01_Power.esch2`、`02_Core.esch2` 均已落盘；两次会话均 `session close --destroy` 并复核。

## 4. 跨页接口约定

- **全局网络**（其他页直接放同名电源符号即可连通）：`VIN_5V`、`+5V`、`+3.3V`、`GND`。
- **页内网络**：`VBAT`、`SW_NODE`、`LDO_EN`。

## 5. PCB

- `PCB1.epcb2` 与拼板 **完全未开始**，本次仅原理图。

## 6. 待办与风险

1. 完成 `02_Core` 的 IO 网络标签与 GPIO 引脚分配（USB/DSI/CSI/C6-UART 可沿用模组引脚名，音频的 `I2S_*`/`I2C_*`/`SPK_*` 也待映射到 GPIO，需逐外设确认），再绘制其余 5 个图页（03/04/05/07/08）。
2. IP5306 充电电流为**自适应**（最大 2.1A），不能外部设定为 1A；若必须精确 1A，换 ETA9640（C2762434，ISET 电阻）。
3. J1 料号为社区伪编号，下单前替换。
4. LDO 从 5V 降到 3.3V 的功耗与温升需在整机功耗预算后复核，必要时改 buck。
5. 整机峰值功耗预算尚未建立，影响 USB-C PD 档位与电源树最终定案。
6. 需取得 `PCBA-ESP32-P4-Core-A` 模组数据手册，核对 `ESP_LDO_VO4`、`CHIP_PU`、`C6_CHIP_PU`、`LAN_OUT` 的外围要求。

## 7. 相关文档

- [开发计划与候选选型](development-plan.md) —— 选型依据与状态列。
- [硬件测试与 EDA CLI 执行规范](hardware-test.md)。
- 仓库根目录 `AGENTS.md` §2.2（执行流程）、§2.4（**应用权限与客户端运行状态注意事项**）。
