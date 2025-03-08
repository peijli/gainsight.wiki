# Gain Cell Estimations for Frontend Analytics

This document provides a detailed overview of the gain cell estimations for the frontend analytics. 
The estimations are categorized into different sections, including retention time, area, and power consumption.
We try to provide sources for all the raw data, as well the derivation process for any derived data -- this may come in handy during the writing of the MICRO manuscript.

## Retention Time
 
All retention time estimates are based on Shuhan's VLSI manuscript.

## Area

In terms of accounting for peripheral circuits, we assume that the silicon area efficiency of the gain cell is 60%.
This means that 40% of the estimated area is used for peripheral circuits.

### SRAM

```
[1] G. Yeap et al., “2nm Platform Technology Featuring Energy-Efficient Nanosheet Transistors and Interconnects Co-Optimized with 3DIC for AI, HPC and Mobile SoC Applications,” in 2024 IEEE International Electron Devices Meeting (IEDM), Dec. 2024, pp. 1–4. doi: 10.1109/IEDM50854.2024.10873475.
[2] G. Yeap et al., “5nm CMOS Production Technology Platform featuring full-fledged EUV, and High Mobility Channel FinFETs with densest 0.021µm2 SRAM cells for Mobile SoC and High Performance Computing Applications,” in 2019 IEEE International Electron Devices Meeting (IEDM), Dec. 2019, p. 36.7.1-36.7.4. doi: 10.1109/IEDM19573.2019.8993577.
```

TSMC's estimates for SRAM density on their 5nm process is approximately 32.2 Megabits per square millimeter.
This is equivalent to about 0.031 um^2 per bit.
Another of TSMC's publications put the bit cell size at 0.021 um^2.

### Silicon Gain Cell

```
[1] R. Giterman, A. Shalom, A. Burg, A. Fish, and A. Teman, “A 1-Mbit Fully Logic-Compatible 3T Gain-Cell Embedded DRAM in 16-nm FinFET,” IEEE Solid-State Circuits Letters, vol. 3, pp. 110–113, 2020, doi: 10.1109/LSSC.2020.3006496.
```

Using Giterman's estimation for a 3-transistor silicon gain cell with a height of two poly pitches and width of eight diffusion pitches.
Even though Giterman's original paper is for a 16nm FinFET process, we can use the same area estimation for the TSMC 7nm process.

> **TODO: talk to Allen about how to cite specifications for the TSMC 7nm process**

> In a typical 5 nm logic process, the contact-poly pitch (CPP) is 44-50 nm, the minimum metal pitch (MPP) is around 30-32 nm. And the overlay budget is estimated to be 2.5 nm (on product overlay).

The TSMC 7nm process has a poly pitch of 34nm and a diffusion pitch of 24nm, which gives the height of the gain cell as 68nm and the width as 192nm.
The area of the 7nm silicon gain cell is then calculated as 
```
Area = Height * Width
Area = 68nm * 192nm = 13,056nm^2
```
This is equivalent to 0.013056um^2.

### Hybrid and Oxide Gain Cells

> TODO: talk to Lixian about sources for 5nm area estimations

There are two distinct measurements of area for hybrid and oxide gain cells: silicon area and total area including oxide layers manufactured at BEOL processes.
Especially in the case of oxide gain cells, the bit cells will not account for any silicon area since they are fabricated entirely in oxide.
Only the peripheral circuits -- estimated to be 40% of the oxide gain cell area -- will be fabricated in silicon.

## Power

Due to a lack of data especially at smaller process nodes, we will approximate the write power of the gain cells to be the same as the read power.
We also assume that refreshes correspond to one write operation followed by one read operation, for each refresh operation done to each cache line or cache block.

All power estimates are from Shuhan's potetially confidential data while working with NVIDIA, except for the silicon gain cell power estimates which are from Giterman's paper.
In order to obfuscate the data, we will express the power estimates nomalized to the power of a 5nm SRAM cell -- thus, we can express the power of the gain cells as a ratio to the SRAM cell power.

### Silicon Gain Cell

One asssumption we are making is that the ratio of the power of the silicon gain cell to the power of the SRAM cell wouldn stay constant across all process nodes.
We can acquire the power of the 16nm SRAM cell from NVMExplorer, the power of 16nm silicon gain cell from Giterman's paper, and the power of the 5nm SRAM cell from Shuhan's proprietary data.
