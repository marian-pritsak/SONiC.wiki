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
    key           = PFC_WD_TABLE:config     ; configuration for watchdog
    ; field       = value
    state         = "enabled"/"disabled"    ; state of WD as configured by user
    t0            = 1*3DIGIT                ; 
                                            ; table defines the match/action a
                                            ; specific set of match and actions.
    ports         = [0-max_ports]*port_name ; the ports to which this ACL
                                            ; table is applied, can be emtry
                                            ; value annotations
    port_name     = 1*64VCHAR               ; name of the port, must be unique
    max_ports     = 1*5DIGIT                ; number of ports supported on the chip