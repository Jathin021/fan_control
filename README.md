
Project Overview
Fan ON/OFF control using STM32F103C8T6 (Sparrow board) with a 5V relay module, controlled by a push button on PA0.

Hardware Required
Sparrow STM32F103C8T6 board

5V Relay module

12V DC Fan

12V Battery / Power supply

Push button

10kΩ resistor (1 piece)

Jumper wires

Breadboard

Wiring Connections
Relay Signal Side (Sparrow → Relay)
Sparrow Pin	Relay Pin	Note
5V	VCC	Relay power
GND	GND	Common ground
PB0	IN	Signal pin
3.3V	IN (via 10kΩ)	Pull-up resistor fix
⚠️ Important Fix: Connect a 10kΩ resistor between Sparrow 3.3V and Relay IN pin. Also connect Sparrow PB0 directly to Relay IN pin. Both 3.3V (through 10kΩ) and PB0 connect to the same IN pin. This fixes the weak GPIO drive issue.

text
Sparrow 3.3V ──── 10kΩ ──┐
                          ├──── Relay IN
Sparrow PB0  ─────────────┘
Relay Power Side (Relay → Fan → Battery)
From	To	Note
12V Battery (+)	Relay COM	Common terminal
Relay NO	Fan (+)	Normally Open
Fan (-)	12V Battery (-)	Complete circuit
text
12V Battery(+) ──→ Relay COM
                   Relay NO ──→ Fan(+)
12V Battery(-) ──────────────── Fan(-)
Button Connection
Sparrow Pin	Button
PA0	Button Leg 1
GND	Button Leg 2
No resistor needed — internal PULLUP used in code.

Logic Analyzer (for debug output)
Sparrow Pin	Logic Analyzer
PA9	CH0
GND	GND
Complete Wiring Diagram
text
                    SPARROW BOARD
                 ┌──────────────────┐
    Logic CH0 ←──┤ PA9              │
    Button    ───┤ PA0          5V  ├──────────────→ Relay VCC
    Button    ───┤ GND          GND ├──────────────→ Relay GND
                 │              PB0 ├──────────────→ Relay IN
                 │             3.3V ├──── 10kΩ ───→ Relay IN
                 └──────────────────┘

         RELAY MODULE
      ┌──────────────────┐
      │ VCC  GND   IN    │
      │                  │
      │ COM   NO   NC    │
      └──┬────┬──────────┘
         │    └──────────────────→ Fan (+)
    12V Battery (+)

    Fan (-) ──────────────────→ 12V Battery (-)
Software Setup
CubeMX Configuration
Pin	Mode	Setting
PB0	GPIO_Output	Push Pull, No Pull, Low speed
PA0	GPIO_EXTI0	Falling Edge, Pull-up
PC13	GPIO_Output	Push Pull (onboard LED)
USART1	Async	115200 baud
NVIC	EXTI line0	Enable, Priority 0
How It Works
text
Button Press → EXTI0 Interrupt fires
            → ISR sets btn_flag = 1
            → Main loop detects flag
            → Toggles fan state

Fan ON  → PB0 = LOW  → Relay coil energizes → NO closes → 12V circuit complete → Fan runs
Fan OFF → PB0 = HIGH → Relay coil off        → NO opens  → 12V circuit broken   → Fan stops
Relay Type
Active LOW relay module

IN = LOW (0V) → Relay ON ✅

IN = HIGH (3.3V) → Relay OFF ✅

Expected Serial Output (Saleae @ 115200)
text
================================
  Fan Control — Active LOW
  Press PA0 to Toggle Fan
================================
>>> FAN ON  | PB0=LOW  | Relay CLOSED | Fan Running
>>> FAN OFF | PB0=HIGH | Relay OPEN   | Fan Stopped
>>> FAN ON  | PB0=LOW  | Relay CLOSED | Fan Running
Troubleshooting
Problem	Cause	Fix
Problem	Cause	Fix
Relay LED changes but fan off	Weak GPIO signal	Add 10kΩ from 3.3V to IN ✅
Relay not clicking	VCC not 5V	Use 5V pin not 3.3V
Multiple toggles per press	Bounce	200ms debounce in code
Fan runs at boot	Relay active at startup	Code sets PB0 HIGH at boot
No serial output	Wrong UART	Use USART1 PA9 not USART2
Key Notes
Always use 5V for relay VCC — 3.3V is not enough

The 10kΩ pull-up from 3.3V is required for this relay module

Relay is Active LOW — PB0 LOW = Fan ON

LED PC13 mirrors fan state — ON when fan runs

Button debounce = 200ms in ISR
