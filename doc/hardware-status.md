# OmniBench 硬件当前状态

> 更新日期：2026-12-19。本文记录硬件设计的**进行中状态**，不是已验证 BOM；所有器件均为候选基线，选型依据与待确认项见 [development-plan.md](development-plan.md)。

## 1. 原理图进度

工程：`hardware/OmniBench/OmniBench.eprj3`（单原理图 `Schematic1`，8 个图页）

| 图页 | 状态 | 内容 / 计划 |
| --- | --- | --- |
| `01_Power` | ✅ 已完成（2026-12-14） | 电源管理：国产充放电 SoC + 国产 LDO，输出 5V / 3.3V |
| `02_Core` | ✅ 供电 + IO 标签完成（2026-12-19） | 核心板模组 U3 供电与去耦；IO 标签已全（音频 I2S/I2C、USB1/USB、DSI、CSI、`DISP_RST`/`TP_RST`/`TP_INT`） |
| `03_USB_Dual` | ✅ 完成（2026-12-17） | 双 Type-C：#1 烧录/调试 + 整板 5V 输入，#2 DUT 仅 Host（CC 上拉 + PPTC 限流），D+/D− 均带 ESD |
| `04_Display_Touch` | ✅ 完成（2026-12-19） | YDP430BT009 4.3" MIPI-DSI 屏（30P FPC，屏内触控 I²C）+ MT3608L 背光升压（12.2V/40mA） |
| `05_Camera_MIPI` | ⬜ 空页 | GC2145 2 MP MIPI-CSI 模组接口 |
| `06_Audio` | ✅ 完成（2026-12-16） | 单声道音频链路：麦克风 → ES8311 → NS4150B → 喇叭接口，参考/去耦电容齐全 |
| `07_UART_Debug` | ⬜ 空页 | 4 路 TTL 串口（1 日志 + 3 调试）、ESD 保护、5V 电平转换预留 |
| `08_Sensors_Current_SD` | ✅ 完成（2026-12-19） | AHT20 温湿度 + INA226 高边电流检测（10mΩ 分流）+ microSD（SDMMC 4-bit，GPIO42–48）+ I²C 上拉 |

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

### `03_USB_Dual` 双 Type-C（2026-12-17 新增）

| 位号 | 型号 | 立创编号 | 封装 | 作用 |
| --- | --- | --- | --- | --- |
| J3 / J4 | TYPE-C-31-M-16（韩国韩荣） | C283541 | Type-C 卧贴 16 焊盘 | #1 烧录/调试 + 整板输入；#2 DUT Host |
| U6 / U7 | USBLC6-2SC6_C5250994 | C5250994 | SOT-23-6 | D+/D− ESD 阵列（通流式：IO1/IO2 各一线，VBUS 参考钳位） |
| R2 / R3 | 5.1kΩ | C23186 | 0603 | #1 CC1/CC2 下拉 Rd（UFP 设备口） |
| R4 / R5 | 56kΩ | C23206 | 0603 | #2 CC1/CC2 上拉 Rp → `+3.3V`（DFP 主机口，默认电流档） |
| F1 | SMD2016B150TF 自恢复保险丝 | C269173 | 2016 | #2 VBUS 限流**占位**（保持 1.5A / 跳闸 3A） |
| C25 / C26 | 10µF | C19702 | 0603 | 输入、输出 bulk |

- 拓扑：#1 VBUS → `VIN_5V`（整板 5V 输入，接 01_Power 的充电口）；#2 `+5V` → F1 → `VBUS2` → J4 VBUS。
- 数据链：#1 = `USB1_DN`/`USB1_DP`（GPIO24/25，USB Serial/JTAG，已在 02_Core 标注）；#2 = `USB_DN`/`USB_DP`（高速 OTG 专用对，02_Core 已标注）；两侧都先过 ESD 阵列。
- **待核对**：Type-C 数据脚在符号里只标 `1`–`4`，按 Type-C 标准物理顺序 A6/A7/B7/B6 接成 **1&4=D+、2&3=D−**，需对照 C283541 连接器手册确认（若接反仅影响枚举、不会损坏器件）。
- **待补**：#2 的防反灌 —— 当前 PPTC 只提供过流保护、不阻反向；拿到有源限流开关料号后替换（`searchByProperties` 核对）。

### `04_Display_Touch` 显示与触控（2026-12-19 新增）

