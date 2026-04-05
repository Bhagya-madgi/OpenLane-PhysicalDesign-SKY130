# OpenLane Physical Design - SKY130 PDK

## Overview
Complete RTL to GDSII Physical Design implementation using OpenLane EDA flow with Google SKY130 130nm open-source PDK.

## Design
- *Design:* SPM (Serial Peripheral Memory)
- *PDK:* SkyWater SKY130 130nm
- *Tool:* OpenLane v1.0.2

## Physical Design Flow
| Stage | Tool | Status |
|---|---|---|
| Synthesis | Yosys | ✅ Done |
| Floorplanning | OpenROAD | ✅ Done |
| Placement | OpenROAD | ✅ Done |
| CTS | OpenROAD | ✅ Done |
| Routing | TritonRoute | ✅ Done |
| Signoff | Magic + OpenSTA | ✅ Done |

## Results
- ✅ Zero DRC violations
- ✅ No setup violations
- ✅ No hold violations
- ✅ Clean GDSII generated

## Tools Used
- OpenLane v1.0.2
- OpenROAD
- Yosys
- TritonRoute
- Magic
- OpenSTA
- SKY130 PDK

## Setup
- OS: Windows 11
- Platform: WSL2 + Docker Desktop
- Docker Image: ghcr.io/the-openroad-project/openlane

## GDS Layout
Final chip layout viewed in KLayout.

## Author
Bhagyashree
Final Year B.Tech ECE (VLSI Specialization)
