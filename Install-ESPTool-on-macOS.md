Open a Terminal, and launch following commands:

```shell
curl -sSL https://bootstrap.pypa.io/pip/2.7/get-pip.py -o get-pip.py
sudo python2.7 get-pip.py
rm -f get-pip.py
pip install esptool
```

In order to launch `esptool.py`, you must add it to `PATH`, or exec directly with this:
```shell
~/Library/Python/2.7/bin/esptool.py
```