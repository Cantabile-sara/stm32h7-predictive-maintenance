# STM32H747 双核设备预测性维护节点

> 基于 STM32H747（Cortex-M7 + Cortex-M4）异构双核的设备振动监测与预测性维护原型。

## 项目简介

本项目以 STM32H747 双核 MCU 为核心，构建一个面向工业设备的振动监测与预测性维护节点。

- **CM4（实时核）**：负责振动信号采集与 FFT 特征提取，将特征向量而非原始数据通过 OpenAMP/RPMsg 上传给 CM7。
- **CM7（应用核）**：负责健康度评估、HMI 显示、遥测上报与 OTA 升级管理。
- 双核均运行 FreeRTOS，通过自定义 IPC 协议在共享内存上交换数据。
- 固件采用 Bootloader + A/B 双槽 + trial boot 回退机制，保证升级失败可自动恢复。

> 当前 `v0.1` 为可编译、可运行的可信基线；特征提取、健康度诊断、上位机等能力将按下方版本路线逐步落地。

## 核心特性

- **双核异构**：CM7（主）+ CM4（从），OpenAMP/RPMsg 通信，自定义 IPC 协议帧（规划重构）
- **实时系统**：双核均运行 FreeRTOS
- **可靠升级**：Bootloader + 固件 A/B 双槽 + trial boot 回退，EEPROM 双备份元数据
- **振动特征在线提取**：CMSIS-DSP FFT 提取 RMS / 峭度 / 频谱能量（规划中，v0.3）
- **算法参数独立分区**：固件与算法参数分离升级（规划中，v0.8）
- **上位机工具**：PySide6 实现参数配置与固件升级（规划中，v0.6）

## 目录结构

```
stm32h7-predictive-maintenance/
├── README.md                    # 项目说明与编译烧录指南
├── .gitignore                   # 排除 build*/ 与 *.elf/*.bin 等编译产物
├── firmware/                    # 双核应用固件
│   ├── CM4/                     # Cortex-M4：采集与 FFT 特征提取（v0.3 起）
│   │   ├── APP/                 # 应用层任务（IPC / 采集）
│   │   ├── Core/                # CubeMX 外设初始化
│   │   └── OPENAMP/             # RPMsg 双核通信端点
│   ├── CM7/                     # Cortex-M7：诊断 / HMI / OTA
│   │   ├── APP/                 # 应用层任务（IPC / OTA）
│   │   ├── Core/                # CubeMX 外设初始化
│   │   ├── FATFS/               # SD 卡文件系统
│   │   ├── OPENAMP/             # RPMsg 双核通信端点
│   │   └── USB_DEVICE/          # USB 设备栈
│   ├── Common/                  # 双核共享头（IPC 协议 / 内存布局）
│   │   ├── Inc/
│   │   └── Src/
│   ├── BSP/                     # 板级驱动：ADC / LCD / LVGL / RS485 / W5500 / OTA
│   ├── Drivers/                 # STM32H7 HAL + CMSIS（CubeMX 生成）
│   ├── Middlewares/             # FreeRTOS / LVGL / OpenAMP 第三方库
│   ├── Makefile/                # 顶层 make → CM4 slotA/slotB/stub + CM7 镜像
│   ├── GPIO.ioc                 # CubeMX 工程配置
│   └── .mxproject
├── bootloader/                  # 双核 Bootloader
│   ├── CM4/                     # M4 侧 Bootloader
│   ├── CM7/                     # M7 侧（A/B 槽 + trial boot 回退）
│   ├── Common/                  # 共享头：EEPROM 元数据 / slot 定义
│   ├── Drivers/                 # HAL + CMSIS
│   ├── Makefile/                # 生成 CM4 / CM7 两个 elf
│   ├── GPIO.ioc
│   └── .mxproject
├── docs/                        # 架构 / IPC 协议 / OTA / 算法 / 编译烧录文档
├── host_tools/                  # Python 上位机（PySide6，规划中，v0.6）
├── tests/                       # 主机端协议 / 算法单元测试
└── tools/                       # 打包与校验脚本
```

## 系统架构

```
振动传感器 ──ADC──> CM4（FreeRTOS）──FFT 特征提取──> OpenAMP/RPMsg 共享内存
                                                        │
                                                        v
                              CM7（FreeRTOS）<──健康度判定 / HMI / 遥测 / OTA
                                                        │
                                                   OTA 升级包
                                                        v
                              Bootloader（A/B 双槽 + trial boot 回退）
```

## 编译

需要 GNU Arm 工具链（`arm-none-eabi-gcc`）与 `make`。

```bash
# 应用固件（生成 CM4 slotA / slotB / stub 与 CM7 镜像）
cd firmware/Makefile && make

# Bootloader（生成 CM4 / CM7 两个 elf）
cd bootloader/Makefile && make
```

镜像输出位于各自 `Makefile/CM4/build_*` 与 `Makefile/CM7/build_*` 目录。

## 烧录

用 OpenOCD / ST-Link 分别烧录 Bootloader 与固件到对应槽位。
Bootloader 负责根据 EEPROM 中的槽位元数据和 trial boot 计数决定从哪个槽启动。
详细步骤见 `docs/05_build_flash.md`（后续补充）。

## 版本路线

- `v0.1` 基线骨架（可编译、可握手）

