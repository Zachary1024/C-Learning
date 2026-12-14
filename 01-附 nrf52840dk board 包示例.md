---
title: "nrf52840dk board 包示例"
date: "2026-12-14"
domain: "嵌入式 / RTOS"
tags:
  - 学习/费曼法
  - 附件
related:
  - "[[01 Zephyr 是什么与构建体系]]"
---

# nrf52840dk board 包示例

> 本笔记是 [[01 Zephyr 是什么与构建体系]] 的附件，用一块真实的板子（Nordic nRF52840 DK）把抽象概念落到代码。
> 源码来源：Zephyr 官方仓库 `boards/nordic/nrf52840dk/`（main 分支）。

## board 包文件清单（对应关系）

一个 board 包是一个目录，里面有这几类文件：

| 文件 | 对应概念 | 作用 |
|---|---|---|
| `nrf52840dk_nrf52840.dts` | Devicetree（核心） | 描述这块板子的硬件拓扑 |
| `nrf52840dk_nrf52840_defconfig` | Kconfig 默认值 | 这块板默认启用哪些功能 |
| `Kconfig.defconfig` | Kconfig | 板级配置项及其默认值规则 |
| `board.cmake` | 构建/烧录 | 告诉 CMake 怎么烧录、用哪个调试器 |
| `*-pinctrl.dtsi` | Devicetree（引脚部分） | 引脚复用配置，被 .dts 包含 |
| `board.yml` / `*.yaml` | 元数据/测试 | 板子标识、测试矩阵 |

## 逐段看 .dts —— "硬件在哪、怎么连"全在这里

### ① `chosen` 块 —— 指定"默认用谁"

```dts
chosen {
    zephyr,console = &uart0;   /* 控制台走 uart0 */
    zephyr,shell-uart = &uart0;
};
```

就是"这块板默认的串口是 uart0"。

### ② `leds` 块 —— "LED 在第几号引脚"

```dts
led0: led_0 {
    gpios = <&gpio0 13 GPIO_ACTIVE_LOW>;   /* LED0 接在 gpio0 的第 13 号引脚 */
    label = "Green LED 0";
};
```

注意：`&gpio0 13` 是 **Devicetree 在定管脚**，不是 Kconfig。这就是"Kconfig 不选管脚"的实证。

### ③ `&uart0`、`&i2c0`、`&spi0` —— 外设的寄存器/时钟/引脚

```dts
&uart0 {
    current-speed = <115200>;    /* 波特率 */
    pinctrl-0 = <&uart0_default>; /* 引脚复用配置 */
    status = "okay";             /* 启用 */
};
```

`status = "okay"` / `"disabled"` 是外设在 Devicetree 里的开关——注意它和 Kconfig 的开关是**两回事**：
- Devicetree 的 status：这个外设**在这块板上有没有接/启用**；
- Kconfig 的开关：这个驱动代码**编不编进镜像**。

## 逐段看 defconfig —— Kconfig 默认值

```config
CONFIG_GPIO=y         # 启用 GPIO 驱动（编译进镜像）
CONFIG_SERIAL=y       # 启用串口驱动
CONFIG_UART_CONSOLE=y # 启用 UART 控制台
```

`CONFIG_GPIO=y` 是 Kconfig 在回答"GPIO 驱动**编不编进去**"——注意它**只字未提引脚号**，引脚号在 .dts 的 `gpios = <&gpio0 13 ...>` 里。再次印证分工。

## board.cmake —— "工具链/烧录"落地

```cmake
board_runner_args(jlink "--device=nRF52840_xxAA" "--speed=4000")
include(.../jlink.board.cmake)   # 用 J-Link 调试器烧录
include(.../pyocd.board.cmake)   # 也支持 pyocd
```

这块板用什么烧录器（J-Link / pyocd / nrfjprog）、设备型号，都写在这里。

## 一句话串起来

> 一个 board 包 = `.dts`（硬件拓扑，核心）+ `defconfig`/`Kconfig.defconfig`（默认功能开关）+ `board.cmake`（怎么烧录）+ pinctrl/yaml 等周边。
> 之前学的每个抽象概念，在这个真实目录里都能找到一个具体文件对上号。
