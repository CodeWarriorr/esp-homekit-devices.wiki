### [User Templates](https://github.com/RavenSystem/esp-homekit-devices/issues?utf8=✓&q=label%3A%22HAA+Template%22)


#### Sonoff Basic Switch with UART output, status LED, working button, and external toggle connected to GPIO 14:
* {"c":{"o":1,"l":13,"i":1},"a":[{"t":1,"0":{"r":[{"g":12,"v":0}]},"1":{"r":[{"g":12,"v":1}]},"b":[{"g":0,"p":1,"t":1},{"g":14,"p":1,"t":1},{"g":14,"t":0}]}]}

* Simplified version, removing all default values:
{"c":{"o":1,"l":13,"i":1},"a":[{"0":{"r":[{"g":12}]},"1":{"r":[{"g":12,"v":1}]},"b":[{"g":0},{"g":14},{"g":14,"t":0}]}]}

```
{                 <- Start of JSON
  "c": {          <- General config section
    "o": 1,       <- Enable UART log output
    "l": 13,      <- Enable status LED at GPIO 13
    "i": 1        <- Set status LED to inverted mode
  },              <- End of general config section
  "a": [          <- Accessory section. Must be an array
    {             <- First accessory, and the only
      "t": 1,     <- Accessory type 1 (Switch)
      "0": {      <- Actions triggered when HomeKit switch is set to OFF
        "r": [    <- Digital outputs. Must be an array
          {       <- First digital output (a relay), and the only
            "g": 12, <- Relay connected to GPIO 12
            "v": 0   <- Value assigned to the relay
          }       <- End of first relay
        ]         <- End of relays array
      },
      "1": {      <- Actions triggered when HomeKit switch is set to ON
        "r": [    <- Digital outputs. Must be an array
          {       <- First digital output (a relay), and the only
            "g": 12, <- Relay connected to GPIO 12
            "v": 1   <- Value assigned to the relay
          }       <- End of first relay
        ]         <- End of relays array
      },
      "b": [      <- Buttons. Must be an array
        {         <- First button
          "g": 0, <- First button at GPIO 0
          "p": 1, <- Enable internal pull-up resistor
          "t": 1  <- Set button to single press type
        },        <- End of first button
        {         <- Second button
          "g": 14,<- Second button at GPIO 14
          "p": 1, <- Enable internal pull-up resistor
          "t": 1  <- Set button to single press type
        },        <- End of second button
        {         <- Third button
          "g": 14,<- Third button at GPIO 14, same as second button
          "t": 0  <- Set button to single press opposite to 1 type
        }         <- End of third button
      ]           <- End of buttons array
    }             <- End of first accessory
  ]               <- End of accessories array
}                 <- End of JSON
```

#### A Dummy Switch and a Dummy Outlet, and nothing more:
* {"a":[{"t":1},{"t":2}]}

```
{                 <- Start of JSON
  "a": [          <- Accessory section. Must be an array
    {             <- First accessory
      "t": 1      <- Accessory type Switch
    },            <- End of first accessory
    {             <- Second accessory
      "t": 2      <- Accessory type Outlet
    }             <- End of second accessory
  ]               <- End of accessories array
}                 <- End of JSON
```

#### Sonoff Basic/SV/Mini/TH/POW Standard Switch:
* {"c":{"l":13,"i":1,"b":[{"g":0,"t":5}]},"a":[{"0":{"r":[{"g":12}]},"1":{"r":[{"g":12,"v":1}]},"b":[{"g":0}]}]}

#### Sonoff Mini with external toggle and built-in button configure to enter in setup mode when hold it:
* {"c":{"l":13,"i":1,"b":[{"g":0,"t":5}]},"a":[{"0":{"r":[{"g":12}]},"1":{"r":[{"g":12,"v":1}]},"b":[{"g":0},{"g":4},{"g":4,"t":0}]}]}

```
{
  "c": {
    "l": 13,
    "i": 1,
    "b": [
      {
        "g": 0,
        "t": 5
      }
    ]
  },
  "a": [
    {
      "0": {
        "r": [
          {
            "g": 12
          }
        ]
      },
      "1": {
        "r": [
          {
            "g": 12,
            "v": 1
          }
        ]
      },
      "b": [
        {
          "g": 0
        },
        {
          "g": 4
        },
        {
          "g": 4,
          "t": 0
        }
      ]
    }
  ]
}
```


