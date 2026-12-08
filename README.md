# Pole-Mounted Battery Storage Controller

The EMS and communications controller I designed at **Alta Vision** (Sri Lanka) for a 40 kW / 85 kWh pole-mounted battery storage unit. It is a mixed-signal, multi-interface board with isolated field buses, Ethernet and cellular uplinks and an on-board AC supply.

<p align="center"><img src="docs/images/controller_3d_top.png" width="640" alt="3D view of the assembled pole-mounted battery storage controller board"><br>
<sub>3D view of the assembled 4-layer controller board: the MCU in the centre, field-bus terminals along the top edge, the Ethernet jack on the left and the LTE modem slot on the right.</sub></p>

**Status:** Schematic and 4-layer PCB layout designed; PCS control bench-verified.

## Background

Rooftop solar on Sri Lanka's low-voltage feeders causes voltage rise, reverse power flow and phase imbalance. A utility plans to mount battery storage on the distribution poles themselves, so the battery can absorb midday solar where the problem happens. This controller sits at the centre of that unit. It links the battery's BMS, the power conversion system (PCS) and the grid-side energy meter, and connects the whole unit to the utility over Ethernet or 4G.

```mermaid
flowchart LR
    BMS["Battery + BMS"] <-->|"CAN FD / RS-485"| C
    C["<b>System controller</b><br/>MCU"]
    C <-->|"isolated CAN +<br/>RS-485 Modbus"| PCS["Power conversion<br/>system (PCS)"]
    C <-->|"isolated Modbus"| EM["Energy meter"]
    C <-->|"Ethernet"| SCADA["Utility SCADA"]
    C <-->|"4G LTE"| RM["Remote monitoring"]
```

## Hardware highlights (4-layer)

- **Processor:** a single high-performance MCU runs the field buses, the network links and the energy-management logic.
- **Field buses:** reinforced-isolated CAN and RS-485 links to the PCS and energy meter, plus CAN FD to the BMS.
- **Uplinks and storage:** Ethernet, an LTE modem and local flash storage.
- **Power:** universal AC input with on-board protection.

## PCS control, bench-verified before the hardware design

I worked out and tested the control sequence over Modbus: taking control of the PCS, setting active power and running reactive-power support. In the reactive-power tests the PCS brought the grid power factor to 1.00. They also showed something that shapes the firmware: the sign of the reactive-power command has to follow the present direction of power flow, not a fixed rule.

---

**Tools:** Altium Designer with Git version control · Python for test analysis
