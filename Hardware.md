hw.h provides mappings for all of the user accessible I/O connections on the La Fortuna board. These mappings can also be seen in a graphical representation in pins.txt.

# Naming

Every pin will have a name, as defined in the tables below. The definition of the name should be used for macros provided by this library only - they do not map to anything meaningful in the AVR library. To get the relevant information for an AVR library call, the following can be appended to the end of the macro.

-	`_PORT` - the MCU port that contains the respective I/O port
-	`_DDR` - the MCU port that contains the respective I/O port
-	`_PIN` - the MCU port that contains the respective I/O port

For example: to get the port memory location for the `LED`, you would write `LED_PORT`; to get the data direction memory location you would write `LED_DDR`; and to get the pin number on the port, you would write `LED_PIN`

# By Type

## Output

| Macro | Description | Location          |
|-------|-------------|-------------------|
| `LED` | Front LED   | To right of `LCD` |

## Input

| Macro  | Description                        | Location                 |
|--------|------------------------------------|--------------------------|
| `ROTA` | Clockwise rotation of encoder      | Concentric to center key |
| `ROTB` | Anti-clockwise rotation of encoder | Concentric to center key |
| `SWN`  | North direction key                | North of center key      |
| `SWE`  | East direction key                 | East of center key       |
| `SWS`  | South direction key                | South of center key      |
| `SWW`  | West direction key                 | West of center key       |
| `SWC`  | Center Key                         | Center of direction pad  |

## Input/Output

| Macro | Description | Location          |
|-------|-------------|-------------------|
| `LED` | Front LED   | To right of `LCD` |

# By Hardware

## LED

| Macro | Description | Location          |
|-------|-------------|-------------------|
| `LED` | Front LED   | To right of `LCD` |

## Direction Pad

| Macro | Description         | Location                |
|-------|---------------------|-------------------------|
| `SWN` | North direction key | North of center key     |
| `SWE` | East direction key  | East of center key      |
| `SWS` | South direction key | South of center key     |
| `SWW` | West direction key  | West of center key      |
| `SWC` | Center Key          | Center of direction pad |

## Rotary Encoder

## LCD

## MicroSD Card

## 3.5mm Jack

## Port D

## Port F
