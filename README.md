# APM32F072 USB TSC 键盘示例 / APM32F072 USB TSC Keyboard Example

[中文](#中文说明) | [English](#english)

## 中文说明

本项目将 APM32F072 的触摸感应控制器（TSC）输入映射为 USB HID 键盘按键。仓库包含 APM32F072 板级文件、TSC 配置、USB Device HID 描述符及 MDK 工程。使用前请核对触摸通道、电极布局、阈值校准、USB 时钟和 HID 键值；不同 PCB 需重新校准触摸参数。

### 使用建议

1. 核对目标 MCU、开发板、引脚和工具链。
2. 阅读仓库内技术说明或示例源码。
3. 在受控硬件上完成编译、下载与功能验证。
4. 更多资料请访问 [www.geehy.com](https://www.geehy.com/)。

---

## English

This project maps APM32F072 Touch Sensing Controller (TSC) inputs to USB HID keyboard keys. It includes APM32F072 board support, TSC configuration, USB HID descriptors, and an MDK project. Verify touch channels, electrode layout, thresholds, USB clocking, and HID key codes. Touch parameters must be recalibrated for a different PCB.

### Recommended workflow

1. Verify the target MCU, board, pins, and toolchain.
2. Read the technical notes or example sources in the repository.
3. Build, program, and validate the project on controlled hardware.
4. For more resources, visit [www.geehy.com](https://www.geehy.com/).
