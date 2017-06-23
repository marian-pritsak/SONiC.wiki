# PFC Watchdog in SONiC
# High Level Design Document
### Rev 0.1

# Table of Contents
  * [List of Tables](#list-of-tables)
  * [Revision](#revision)
  * [About this Manual](#about-this-manual)
  * [Scope](#scope)
  * [Definitions/Abbreviation](#definitionsabbreviation)

# List of Tables
* [Table 1: Revision](#revision)
* [Table 2: Abbreviations](#definitionsabbreviation)

###### Revision
| Rev |     Date    |       Author       | Change Description                |
|:---:|:-----------:|:------------------:|-----------------------------------|
| 0.1 |             | Marian Pritsak     | Initial version                   |

# About this Manual
This document provides general information about the PFC Watchdog feature implementation in SONiC.
PFC watchdog is designed to detect and mitigate PFC storm received for each port. PFC pause frames are used in lossless Ethernet to pause the link partner from sending packets. Such back-pressure mechanism could propagate to the whole network and cause the network stop forwarding traffic. PFC watchdog is to detect abnormal back-pressure caused by receiving excessive PFC pause frames, and mitigate such situation by disabling PFC caused pause temporarily. PFC watchdog has three functional blocks, i.e. detection, mitigation and restoration.
# Scope
This document describes the high level design of the PFC WD feature.
# Definitions/Abbreviation
###### Table 2: Abbreviations
| Definitions/Abbreviation | Description                                |
|--------------------------|--------------------------------------------|
| PFC                      | Priority Flow Control                      |
| WD                       | Watchdog                                   |
| ACL                      | Access Control List                        |

# 1 PFC WD Subsystem Requirements Overview
## 1.1 Functional requirements

- Support PAUSE duration counters (M)
- Support egress ACL for drop mitigation action (S)

# 2 Modules Design
## 2.1 App DB
### 2.1.1 PFC WD Table
    ; Defines PFC WD configuration
    key                                    = PFC_WD_TABLE:config   ; configuration for watchdog
    ; field                                = value
    state                                  = "enabled"/"disabled"  ; state of WD as configured by user
    t0                                     = 1*3DIGIT              ; t0 pause duration in msecs time after which
                                                                   ; queue is considered to be in PFC
                                                                   ; storm, and watchdog action is triggered.
    t1                                     = 1*3DIGIT              ; t1 time in msecs after which
                                                                   ; queue in PFC storm state is
                                                                   ; restored if no pause frames were received.
    action                                 = "drop"/"forward"      ; action taken by watchdog in case
                                                                   ; of PFC storm detection.
## 2.2 Counters DB
### 2.2.1 PFC WD Port Table
    ; Defines schema for pause counters
    key                                    = "COUNTERS":"oid"      ; Port OID
    ; field                                = value
    SAI_PORT_STAT_PFC_0_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 0
    SAI_PORT_STAT_PFC_1_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 1
    SAI_PORT_STAT_PFC_2_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 2
    SAI_PORT_STAT_PFC_3_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 3
    SAI_PORT_STAT_PFC_4_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 4
    SAI_PORT_STAT_PFC_5_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 5
    SAI_PORT_STAT_PFC_6_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 6
    SAI_PORT_STAT_PFC_7_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 7
    SAI_PORT_STAT_PFC_0_RX_PKTS            = 1*7DIGIT              ; pause duration on queue 0
    SAI_PORT_STAT_PFC_1_RX_PKTS            = 1*7DIGIT              ; pause duration on queue 1
    SAI_PORT_STAT_PFC_2_RX_PKTS            = 1*7DIGIT              ; pause duration on queue 2
    SAI_PORT_STAT_PFC_3_RX_PKTS            = 1*7DIGIT              ; pause duration on queue 3
    SAI_PORT_STAT_PFC_4_RX_PKTS            = 1*7DIGIT              ; pause duration on queue 4
    SAI_PORT_STAT_PFC_5_RX_PKTS            = 1*7DIGIT              ; pause duration on queue 5
    SAI_PORT_STAT_PFC_6_RX_PKTS            = 1*7DIGIT              ; pause duration on queue 6
    SAI_PORT_STAT_PFC_7_RX_PKTS            = 1*7DIGIT              ; pause duration on queue 7
    SAI_QUEUE_STAT_CURR_OCCUPANCY_BYTES_0  = 1*7DIGIT              ; out queue 0 current occupancy in bytes
    SAI_QUEUE_STAT_CURR_OCCUPANCY_BYTES_1  = 1*7DIGIT              ; out queue 1 current occupancy in bytes
    SAI_QUEUE_STAT_CURR_OCCUPANCY_BYTES_2  = 1*7DIGIT              ; out queue 2 current occupancy in bytes
    SAI_QUEUE_STAT_CURR_OCCUPANCY_BYTES_3  = 1*7DIGIT              ; out queue 3 current occupancy in bytes
    SAI_QUEUE_STAT_CURR_OCCUPANCY_BYTES_4  = 1*7DIGIT              ; out queue 4 current occupancy in bytes
    SAI_QUEUE_STAT_CURR_OCCUPANCY_BYTES_5  = 1*7DIGIT              ; out queue 5 current occupancy in bytes
    SAI_QUEUE_STAT_CURR_OCCUPANCY_BYTES_6  = 1*7DIGIT              ; out queue 6 current occupancy in bytes
    SAI_QUEUE_STAT_CURR_OCCUPANCY_BYTES_7  = 1*7DIGIT              ; out queue 7 current occupancy in bytes
    SAI_QUEUE_STAT_PACKETS_0               = 1*7DIGIT              ; queue 0 tx packets count
    SAI_QUEUE_STAT_PACKETS_1               = 1*7DIGIT              ; queue 1 tx packets count
    SAI_QUEUE_STAT_PACKETS_2               = 1*7DIGIT              ; queue 2 tx packets count
    SAI_QUEUE_STAT_PACKETS_3               = 1*7DIGIT              ; queue 3 tx packets count
    SAI_QUEUE_STAT_PACKETS_4               = 1*7DIGIT              ; queue 4 tx packets count
    SAI_QUEUE_STAT_PACKETS_5               = 1*7DIGIT              ; queue 5 tx packets count
    SAI_QUEUE_STAT_PACKETS_6               = 1*7DIGIT              ; queue 6 tx packets count
    SAI_QUEUE_STAT_PACKETS_7               = 1*7DIGIT              ; queue 7 tx packets count

## 2.3 Action Handlers
As different platforms might choose different actions to be performed for mitigation and restoration, PfcWdAction class is defined to provide common interface for these handlers:
```cpp
class PfcWdAction
{
   virtual sai_status_t MitigateHandler(sai_object_t port, uint32_t queueId);
   virtual sai_status_t RestoreHandler(sai_object_t port, uint32_t queueId);
};
```
Currently drop and forward actions are defined and provide corresponding mark and unmark handlers.

## 2.4 Events for Resetting PFC WD
There is a set of external events that can fully or partially invalidate current state of watchdog.
### 2.4.1 Counters Reset
In case of resetting counters PFC WD is in undefined state and should skip one polling interval.
### 2.4.2 Port Going Down
In case if port's state changes to DOWN, all queues marked as stormed, are restored.
### 2.4.3 Queue Reconfiguration
Queue configuration must be going through PFC WD proxy in order to make it update its internal state. If PFC is disabled on a queue that was marked as stormed, queue will be restored.

# 3 Flows
## 3.1 Reading SAI Counters
All port counters are stored in Counters DB. In order to have all required information from hardware, watchdog needs to extend it by making syncd read following values from SAI: SAI_PORT_STAT_PFC_[queue]_TX_PAUSE_DURATION, SAI_PORT_STAT_PFC_[queue]_RX_PKTS, SAI_QUEUE_STAT_CURR_OCCUPANCY_BYTES, SAI_QUEUE_STAT_PACKETS.

# [counters thread flow]

## 3.2 Watchdog Main Thread
Watchdog is a separate thread running as part of orchagent daemon. It is responsible for three main tasks - PFC storm detection, mitigation and restoration.

# [WD thread flow]

## 3.3 WD Forward Action
### 3.3.1 Detect Handler
Forward action mitigation handler disables PFC on marked queue and sets its reserved buffer to 0.

# [Forward action mark handler flow]

### 3.3.2 Restore Handler
Forward action restoration handler returns reserved buffer value to initial value and enables PFC on unmarked queue.

# [Forward action unmark handler flow]

## 3.3 WD Drop Action

# [TBD]

# [TODO: Logging]