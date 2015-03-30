hw.h provides mappings for all of the user accessible I/O connections on the La Fortuna board. These mappings can also be seen in a graphical representation in pins.txt.

# Naming

Every pin will have a name, as defined in the tables below. The definition of the name should be used for macros provided by this library only - they do not map to anything meaningful in the AVR library. To get the relevant information for an AVR library call, the following can be appended to the end of the macro.

-	`_PORT` - the MCU port that contains the respective I/O port
-	`_DDR` - the MCU port that contains the respective I/O port
-	`_PIN` - the MCU port that contains the respective I/O port

For example: to get the port memory location for the `LED`, you would write `LED_PORT`; to get the data direction memory location you would write `LED_DDR`; and to get the pin number on the port, you would write `LED_PIN`

# Visual

## Front

```
                                 ┌─│─┐
             ┌┐                  │USB│                  ┌┐
  ╭──────────┴┴──────────────────┴─│─┴──────────────────┴┴──────────╮
  │         RESET       La Ruota  Della Fortuna       [AUD_]        │
  │    ╭───────────────────────────│───────────────────────────╮ USB│
  │    │ LCD DATA                  ┊ LCD CONTROL               │  ╭─┤
  │    │ ‾‾‾‾‾‾‾‾                  ┊ ‾‾‾‾‾‾‾‾‾‾‾               │  │ ├┐
  │    │                           ┊                           │  │ ├┘
  │    │ Data Bit 0:      [LCD_D0] ┊ Reset:          [LCD_RST] │  │ │
  │    │ Data Bit 1:      [LCD_D1] ┊                           │  ╰─┤
  │    │ Data Bit 2:      [LCD_D2] ┊ Data/Command:    [LCD_DC] │ BAT│
  │    │ Data Bit 3:      [LCD_D3] ┊ Read Enable:     [LCD_RD] │    │
  │    │ Data Bit 4:      [LCD_D4] ┊ Write Enable:    [LCD_WR] │    │
  │    │ Data Bit 5:      [LCD_D5] ┊                           │    │
  │    │ Data Bit 6:      [LCD_D6] ┊ Frame Mark:   [LCD_FMARK] │    │
  │    │ Data Bit 7:      [LCD_D7] ┊ Vert Sync:    [LCD_VSYNC] │    │
  │    │                           ┊                           │    │
  │    ╰───────────────────────────│───────────────────────────╯ ◯  │
  │                                                            [LED]│
  │                 ╷──────────────│──────────────╷                 │
  │                ╱               ^               ╲                │
  │               ╱              [SWN]              ╲               │
  │              ╱       ╷─────────│─────────╷       ╲              │
  │             ╱       ╱  ↶[ROTA]   [ROTB]↷  ╲       ╲             │
  │            ╱       ╱    ...............    ╲       ╲            │
  │           ╱       ╱    .               .    ╲       ╲           │
  │          ╱       ╱    .                 .    ╲       ╲          │
  │         ╶       ╶    .   ╭─────│─────╮   .    ╴       ╴         │
  │         │       │   .    │           │    .   │       │         │
  │         │       │   .    │           │    .   │       │         │
  │         ─<[SWW] │   .    ─   [SWC]   ─    .   ─ [SWE]>─         │
  │         │       │   .    │           │    .   │       │         │
  │         │       │   .    │           │    .   │       │         │
  │         ╶       ╶    .   ╰─────│─────╯   .    ╴       ╴         │
  │          ╲       ╲    .                 .    ╱       ╱          │
  │           ╲       ╲    .               .    ╱       ╱           │
  │            ╲       ╲    ...............    ╱       ╱            │
  │             ╲       ╲                     ╱       ╱             │
  │              ╲       ╵─────────│─────────╵       ╱              │
  │               ╲              [SWS]              ╱               │
  │                ╲               v               ╱                │
  │                 ╵──────────────│──────────────╵                 │
  │                                                                 │
  ╰────────────────────────────────│────────────────────────────────╯
```

## Input/Output Ports (Rear)

```
                                                           F
       ┌───────┐                                       ┌───────┐
       │ G   V │                                 [F1]  │ 1   0 │ [F0]
  [D6] │ 6   7 └┐ [D7]                           [F3] ┌┘ 3   2 │ [F2]
  [D4] │ 4   5  │ [D5]                           [F5] │  5   4 │ [F4]
  [D2] │ 2   3 ┌┘ [D3]                           [F7] └┐ 7   6 │ [F6]
  [D0] │ 0   1 │  [D1]                                 │ V   G │
       └───────┘                                       └───────┘
           D
```

## Audio Jack

```
       AUD_TIP
   ╭╮╱
   ┝┥_ AUD_RING
   ┝┥
   ││─ AUD_SLEVE
  ╭┴┴╮
  ┊  ┊
```

## MicroSD Card

```
  ╭──────────────────────────╮          ╭────────╮
  │                           ╲         │ [SD_CD] ╲ Card Detect
  │                            ╰────────╯          ╲
  │                                                 ╲
  │                                                  ╰──────────────╮
  │                                                     ┌───────┐   │
  │                            Not connected            │   1   │   │
  │                                                     ╞═══════╡   │
  │                            SPI Card Select: [SD_CS] │   2   │   │
  │                                                     ╞═══════╡   │
  │                            SPI Data In:     [SD_DI] │   3   │   │
  │                                                     ╞═══════╧═╕ │
  │                            VDD (Power)              │   4     │ │
  │                                                     ╞═══════╤═╛ │
  │                            SPI Clock:      [SD_CLK] │   5   │   │
  │                                                     ╞═══════╧═╕ │
  │                            GND (Ground)             │   6     │ │
  │                                                     ╞═══════╤═╛ │
  │                            SPI Data Out:    [SD_DO] │   7   │   │
  │                                                     ╞═══════╡   │
  │                            Not connected            │   8   │   │
  │                                                     └───────┘   │
  ╰────────────────────────────────│────────────────────────────────╯
```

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
