# AeroMesh-UAV-Network-Sim

## Environment

- OMNeT++ version: `5.5.1`
- INET version: `inet-4.2.0-cb6c37b3dc`

## Project Overview

This project is an OMNeT++ and INET based UAV network simulation designed to study 3D drone mobility, wireless communication, packet delivery, received signal strength, and node position tracking in an ad hoc aerial network.

The simulation includes multiple UAV nodes and one phone node. UAVs follow BonnMotion-based 3D mobility, while UDP traffic is generated and received between nodes to analyze communication behavior under movement.

## Implemented Changes

### 1. Updates in `UdpSink.h`

The following signal variables were added to support reception power and position logging:

- `arrivalSignal`
- `posXSignal`
- `posYSignal`
- `posZSignal`

These signals are used to record:

- received signal strength
- X coordinate of the UAV
- Y coordinate of the UAV
- Z coordinate of the UAV

### 2. Updates in `UdpSink.cc`

The following header files were included:

```cpp
#include "inet/common/ModuleAccess.h"
#include "inet/mobility/contract/IMobility.h"
The initialize(int stage) function was extended to:

initialize packet counters
read simulation parameters such as localPort, startTime, and stopTime
create the self-message timer
register new signals for:
arrival
posX
posY
posZ
The socketDataArrived() function was updated to:

read the received signal power using SignalPowerInd
convert received power into dBm
log RSSI values
access the node mobility module
obtain the current UAV coordinates
emit X, Y, and Z position values as simulation signals
continue normal packet processing
3. Updates in UdpSink.ned
New signal and statistic definitions were added to record communication and mobility data:

arrival signal for received power
rxPower statistic for RSSI values
posX statistic for X-axis movement
posY statistic for Y-axis movement
posZ statistic for Z-axis movement
These statistics are recorded as vectors and summary statistics for later analysis.

4. Updates in UdpBasicApp.cc
The following header file was added:

#include "inet/mobility/contract/IMobility.h"
The finish() function was extended to:

get the final position of the node from the mobility module
record:
posX
posY
posZ
record:
packets sent
packets received
This allows final node state and communication results to be stored at the end of the simulation.

Simulation Configuration
The network is defined in UAVnetwork.ned and contains:

multiple UAV hosts
one phone node
IPv4 configurator
radio medium
integrated visualizer
The simulation settings in omnetpp.ini configure:

3 UAV hosts
ad hoc wireless nodes
IEEE 802.11 scalar radio medium
BonnMotion 3D mobility
UDP traffic from the phone node to UAVs
UDP sink applications running on each UAV
Output Data
The simulation records:

received signal strength
packet transmission and reception counts
UAV coordinates in 3D space
Exporting Results to CSV
After running the simulation, the result files can be exported to CSV using:

scavetool x *.sca *.vec -o demo.csv
This command extracts scalar and vector results into a CSV file for further analysis in spreadsheet or plotting tools.

Files Included
UAVnetwork.ned
omnetpp.ini
omnetpp3D.ini
Makefile
Demo.anf
move3D
movements
readme.txt
Purpose
This project can be used for:

UAV communication analysis
aerial ad hoc network experiments
RSSI-based mobility studies
smart city and drone networking research
simulation result generation for academic work
