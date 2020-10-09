# Pinout

|                 | Net             | Connector Pin        |     Pi Name | Pi Pin | Pi Pin | Pi Name      | Connector Pin      | Net          |              |
|-----------------|-----------------|----------------------|------------:|:------:|:------:|--------------|--------------------|--------------|--------------|
| (A) TEMP SENSOR | 3.3V            |                      |        3.3V |    1   |    2   | 5V           | B1, A1             | 5V           | (B) MOISTURE |
| (A) TEMP SENSOR | SDA             |                      | GPIO2 (SDA) |    3   |    4   | 5V           | C1                 | 5V           |  [C] SWITCH  |
| (A) TEMP SENSOR | SCL             |                      | GPIO3 (SCL) |    5   |    6   | GND          |                    | GND          |  [C] SWITCH  |
| (A) TEMP SENSOR | DB18B20 (DATA1) | A2                   |       GPIO4 |    7   |    8   | GPIO14 (TXD) | C2                 | WINDOW       |  [C] SWITCH  |
| (A) TEMP SENSOR | GND             | A6                   |         GND |    9   |   10   | GPIO15 (RXD) | C3                 | DOOR         |  [C] SWITCH  |
| (A) TEMP SENSOR | DHT22 1         | A3 (via level shift) |      GPIO17 |   11   |   12   | GPIO18       | C4                 | VENT         |  [C] SWITCH  |
| (A) TEMP SENSOR | DHT22 2         | A4 (via level shift) |      GPIO27 |   13   |   14   | GND          | C6                 | GND          |  [C] SWITCH  |
| (A) TEMP SENSOR | DB18B20 POWER   | NA                   |      GPIO22 |   15   |   16   | GPIO23       | C5                 | PIR          |  [C] SWITCH  |
|      WINDOW     | 3.3V            | F7, G7               |        3.3V |   17   |   18   | GPIO24       |                    | FAN          |     HEAT     |
|      WINDOW     | STEP2           |                      |      GPIO10 |   19   |   20   | GND          |                    | GND          |     HEAT     |
|      WINDOW     | DIR2            |                      |       GPIO9 |   21   |   22   | GPIO25       |                    | HEAT1        |     HEAT     |
|      WINDOW     | LIMIT1          |                      |      GPIO11 |   23   |   24   | GPIO8        |                    | HEAT2        |     HEAT     |
|      WINDOW     | GND             |                      |         GND |   25   |   26   | GPIO7        |                    | STEP1        |    WINDOW    |
|      WINDOW     | NC              |                      |       ID_SD |   27   |   28   | ID_SC        |                    | NC           |    WINDOW    |
|      WINDOW     | DIR1            |                      |       GPIO5 |   29   |   30   | GND          |                    | GND          |    WINDOW    |
|      WINDOW     | LIMIT2          |                      |       GPIO6 |   31   |   32   | GPIO12       | B2 (via RC filter) | MOISTURE REF | (B) MOISTURE |
|     SPRINKLE    | VALVE1          |                      |      GPIO13 |   33   |   34   | GND          | B6                 | GND          | (B) MOISTURE |
|     SPRINKLE    | VALVE2          |                      |      GPIO19 |   35   |   36   | GPIO16       | B3                 | MOISTURE1    | (B) MOISTURE |
|     SPRINKLE    | VALVE3          |                      |      GPIO26 |   37   |   38   | GPIO20       | B4                 | MOISTURE2    | (B) MOISTURE |
|     SPRINKLE    | GND             |                      |         GND |   39   |   40   | GPIO21       | B5                 | MOISTURE3    | (B) MOISTURE |