![GateLab 7 cover artwork featuring a circuit board shaped like the number seven](assets/gatelab-cover.jpg)

# GateLab 7
**Digital Logic Trainer Board** · Designed by Abdelrahman Ahmed Saleh

What changes when two inputs go from different to equal? GateLab 7 brings seven logic functions onto one board so you can set inputs with switches, route signals through headers, and compare the results with LEDs.

[Open the circuit schematic (PDF)](./7gates.pdf)

## Inside the board

![Seven labeled logic gate symbols](assets/gate-symbols.svg)

| Gate | Schematic reference | When the output is 1 |
| --- | --- | --- |
| NOT | U5 · 74HC04 | The single input is 0 |
| AND | U6 · 74LS08 | Both inputs are 1 |
| NAND | U10 · 74LS00 | At least one input is 0 |
| OR | U8 · 74LS32 | At least one input is 1 |
| NOR | U4 · 7402 | Both inputs are 0 |
| XOR | U7 · 74LS86 | The inputs differ |
| XNOR | U9 · labeled XNOR | The inputs match |

## Try it · Compare XOR and XNOR

This example sends the same two switch signals to both gates. Follow each output to its own indicator channel.

```mermaid
flowchart LR
    A["Switch A"] --> X["XOR · U7A"]
    B["Switch B"] --> X
    A --> N["XNOR · U9"]
    B --> N
    X --> D["Different"]
    N --> E["Equal"]
    classDef gate fill:#18284a,stroke:#68b8ff,color:#fff
    class X,N gate
```

![XOR indicator lights for 01 and 10 and stays off for 00 and 11](assets/xor-indicator.svg)

Start with both inputs at 0. Flip A to 1 and XOR goes high. Now flip B to 1 as well. The inputs match again, so XNOR goes high and XOR returns to 0.

## Truth table

Read across a row to compare all six two-input gates for the same switch settings.

| A | B | AND | NAND | OR | NOR | XOR | XNOR |
|:-:|:-:|:---:|:----:|:--:|:---:|:---:|:----:|
| 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 1 | 0 | 0 | 1 |

## Trace an inverter

U5A shows the one-input case. Pin 1 receives the signal and pin 2 carries its inverse. Each row below is a separate input setting for the same gate.

```mermaid
flowchart LR
    A["Pin 1 = 0"] --> G["NOT · U5A"] --> H["Pin 2 = 1"]
    B["Pin 1 = 1"] --> K["NOT · U5A"] --> L["Pin 2 = 0"]
    classDef high fill:#14513e,stroke:#65d6a2,color:#fff
    class H,B high
```
