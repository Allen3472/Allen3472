# Hi, I'm Allen3472 (余佳兴)

**重庆邮电大学 · 电子信息工程（本科大三）** | Focus: **FPGA / Embedded Drivers / Hardware Engineering**

---

## About Me

- 专注于 **FPGA 数字逻辑设计**、**STM32 底层驱动优化** 与 **板级硬件调试排障**。
- 擅长借助 **数字示波器、万用表与 Vivado ILA** 定位并解决硬件与时序缺陷（如 SPI 时序畸变、BRAM 使能悬空、COE 死区与电源节点异常）。
- 具备立创 EDA 原理图/PCB 实践、SMT 焊接、**Keysight ADS 射频仿真与 AEL 自动化脚本**，以及 **树莓派 ARM Linux / OpenCV** 跨架构部署经验。
- 竞赛经历：AI 低代码创新赛道国家级一等奖（发票 OCR 模块开发与验证，2025.11）、“同心杯”硬件焊接大赛二等奖（2024.10）。

---

## Tech Stack

| 领域 | 工具与技能 |
| :--- | :--- |
| **FPGA & 数字逻辑** | `Verilog HDL` · `Xilinx Vivado` · `Basys3 (Artix-7)` · `ILA` · `Testbench` · `ModelSim` |
| **MCU & 板级硬件** | `C / C++` · `STM32F103 (HAL & Register-Level)` · `Keil MDK` · `STM32CubeMX` · `LCEDA Pro` · `SPI / UART / I2C` |
| **射频 / 信号处理 / 工具** | `Keysight ADS (AEL)` · `MATLAB` · `Python` · `Raspberry Pi (ARM64)` · `OpenCV C++` · `Git` |

---

## Portfolio Projects

### Core Systems (Hardware · FPGA · Embedded)

| 仓库 | 平台与技术 | 实测指标与亮点 |
| :--- | :--- | :--- |
| [`FPGA-DDS-Signal-Generator`](https://github.com/Allen3472/FPGA-DDS-Signal-Generator) | Basys3 (`xc7a35tcpg236-1`) · Verilog · Vivado · Python | 32 位相位累加器 + 4096×12-bit ROM + 两级同步 20 ms 消抖；含 XSim 仿真/12 路 ILA 抓波图与上板实测，100 MHz 时序收敛（`WNS = +3.252 ns`, `WHS = +0.013 ns`）。 |
| [`STM32-DAC8830-Signal-Generator`](https://github.com/Allen3472/STM32-DAC8830-Signal-Generator) | STM32F103C8T6 · DAC8830 (16-bit) · Keil MDK | 寄存器级高速 SPI 优化（`BRR/BSRR` + `DR/SR`，单次写入 `< 0.5 μs`），500~2000 Hz 可调；附 RIGOL DS1062C 示波器实测波形（正弦/方波/锯齿波）。 |

### RF · Digital Logic Modules · Signal Processing

| 仓库 | 领域与工具 | 内容概览 |
| :--- | :--- | :--- |
| [`ADS-RF-2GHz-BFG505-Amplifier`](https://github.com/Allen3472/ADS-RF-2GHz-BFG505-Amplifier) | Keysight ADS 2020 · AEL · Python | 1 mm FR4 基板 2 GHz 两级 BFG505 微带放大器，含 **AEL 自动建图脚本**（44 器件/0 悬空）及 Python 寻优解析绘图；`S21@2GHz=13.21 dB`, `Flatness=±1.33 dB`, `VSWR≤1.80`, `K≥18.1`。 |
| [`FPGA-Verilog-Modules-Basys3`](https://github.com/Allen3472/FPGA-Verilog-Modules-Basys3) | Basys3 · Verilog HDL · Vivado | 模块化数字逻辑合集：UART 9600 bps 中点采样收发、交通灯 FSM + `101` 序列检测、60 进制动态数码管扫描、4 位 ALU（均含 Testbench 与 XDC）。 |
| [`Comm-DSP-MATLAB-Simulations`](https://github.com/Allen3472/Comm-DSP-MATLAB-Simulations) | MATLAB · 通信原理 · DSP | AM/DSB 相位误差、FM 卡森带宽与解调增益、BPSK/QPSK 星座图与 BER 曲线（对比理论 `erfc`），以及 FFT / 滤波器设计脚本。 |

---

## Contact

- **Email**: [3608491334@qq.com](mailto:3608491334@qq.com)
- **GitHub**: [github.com/Allen3472](https://github.com/Allen3472)
