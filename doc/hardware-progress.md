# OmniBench 硬件开发进度

> 更新时间：2026-12-13  
> 工程目录：[hardware/OmniBench](../hardware/OmniBench/OmniBench.eprj3)

---

## 1. 已确认的硬件架构决策（相对初版基线更新）

| 模块 | 已确认方案 | 备注 |
| :--- | :--- | :--- |
| 原理图结构 | 拆分为 8 张功能模块图页（多页原理图） | 已删除原测试页 `P1`（`LM2596S-3.3`） |
| 核心主控（`02_Core`） | 封装好的 `ESP32-P4` 模组（内部已集成无线）+ 基础外围滤波/按键/测试点 | 取消独立无线模组图页（原 `09_Wireless_Opt`） |
| 电源（`01_Power`） | 重新设计系统电源树 + 独立 DUT 供电支路（限流与防反灌） | 原测试电路已清除 |
| 双 USB（`03_USB_Dual`） | USB-C #1（烧录/调试/供电）+ USB-C #2（HS OTG DUT） | 均含 ESD；#2 含 CC、限流开关与防反灌 |
| 显示触控（`04_Display_Touch`） | 4.3 寸 MIPI-DSI（`GC9503` 480×800 基线）+ 背光驱动 + `GT911` 触控 | 2-lane MIPI-DSI |
| 摄像头（`05_Camera_MIPI`） | 2-lane MIPI-CSI 接口（首选 `GC2145`，兼容 `SC202CS`） | 含模组多路 LDO 供电 |
| 音频（`06_Audio`） | `ES8311` Codec + `NS4150B` 单声道功放 + 麦克风/扬声器 | 单声道基线 |
| 多路串口（`07_UART_Debug`） | 4 路 TTL 串口，**全部 4 路均增加电平转换** + ESD 保护 | 1 路专用日志口 + 3 路普通调试口 |
| 传感/电流/存储（`08_Sensors_Current_SD`） | `AHT20` 温湿度 + `INA226`（0~24V / 3A，10mΩ Kelvin 分流）+ `microSD`（4-bit SDMMC） | `AHT20` 远离热源布局 |

---

## 2. 当前阶段与完成情况

### 阶段 A：工程与原理图框架（已完成）
- [x] 检测本地 `lceda-pro` CLI 与端点连接状态（JLCEDA Pro `4.1.93`）
- [x] 创建 `AGENTS.md` 与 `doc/hardware-test.md` 规范文档
- [x] 删除原有测试原理图 `P1`
- [x] 创建并同步 8 张空白功能模块图页（`.esch2` 已落盘至 `hardware/OmniBench/sch/Schematic1/`）：
  - `01_Power.esch2`
  - `02_Core.esch2`
  - `03_USB_Dual.esch2`
  - `04_Display_Touch.esch2`
  - `05_Camera_MIPI.esch2`
  - `06_Audio.esch2`
  - `07_UART_Debug.esch2`
  - `08_Sensors_Current_SD.esch2`

### 阶段 B：分模块原理图绘制（待逐页开展）
- [ ] `01_Power`（系统电源树与 DUT 供电控制）
- [ ] `02_Core`（ESP32-P4 模组与基础外围）
- [ ] `03_USB_Dual`（双 USB-C 接口）
- [ ] `04_Display_Touch`（4.3 寸 MIPI-DSI 屏与触控）
- [ ] `05_Camera_MIPI`（MIPI-CSI 摄像头接口）
- [ ] `06_Audio`（ES8311 + NS4150B 音频链路）
- [ ] `07_UART_Debug`（4 路带电平转换的 TTL 串口）
- [ ] `08_Sensors_Current_SD`（AHT20 + INA226 + microSD）
- [ ] 原理图 ERC/DRC 检查，导出最新网表、BOM 与原理图截图至 `hardware/OmniBench/exports/`

### 阶段 C：PCB 设计与生产输出（待原理图完成后开展）
- [ ] 网表导入 PCB、板框与模块分区布局
- [ ] 关键信号布线（MIPI 差分、USB 高速、SDMMC、电源/大电流）与铺铜
- [ ] PCB DRC 检查与导出 Gerber / BOM / 坐标 / 3D STEP