**屏**：YDP430BT009（osptek，资料在 `doc/display/`）—— 4.3" IPS_incell、480×800、驱动 IC **ST7102**、接口 **MIPI 2-lane + I²C**、30P/0.5mm FPC、背光 8 LED = **12.2V（10.8–13.6）/ 40mA**、供电 **VDD 3.0/3.3/3.6V**（第 8 页的 2.8V 是功耗测试条件，正常供电取 3.3V）。

| 位号 | 型号 | 立创编号 | 封装 | 作用 |
| --- | --- | --- | --- | --- |
| J5 | 0.5TBQP-30P-1 | C3975120 | FPC 30P/0.5mm 翻盖 | 屏 + 触控排线座（31/32 为屏蔽脚 → GND） |
| U8 | MT3608L（西安航天民芯） | C2932326 | SOT-23-6 | 背光升压 5V → 13.6V（FB=0.6V 恒流） |
| L2 | CKST0502-10uH/M | C9900015114 | SMD 5.7×5.1 | 10µH / 3A 升压电感 |
| D1 | SS310（SMA） | C9900016953 | SMA | 升压续流肖特基 3A/100V |
| R6 | RC0603FR-0715RL（15Ω） | C128059 | 0603 | LED 恒流采样 `0.6V/40mA` |
| C27 | CL10A105KB8NNNC（1µF/**50V**） | C15849 | 0603 | 升压输出（耐压已核对，原 10µF 只有 10V 不可用） |
| C28 / C29 | 10µF / 100nF | C19702 / C30926 | 0603 | 升压输入、屏 VCC 去耦 |

- **网络**：MIPI 6 线 → `DSI_CLK_P/N`、`DSI_DATA0_P/N`、`DSI_DATA1_P/N`（02_Core 已备）；触控 I²C → `I2C_SCL`/`I2C_SDA`；`RSTB`→`DISP_RST`（GPIO28）、`TP_RST`→GPIO29、`TP_INT`→GPIO30；`VCC` 与 `TP_VDD`→`+3.3V`；背光 `BL_VOUT`/`BL_K`。
- **背光拓扑**：`+5V`→L2→`SW_BST`→D1→`BL_VOUT`→LEDA；LEDK→R6→`GND`，U8 `FB` 采样 R6 恒流 40mA；`EN` 接 `+5V` 常亮（**PWM 调光未做**）。
- **FPC 数据脚**：按模组手册 pad 11–18 = CLK/D1/D0 差分对，pad 21 = `RSTB`，22-23 = `VCC`，25/26 = 触控 I²C，27/28 = 触控 RST/INT，30 = `TP_VDD`；NC 脚（3/6/8/9/20/24）按手册悬空。
- **待核对**：U8 的 `OC`（pin6）当前悬空，需对照 MT3608L 手册确认是否要接电阻；背光 EN 目前常亮，需要亮度调节时再改接 GPIO 做 PWM。

### `08_Sensors_Current_SD` 传感器 / 电流 / 存储（2026-12-19 新增）

| 位号 | 型号 | 立创编号 | 封装 | 作用 |
| --- | --- | --- | --- | --- |
| U9 | AHT20（奥松） | C2757850 | SMD | 温湿度，I²C（0x38），40~120℃ / 0~100%RH |
| U10 | INA226AIDGSR（TI） | C49851 | VSSOP-10 | 高边电流/电压/功率监测，I²C（A0/A1→GND=0x40），36V 共模 |
| U11 | TFR0506LX | C54876366 | — | **6 线** ESD+EMI 滤波，正好覆盖 CLK/CMD/D0–D3（通流式，EP→GND） |
| J6 | TF-015（自弹带检测） | C113206 | SMD | microSD 卡座：DAT0–3/CMD/CLK/CD + 4 屏蔽脚 |
| R7 | FRM121WFR010TM 10mΩ ±1% 1W | C7467248 | 1206 | Kelvin 分流电阻，串在 DUT 供电支路 |
| R8 / R9 | 10kΩ | C25804 | 0603 | **I²C SCL/SDA 上拉**（补历史缺口，全总线共用） |
| R10 | 10kΩ | C25804 | 0603 | SD 卡检测 `SD_CD` 上拉 |
| C30 / C31 / C32 | 100nF / 100nF / 10µF | C30926 / C19702 | 0603 | AHT20、INA226、SD 卡座去耦 |

- **电流检测链路**：`03_USB_Dual` 的 F1 输出已改名 **`VBUS_SENSE_P`** → R7（10mΩ）→ `VBUS2` → J4；U10 的 `VIN+`=`VBUS_SENSE_P`、`VIN-`=`VBUS2`、`VBUS`=`VBUS2`，独立测量 DUT 支路电流与母线电压。
- **SDMMC 分配（GPIO42–48，避开 strapping 35–38 与已用脚）**：`SD_CLK`=GPIO42、`SD_CMD`=43、`SD_D0`=44、`SD_D1`=45、`SD_D2`=46、`SD_D3`=47、`SD_CD`=48 —— 已在 `02_Core` 打标签（P4 SDMMC 可经交换矩阵上任意空闲脚）。
- **未接（有意）**：AHT20 的 NC 脚、INA226 的 `Alert`（开漏输出，用到再上拉）、SD 数据线的外部上拉（用主控内部上拉）。

## 3. 校验结果

- **08_Sensors_Current_SD（2026-12-19）**：DRC **0 错误**（仅 `ATTRMATCHCODE` 属性提示 + 工程级 `CHECKFLOATPIN`），无 `SHOWDANDLING`；网表逐脚核对 U9/U10/J6/U11/R7–R10/C30–C32 全部正确（INA226 的 `VIN+`=VBUS_SENSE_P、`VIN-`/`VBUS`=VBUS2；TFR0506LX 12 脚 6 通道成对；R7 串在 VBUS_SENSE_P→VBUS2）；62 个网络。过程中修复 GPIO44/45（SD_D0/D1）两处静默丢段。会话 `close --destroy` 已复核。
- **04_Display_Touch（2026-12-19）**：DRC **0 错误**（仅剩 `CHECKFLOATPIN`：U3 未分配 GPIO + J5 的 NC 脚 + U8.6），`SHOWDANDLING` 已清零；网表逐脚核对 J5（30 脚）、U8、L2、D1、R6、C27/C28/C29 全部正确（`SW_BST` 与 `BL_VOUT` 分离、二极管方向 K→输出、R6=BL_K→GND）；`DISP_RST`/`TP_RST`/`TP_INT` 三网双端贯通（U3.47/48/49 ↔ J5.21/27/28）。过程中修复三处：SW 走线穿 D1 阴极造成短接、C27 漏接地、GPIO30 横线段静默丢段。会话 `close --destroy` 已复核。
- **03_USB_Dual（2026-12-17）**：DRC **0 错误**、1 条 `ATTRMATCHCODE` 属性匹配提示；USB 页**无浮空、无悬空警告**（11 个器件全部接通）；网表逐脚核对 J3/J4/U6/U7/R2–R5/F1/C25/C26 全部正确（Rd 5.1k→GND、Rp 56k→+3.3V、PPTC 串 `+5V`→`VBUS2`、ESD 双端同网）；全项目 48 个网络。会话已 `close --destroy`。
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

1. 已完成 6 个图页（01/02/03/04/06/08）；剩余 2 个（`05_Camera_MIPI`、`07_UART_Debug`）待绘制，其中 `07_UART_Debug` 需先定日志口用 C6 的 UART（模组 pin16/17）还是 P4 的 GPIO37/38。
2. IP5306 充电电流为**自适应**（最大 2.1A），不能外部设定为 1A；若必须精确 1A，换 ETA9640（C2762434，ISET 电阻）。
3. J1 料号为社区伪编号，下单前替换。
4. LDO 从 5V 降到 3.3V 的功耗与温升需在整机功耗预算后复核，必要时改 buck。
5. 整机峰值功耗预算尚未建立，影响 USB-C PD 档位与电源树最终定案。
6. 需取得 `PCBA-ESP32-P4-Core-A` 模组数据手册，核对 `ESP_LDO_VO4`、`CHIP_PU`、`C6_CHIP_PU`、`LAN_OUT` 的外围要求。
7. `03_USB_Dual`：按 C283541 连接器手册核对 Type-C 数据脚 `1`–`4` 的 D+/D− 对应；#2 口防反灌待换有源限流开关（PPTC 仅过流保护）。
8. `04_Display_Touch`：对照 MT3608L 手册确认 `OC`（pin6）接法；背光 PWM 调光（EN 改接 GPIO）与屏的初始化序列/时序待样机验证。
9. `08_Sensors_Current_SD`：**分流电阻 10mΩ 是占位值**，须按 DUT 电压/最大电流/精度重算（计划待办第 3 条）；INA226 是 TI 器件，国产替代待量程明确后比对；INA226 的 `Alert` 悬空。

## 7. 相关文档

- [开发计划与候选选型](development-plan.md) —— 选型依据与状态列。
- [硬件测试与 EDA CLI 执行规范](hardware-test.md)。
- 仓库根目录 `AGENTS.md` §2.2（执行流程）、§2.4（**应用权限与客户端运行状态注意事项**）。
