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
# Scope
This document describes the high level design of the PFC WD feature.
# Definitions/Abbreviation
###### Table 2: Abbreviations
| Definitions/Abbreviation | Description                                |
|--------------------------|--------------------------------------------|
| PFC                      | Priority Flow Control                      |
| WD                       | Watchdog                                   |

# 2 PFC WD Subsystem Requirements Overview
## 2.1 Functional requirements

- Support PFC (M)
- Support PAUSE duration counters (M)
- Support egress ACL for drop mitigation action (S)

# 3 Modules Design
## 3.1 App DB
### 3.1.1 PFC WD Table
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
## 3.2 Counters DB
### 3.2.1 PFC WD Table
    ; Defines schema for pause counters
    key                                    = COUNTERS:rid          ; Port RID
    ; field                                = value
    SAI_PORT_STAT_PFC_0_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 0
    SAI_PORT_STAT_PFC_1_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 1
    SAI_PORT_STAT_PFC_2_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 2
    SAI_PORT_STAT_PFC_3_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 3
    SAI_PORT_STAT_PFC_4_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 4
    SAI_PORT_STAT_PFC_5_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 5
    SAI_PORT_STAT_PFC_6_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 6
    SAI_PORT_STAT_PFC_7_TX_PAUSE_DURATION  = 1*4DIGIT              ; pause duration on queue 7
    SAI_PORT_STAT_PFC_0_RX_PKTS            = 1*4DIGIT              ; pause duration on queue 0
    SAI_PORT_STAT_PFC_1_RX_PKTS            = 1*4DIGIT              ; pause duration on queue 1
    SAI_PORT_STAT_PFC_2_RX_PKTS            = 1*4DIGIT              ; pause duration on queue 2
    SAI_PORT_STAT_PFC_3_RX_PKTS            = 1*4DIGIT              ; pause duration on queue 3
    SAI_PORT_STAT_PFC_4_RX_PKTS            = 1*4DIGIT              ; pause duration on queue 4
    SAI_PORT_STAT_PFC_5_RX_PKTS            = 1*4DIGIT              ; pause duration on queue 5
    SAI_PORT_STAT_PFC_6_RX_PKTS            = 1*4DIGIT              ; pause duration on queue 6
    SAI_PORT_STAT_PFC_7_RX_PKTS            = 1*4DIGIT              ; pause duration on queue 7

