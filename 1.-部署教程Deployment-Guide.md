# 本教程指导如何将本UI框架快速集成到基于 PlatformIO 的 Arduino 项目中

# Quick Start Guide: How to Integrate This UI Framework into a PlatformIO Arduino Project

## 新建 PlatformIO 项目

## Create a New PlatformIO Project

使用 VSCode + PlatformIO 新建一个 Arduino 框架的项目（根据自己的开发板选择）
Create an Arduino framework project with VSCode + PlatformIO, selecting the environment matching your development board.
![image](https://github.com/user-attachments/assets/cbcb297f-0db5-40e2-87dc-9fd218398828)

### 添加依赖库

### Add Dependencies

在 platformio.ini 文件中添加 TFT\_eSPI 库依赖，比如：
Add the TFT\_eSPI library dependency in your `platformio.ini`, for example:

```ini
lib_deps = 
    bodmer/TFT_eSPI@^2.5.43
```

然后将你自己的触摸驱动库添加到项目中
Then add your own touch driver library into the project.

### 配置 TFT\_eSPI 库

### Configure TFT\_eSPI Library

打开 `.pio/libdeps/TFT_eSPI/User_Setup.h` 文件
Open the file `.pio/libdeps/TFT_eSPI/User_Setup.h`.

根据你的屏幕型号、连接方式和驱动芯片，修改配置参数（参考文件内部指示）
Modify configuration parameters according to your screen model, connection method, and driver chip (refer to in-file instructions).

### 替换源码文件夹

### Replace Source Folder

从本项目 GitHub Releases 或压缩包下载源码
Download the source code from this project’s GitHub Releases or zip archive.

将项目中的 `src` 文件夹完整替换掉你新建的 PlatformIO 项目中的 `src` 文件夹
Replace the `src` folder in your newly created PlatformIO project with the one from this project.

### 替换触摸驱动实例

### Replace Touch Driver Instance

打开 `src/main.cpp` 文件
Open the `src/main.cpp` file.

找到触摸驱动对象的实例化和初始化代码（根据文件内部指示）
Locate the touch driver object instantiation and initialization code (follow the in-file instructions) and replace it with your own touch driver code.

### 编译与上传

### Build and Upload

在 VSCode PlatformIO 里点击 Build 编译项目
Click Build in VSCode PlatformIO to compile the project.

使用 Upload 将固件烧录到开发板
Use Upload to flash the firmware onto your development board.

连接显示屏和触摸屏，验证程序运行及触摸响应是否正常
Connect your display and touch screen, then verify the program runs correctly and responds to touch inputs.

### 注意事项

### Important Notes

* 请确保你的开发板支持的 Arduino 框架和芯片架构与本项目兼容。
  Ensure your development board supports the Arduino framework and chip architecture compatible with this project.

* TFT\_eSPI 配置必须完全匹配你的硬件规格，否则屏幕显示可能异常。
  TFT\_eSPI configuration must fully match your hardware specs; otherwise, the screen display may be abnormal.

* 触摸驱动代码应适配你的触摸芯片型号和 I2C/SPI 引脚。
  Touch driver code should be adapted for your specific touch chip model and I2C/SPI pins.

* 推荐先调试屏幕和触摸驱动能正常工作，再集成本 UI 框架。
  It is recommended to debug the screen and touch driver independently to ensure they work well before integrating this UI framework.
* 关于PSRAM的开启:如果你的开发板带有PSRAM但不清楚如何启用，可以参考下面的 platformio.ini 配置示例：If your development board has PSRAM but you are unsure how to enable it, you can refer to the following platformio.ini configuration example:
```ini
[env:seeed_xiao_esp32s3]
platform = espressif32
board = esp32-s3-devkitm-1
framework = arduino
monitor_speed = 115200
board_build.arduino.partitions = default_8MB.csv
board_build.arduino.memory_type = qio_opi
build_flags = -DBOARD_HAS_PSRAM
    -DLV_CONF_INCLUDE_SIMPLE
board_upload.flash_size = 8MB
lib_deps = 
    bodmer/TFT_eSPI@^2.5.43
    lewisxhe/SensorLib@^0.3.1
```

完成以上步骤后，你即可快速使用本 UI 框架，方便地基于它开发自定义的 LCD 界面和功能。
After completing the above steps, you can quickly use this UI framework to easily develop custom LCD interfaces and features.

如果有疑问或遇到问题，欢迎提交 Issue 或加入社区讨论。
If you have questions or encounter problems, feel free to submit issues or join community discussions.