#### Shelly1 Switch with external toggle. Note that "t":1 is not present because is the default option:
* {"a":[{"0":{"r":[{"g":4}]},"1":{"r":[{"g":4,"v":1}]},"b":[{"g":5,"p":0},{"g":5,"t":0}]}]}

```
{
  "a": [
    {
      "0": {
        "r": [
          {
            "g": 4
          }
        ]
      },
      "1": {
        "r": [
          {
            "g": 4,
            "v": 1
          }
        ]
      },
      "b": [
        {
          "g": 5,
          "p": 0
        },
        {
          "g": 5,
          "t": 0
        }
      ]
    }
  ]
}
```


#### Shelly2.5 Switch with external toggles and status LED:
* {"c":{"l":0,"i":1,"b":[{"g":2,"p":0,"t":5}]},"a":[{"0":{"r":[{"g":15}]},"1":{"r":[{"g":15,"v":1}]},"b":[{"g":5,"p":0},{"g":5,"t":0}]},{"0":{"r":[{"g":4}]},"1":{"r":[{"g":4,"v":1}]},"b":[{"g":13,"p":0},{"g":13,"t":0}]}]}

```
{
  "c": {
    "l": 0,
    "i": 1,
    "b": [
      {
        "g": 2,
        "p": 0,
        "t": 5
      }
    ]
  },
  "a": [
    {
      "0": {
        "r": [
          {
            "g": 15
          }
        ]
      },
      "1": {
        "r": [
          {
            "g": 15,
            "v": 1
          }
        ]
      },
      "b": [
        {
          "g": 5,
          "p": 0
        },
        {
          "g": 5,
          "t": 0
        }
      ]
    },
    {
      "0": {
        "r": [
          {
            "g": 4
          }
        ]
      },
      "1": {
        "r": [
          {
            "g": 4,
            "v": 1
          }
        ]
      },
      "b": [
        {
          "g": 13,
          "p": 0
        },
        {
          "g": 13,
          "t": 0
        }
      ]
    }
  ]
}
```


#### Sonoff S20/S26 without UART output, with status LED and working button:
* {"c":{"l":13,"i":1},"a":[{"t":2,"0":{"r":[{"g":12}]},"1":{"r":[{"g":12,"v":1}]},"b":[{"g":0}]}]}

```
{
  "c": {
    "l": 13,
    "i": 1
  },
  "a": [
    {
      "0": {
        "r": [
          {
            "g": 12
          }
        ]
      },
      "1": {
        "r": [
          {
            "g": 12,
            "v": 1
          }
        ]
      },
      "t": 2,
      "b": [
        {
          "g": 0
        }
      ]
    }
  ]
}
```


#### Tuya SWA1 with esp8266 Smart plug:
* {"c":{"l":4,"i":1},"a":[{"t":2,"0":{"r":[{"g":5}]},"1":{"r":[{"g":5,"v":1}]},"b":[{"g":13}]}]}

```
{
  "c": {
    "l": 4,
    "i": 1
  },
  "a": [
    {
      "0": {
        "r": [
          {
            "g": 5
          }
        ]
      },
      "1": {
        "r": [
          {
            "g": 5,
            "v": 1
          }
        ]
      },
      "t": 2,
      "b": [
        {
          "g": 13
        }
      ]
    }
  ]
}
```

#### A standard Stateless Button using GPIO0:
* {"a":[{"t":3,"f0":[{"g":0}],"f1":[{"g":0,"t":2}],"f2":[{"g":0,"t":3}]}]}

```
{
  "a": [
    {
      "t": 3,
      "f0": [
        {
          "g": 0
        }
      ],
      "f1": [
        {
          "g": 0,
          "t": 2
        }
      ],
      "f2": [
        {
          "g": 0,
          "t": 3
        }
      ]
    }
  ]
}
```

