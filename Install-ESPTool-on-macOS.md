Open a Terminal, and launch following commands:

```shell
python3 quit
```

If system asks about install Developer Tools, do it.

```shell
python3 -m pip install --upgrade pip
python3 -m pip install esptool
```

In order to launch `esptool.py`, exec directly with this:
```shell
python3 -m esptool
```

Alternatively, you can add Python binaries directory to `PATH`:
```shell
~/Library/Python/3.9/bin
```