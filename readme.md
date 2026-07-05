# AWS IoT Setup Notes

Using Nucleo F446RE with the FastBit IoT Shield.

## Configuration Summary

1. Use `UART4` to transmit and receive AT commands in DMA mode.
2. Use `UART2` as the VCP interface.
3. Use `I2C1` to interface with the temperature sensor already present on the IoT board.
4. Configure `SYSCLK` to run at the maximum frequency of 180 MHz.
5. Since FreeRTOS is used, select a HAL tick source other than `SysTick`, because `SysTick` is used by FreeRTOS.
6. Set NVIC priority bits to `4`.
7. Disable IRQ handler generation under the code generation settings.

	![IRQ handler generation setting](images/Screenshot_1.png)

## IoT SDK Folder

The `BSP` folder contains the low-level drivers and support files used for ESP AT command communication. It also includes the drivers for the temperature sensor.

The third-party section includes the FreeRTOS kernel.

It also contains the AWS IoT SDK libraries used to manage connectivity and communication with IoT devices.


## Others
The include paths were added to the project based on `IOT_SDK\path.xml`, and `IOT_SDK` was then added to `target_sources` in `CMakeLists.txt`.

The `path.xml` file is used by CubeIDE to automatically populate the required include paths.