#### Two Stateless Buttons using GPIO0 and GPIO2, and a dummy switch, ideal for ESP01:
* {"a":[{"t":3,"f0":[{"g":0}],"f1":[{"g":0,"t":2}],"f2":[{"g":0,"t":3}]},{"t":3,"f0":[{"g":2}],"f1":[{"g":2,"t":2}],"f2":[{"g":2,"t":3}]},{"t":1}]}

```
{
  "a": [
    {
      "t": 3,
      "f0": [
        {
          "g": 0
        }
      ],
      "f1": [
        {
          "g": 0,
          "t": 2
        }
      ],
      "f2": [
        {
          "g": 0,
          "t": 3
        }
      ]
    },
    {
      "t": 3,
      "f0": [
        {
          "g": 2
        }
      ],
      "f1": [
        {
          "g": 2,
          "t": 2
        }
      ],
      "f2": [
        {
          "g": 2,
          "t": 3
        }
      ]
    },
    {
      "t": 1
    }
  ]
}
```

#### Sonoff 4CH. It creates 4 HomeKit switches, and GPIO 0 button can be used to enter in setup mode when you press it and hold more that 10 seconds (for the first 30 seconds since boot):
* {"c":{"l":13,"i":1,"b":[{"g":0,"t":5}]},"a":[{"0":{"r":[{"g":15}]},"1":{"r":[{"g":15,"v":1}]},"b":[{"g":14}]},{"0":{"r":[{"g":12}]},"1":{"r":[{"g":12,"v":1}]},"b":[{"g":0}]},{"0":{"r":[{"g":5}]},"1":{"r":[{"g":5,"v":1}]},"b":[{"g":9}]},{"0":{"r":[{"g":4}]},"1":{"r":[{"g":4,"v":1}]},"b":[{"g":10}]}]}

```
{
  "c": {
    "l": 13,
    "i": 1,
    "b": [
      {
        "g": 0,
        "t": 5
      }
    ]
  },
  "a": [
    {
      "0": {
        "r": [
          {
            "g": 15
          }
        ]
      },
      "1": {
        "r": [
          {
            "g": 15,
            "v": 1
          }
        ]
      },
      "b": [
        {
          "g": 14
        }
      ]
    },
    {
      "0": {
        "r": [
          {
            "g": 12
          }
        ]
      },
      "1": {
        "r": [
          {
            "g": 12,
            "v": 1
          }
        ]
      },
      "b": [
        {
          "g": 0
        }
      ]
    },
    {
      "0": {
        "r": [
          {
            "g": 5
          }
        ]
      },
      "1": {
        "r": [
          {
            "g": 5,
            "v": 1
          }
        ]
      },
      "b": [
        {
          "g": 9
        }
      ]
    },
    {
      "0": {
        "r": [
          {
            "g": 4
          }
        ]
      },
      "1": {
        "r": [
          {
            "g": 4,
            "v": 1
          }
        ]
      },
      "b": [
        {
          "g": 10
        }
      ]
    }
  ]
}
```


#### Sonoff Basic with Switch and Motion Sensor connected to GPIO 14, with status LED, and button to enter "setup mode":
* {"c":{"l":13,"i":1,"b":[{"g":0,"t":5}]},"a":[{"0":{"r":[{"g":12}]},"1":{"r":[{"g":12,"v":1}]},"b":[{"g":0}]},{"t":12,"i":10,"f1":[{"g":14}]}]}

#### Sonoff T2 EU 3 gangs:
* {"c":{"l":13,"i":1,"b":[{"g":0,"t":5}]},"a":[{"0":{"r":[{"g":12}]},"1":{"r":[{"g":12,"v":1}]},"b":[{"g":0}]},{"0":{"r":[{"g":5}]},"1":{"r":[{"g":5,"v":1}]},"b":[{"g":9}]},{"0":{"r":[{"g":4}]},"1":{"r":[{"g":4,"v":1}]},"b":[{"g":10}]}]}

#### Sonoff TH10/16 Heater Thermostat with DHT22 sensor:
* {"c":{"l":13,"i":1,"b":[{"g":0,"t":5}]},"a":[{"t":21,"s":5,"g":14,"0":{"r":[{"g":12}]},"1":{"a":0},"3":{"r":[{"g":12,"v":1}]},"5":{"a":0}}]}

