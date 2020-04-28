## Capture Logs

If you don't want to compile firmware by yourself, and you only want to see UART
output to get logs, you can use `screen` command under macOS and GNU/Linux after
connecting your device to computer (non 230VAC):

If you only want to watch the output of the debug logs then use the following
command:

``` shell
screen /dev/<your_device> 115200
```

To capture the debug logs into a text file for further analysis then
use the following command. The logs will be recorded into a file named
`screenlog.0`.

```shell
screen -L /dev/<your_device> 115200
```

To exit screen mode type: `Ctl-a k` and answer 'y'.

### HAA OTA Logs

You can capture logs from HAA OTA directly from your network with this command:

<!-- spellchecker: disable -->
```shell
nc -kulnw0 45678
```
<!-- spellchecker: enable -->

## Build Instructions

1. After cloning repo, initialize and sync all submodules (recursively):

    ```shell
    git submodule update --init --recursive
    ```

2. Install [esp-open-sdk](https://github.com/pfalcon/esp-open-sdk), build it
with `make toolchain esptool libhal STANDALONE=n`, then edit your PATH and add
the generated tool chain bin directory.
The path will be something like /path/to/esp-open-sdk/xtensa-lx106-elf/bin.

3. Build:

    ```shell
    make -C devices/RavenCore all
    ```

    or

    ```shell
    make -C devices/HAA all
    ```

4. Set ESPPORT environment variable pointing to USB device your ESP8266 is
attached to (assuming your device is at /dev/ttyUSB0):

    ```shell
    export ESPPORT=/dev/ttyUSB0
    ```

5. Upload firmware to ESP and then run it:

    ```shell
    make -C devices/RavenCore test
    ```

    or

    ```shell
    make -C devices/HAA test
    ```

Others:

* Flash firmware:

    ```shell
    make -C devices/RavenCore flash
    ```

* Show UART output of connected device (Same as capture log):

    ```shell
    make -C devices/RavenCore monitor
    ```

* Clean and build from scratch:

    ```shell
    make -C devices/RavenCore rebuild
    ```

* Erase flash:

    ```shell
    make -C devices/RavenCore erase_flash
    ```
