虽然本开发板是基于针对[https://github.com/mrfaptastic/ESP32-HUB75-MatrixPanel-I2S-DMA](https://github.com/mrfaptastic/ESP32-HUB75-MatrixPanel-I2S-DMA)这个驱动库为目标，但是为了便于引出TF卡，所以对于部分引脚还是做了调整。如果您是直接参考这个驱动库从头自己来写代码，那么请注意修改调整您的引脚定义（可参考我的示例代码，或者下图）
[[https://github.com/breakstring/esp32-hub75-devkit/blob/main/images/pin.png|alt=引脚定义]]

其中，还需要着重注意的是：
 - E_PIN，如果您使用的是16刷的点阵屏，那么这里需要设定为-1。如果您使用的是32刷的点阵屏，那么这里需要设置为12（并且将开发板上PIN-E那个跳线接上）
 - PANEL_WIDTH , PANEL_HEIGHT 和 PANELS_NUMBER：定义您的点阵屏的宽高和数量。