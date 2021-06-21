示例代码中我均采用了PlatformIO IDE，它是Visual Studio Code的一个插件。您可以方便的使用VSC直接打开Samples目录下的某一个示例工程，在Build的时候VSC里的PlatformIO插件会自动下载各种依赖库。借助于VSC强大的功能，您可以获得优秀的代码自动提示，库管理，源代码管理等等功能，让你撸起代码来相比Arduino IDE来说有种飞起来的感觉。

如果您是使用原生的Arduino IDE，那么请在Arduino IDE的菜单里选择“工具”->“管理库...”，然后通过“库管理器”来安装各种必要的依赖项。尽量不要依靠复制粘贴那些依赖库到你的工程目录下来实现。（示例代码中的各种依赖库可以参考示例工程中的platformio.ini文件中的 lib_deps 小节）

[[https://github.com/breakstring/esp32-hub75-devkit/blob/main/images/arduino-1.png|alt=Arduino菜单]]
[[https://github.com/breakstring/esp32-hub75-devkit/blob/main/images/arduino-2.png|alt=Arduino菜单]]