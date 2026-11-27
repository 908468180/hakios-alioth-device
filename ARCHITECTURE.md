# Redmi K40 (alioth) — 架构差异评估与移植路线图

对照参考移植（xiongnemo/hakios-alioth，`devices/redmi-k40/`，已在真机完整验证）与
官方库（oosexgang/hakios-xnu-kernel，`drivers/board/` 的通用驱动框架 + feature 门控），
逐项记录 K40 各硬件的架构差异、官方库现有支持程度，以及每条路径的下一步。

> 结论速览：GPU、触控、扬声器三条路径已完成驱动移植（本仓库 board.dts 已接线）。
> 其余硬件分三类：**A 类**官方库已支持、只缺 K40 板级数据；**B 类**官方库支持
> 但芯片族不同、需核实/扩展；**C 类**架构完全不同、需新增驱动与 feature。

---

## A 类：官方库已支持，只缺 K40 板级数据

这些 feature 的驱动在官方库 `drivers/board/` 中已完整实现，K40 只需在 `board.dts`/
`soc.dtsi` 填对板级数据并启用 feature 即可（`tools/boards.py status alioth` 会列出还缺什么）。

| Feature | 驱动 | K40 硬件 | 板级数据来源 | 状态 |
| --- | --- | --- | --- | --- |
| `buttons-pmic` | buttons.c | PM8150/PMXPRAIRIE 电源键+音量键 | board.dts 已填 `buttons{}`(pon=0x808, vol-up=0x0c5) | 数据已就位，待启用 feature |
| `adsp` | adsp.c | Hexagon 音频 DSP | board.dts 已填 `adsp{}`(fw-audio-alioth, 0x8bb00000) | 数据已就位 |
| `mic-wcd938x` | mic.c | WCD938x 主麦克风 | reset=GPIO32, TLMM south 0x0f500000, TX SWR 0x03230000, bolero 1.x | 需补 lpass{} 段（soc.dtsi 已留空模板） |
| `thermal` | thermal.c | TSENS 0/1 | soc.dtsi 已填 `thermal{tsens}`(0x0c263000/0x0c265000) | 数据已就位 |
| `torch-pm8350c` | torch.c | 手电筒（PM8150L flash @SID5 0xd300） | 注意：官方 feature 名是 pm8350c，K40 是 PM8150L，SID 需核实 | 需核实 |
| `ddr-rpmh` | ddr.c | 内存带宽 RPMh 投票 | soc.dtsi 已填 `rpmh{rsc}` | 数据已就位 |

## B 类：官方库支持，但芯片族不同

| Feature | 官方库针对 | K40 实际 | 差异与结论 |
| --- | --- | --- | --- |
| `cpufreq-epss` | EPSS | **EPSS（已核实一致）** | K40 设备树 `qcom,cpufreq-hw` compatible 为 `qcom,cpufreq-hw-epss`，地址 0x18591000，freq-domain0/1/2 = cpu0-3/cpu4-6/cpu7，与 soc.dtsi 的 `epss=<0x18591000> domain-cores=<4 3 1>` **完全一致**。官方 cpufreq.c 第 345 行注释"SM8250 用 OSM"针对的是 SM8250 早期型号，SM8250-AC（骁龙870）实为 EPSS。**无需改动，直接可用** |
| `haptic-aw86927` | AW86927 | **AW8697** | 官方库是 AW86927，K40 是 AW8697（不同芯片）。参考移植：QUP11 I2C(GPIO60/61)、reset GPIO130、south TLMM 0x0f500000、固件 aw8697_haptic.bin、增益上限 0x40。需扩展或新增 feature |
| `torch-pm8350c` | PM8350C flash | PM8150L flash | K40 手电在 PM8150L(SID5 0xd300)。官方 driver 针对 pm8350c，寄存器/SID 需核实 |

## C 类：架构完全不同，需新增驱动与 feature

这是最大的一块，官方库目前无对应 feature，需从参考移植移植驱动并按官方库新架构重写。

### 1. WiFi — QCA6390（PCIe0），非 WCN6750

- **官方库 `wifi-wcn6750`**：固件跑在 SoC 内部 WPSS（Hexagon DSP），通过 SMEM/SMP2P/IPCC/QRTR
  通信，ath11k 的 stand-in（board/wlfw.c）。
