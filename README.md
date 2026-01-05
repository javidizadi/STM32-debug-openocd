# STM32 debug profile for openocd
## How to Use
Make sure that you installed STM32Cube IDE Extension and `openocd` in your system.
1. Copy `launch.json` & `tasks.json` to `.vscode`, and Copy `debug.cfg` to root of project.
2. Install the cortex-debug Extension and set arm-noneabi-gdb path if there is need.
3. Set microcontroller part number in `launch.json` and `debug.cfg`
4. if you have a clone programmer find the `target/stm32xxxx.cfg` which is included by `debug.cfg` file. and add `set CPUTAPID 0` just before conditions.