- **K40 实际**：QCA6390 网卡（ath11k），**PCIe0 接口**，固件跑在网卡自己的芯片，通过
  PCIe + MHI 通信。参考移植用了三份代码：
  - `umi_pcie.c` + `umi_pcie_phy.h` — PCIe0 bootstrap（GCC 0x00100000, TLMM NORTH 0x0f900000,
    PARF 0x01c00000, PHY 0x01c06000, DBI 0x60000000, ATU 0x60001000, CONF 0x60100000, BAR 0x60300000）
  - `umi_mhi.c` — MHI 传输（QCA6390 与 AP 之间的控制/数据通道）
  - `umi_wifi.c` — ath11k 上层（QRTR/QMI 服务发现 + 802.11）
  - `overlays/wifi/lx/` — 用户态 802.11 层
- **结论**：需在官方库新增 `wifi-qca6390-pcie` feature + pcie.c/mhi.c 驱动，工作量大，且
  依赖真机验证。**不建议在连不上真机时盲写**，应作为上真机后的优先任务。

### 2. 相机 — SM8250 Titan 480，非 SM7325

- **官方库 `camera-sm7325`**：SM7325 的相机块，PM8008 供电。
- **K40 实际**：SM8250-AC 的 Titan 480（4 传感器），同样是 PM8008 供电（QUP SE16，GPIO48/49，
  reset GPIO77），但相机块寄存器/时钟/SMMU 流不同。参考移植：
  - `umi_camera.c` + `umi_camera_dma.c` — main camera bring-up
  - `hakios.camera.c` — 完整 4 传感器（IMX582 广角 / IMX355 超广角 / S5K3T2 前置 / S5K5E9 微距）
  - 传感器：CCI0 master0（GPIO101/102），IMX582 chip ID 0x0582@0x0016，reset GPIO93，MCLK camcc mclk0
- **结论**：官方 `camera-sm7325` 的 PM8008 供电/SPMI/SMMU 部分可复用，但相机块(Titan 480)、
  传感器表需 K40 专属。需新增 feature 或扩展 `camera-sm7325`，工作量中等偏大。

### 4. 调制解调器 / 传感器 DSP / 惯性传感器 / USB / 显示

| 硬件 | 参考移植 | 官方库对应 | 差异 |
| --- | --- | --- | --- |
| 调制解调器 | `hakios.mpss.c` + `alioth_mdm.c` + `alioth_mhi.c` | mpss.c（`modem-sm7325`） | SM8250 的 modem 是 SDX55M，官方库是 SM7325 的，寄存器不同 |
| 传感器 DSP | `hakios.slpi.c`（pil_slpi 0x88c00000） | 无对应 | 光感/接近传感器走 SLPI，官方库无此 feature |
| 惯性传感器 | 走 SLPI 的 FastRPC 传感器服务 | imu.c（`imu-lsm6dso`/`imu-bmi160`，SoC 直连 I2C） | **K40 的加速度/陀螺/磁力/光感全在 SLPI DSP 上**，官方库的 imu 是 SoC 直连 I2C，不适用 |
| USB | `hakios.dwc3.c` + `hakios.usb.c` | 无对应 feature | K40 USB 控制器 DWC3，官方库只有 virtio（QEMU） |
| 显示 | `alioth_dsi.c`（K11A 38 08 0a 面板） | backlight.c + display-scan | K40 面板是 command-mode DSC DSI，官方库 backlight 数据已填 |

---

## 优先级建议（上真机后）

1. **上真机冒烟测试**：用已移植的 GPU/触控/扬声器 + `adsp`/`buttons-pmic`/`thermal` 等
   A 类 feature 先跑通最小系统，验证设备树数据正确性。
2. **补 A 类板级数据**：mic、imu 芯片型号、torch SID 等，逐一核实后启用 feature。
3. **C 类 WiFi（QCA6390/PCIe）**：K40 上最复杂的独立硬件，参考移植已有完整验证代码，
   但移植到官方库新架构工作量大。
4. **C 类相机 / 调制解调器 / 显示**：按需推进。
5. **B 类 haptic(AW8697) / cpufreq(OSM)**：haptic 改动小，cpufreq 可先走 SCMI 兜底。

## 数据来源

- 参考移植：`/d/K40-hackios/hakios-alioth-ref/devices/redmi-k40/`（README.md、boot.args、
  overlays/xnu/files/bsd/dev/ 下各驱动文件的头部注释，均为真机验证值）
- 官方库：`/d/K40-hackios/hakios-xnu-kernel/drivers/board/`、`tools/boards.py`
