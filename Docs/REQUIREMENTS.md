# NXP Holding Cabinet: System Requirements Specification (SyRS)

Version 0.3 (draft) | December 30, 2026 | Owner: Bob Taylor

## 1. Introduction

### 1.1 Purpose
This is a research and development project. It evaluates whether the NXP MCX N947T microcontroller is a suitable basis for a custom industrial hot food holding cabinet.

### 1.2 Goals
| Goal | How it is measured |
|---|---|
| Decide whether to use the MCX N947T | Pass or fail criteria: TBD (to be determined) |
| Evaluate Ethernet communication (Phase 1) | Ethernet acceptance tests in section 4 |
| Evaluate Controller Area Network (CAN) bus communication (Phase 2) | CAN acceptance tests in section 4 |
| Evaluate embedded artificial intelligence (AI) on the Neural Processing Unit (NPU) (Phase 3) | TBD |

### 1.3 Scope
The system is an industrial hot food holding cabinet with temperature control, humidity control, Internet of Things (IoT) connectivity and machine-to-machine (M2M) connectivity.

IoT connectivity uses Ethernet. M2M connectivity between the cabinet's controllers uses the CAN bus.

The first prototype is the NXP FRDM-MCXN947T development board.

### 1.4 System boundary
| Item | Inside or outside the system |
|---|---|
| Main controller | Inside |
| Dedicated fan, heating element and humidity controllers in larger cabinets | Inside |
| Onsite managed switch and Local Area Network (LAN) | Outside |
| Cloud service | Outside |

### 1.5 Users and stakeholders
| Group | Interest |
|---|---|
| Kitchen operator | Holds food at the selected temperature and humidity |
| Service technician | Diagnoses and repairs the cabinet |
| Site network administrator | Connects the cabinet to the LAN |
| People who eat the food | Could be harmed by food held at the wrong temperature |

### 1.6 Limitations
The development board is for evaluation. It has one Ethernet port at 10/100 megabits per second and one CAN connection.

### 1.7 Definitions
- **Cabinet status data:** measured temperature and measured humidity. Other items: TBD.
- **Dedicated controller:** a separate embedded controller for fans, heating elements or humidity.
- **Main controller:** the controller that uses the microcontroller under evaluation.

## 2. References
- NXP UM12018, FRDM-MCXN947 and FRDM-MCXN947T Board User Manual, Revision 3.0
- NXP SPF-97120, FRDM-MCXN947T schematic
- Safety and food equipment standards: TBD

## 3. Requirements

Status of every requirement in this version: Proposed.

### 3.1 Functions
| ID | Requirement | Rank | Source |
|---|---|---|---|
| 3.1.1 | The system shall control cabinet temperature to the selected temperature setpoint. | Mandatory | Operator |
| 3.1.2 | The system shall control cabinet humidity to the selected humidity setpoint. | Mandatory | Operator |
| 3.1.3 | The system shall continue temperature control when the LAN connection is lost. | Mandatory | Operator |
| 3.1.4 | The system shall run an embedded AI function, TBD, on the NPU. | Optional | Phase 3 goal |

### 3.2 Performance
| ID | Requirement | Rank | Source |
|---|---|---|---|
| 3.2.1 | The system shall hold cabinet temperature within TBD degrees of the temperature setpoint. | Mandatory | Operator |
| 3.2.2 | The system shall hold cabinet humidity within TBD percent of the humidity setpoint. | Mandatory | Operator |

### 3.3 Usability
TBD

### 3.4 Interfaces

#### 3.4.1 Ethernet (Phase 1)
| ID | Requirement | Rank | Source |
|---|---|---|---|
| 3.4.1.1 | The system shall connect to an onsite managed switch through a wired Ethernet port. | Mandatory | Network administrator |
| 3.4.1.2 | The system shall obtain its Internet Protocol (IP) address by TBD method. | Mandatory | Network administrator |
| 3.4.1.3 | The system shall answer a ping from a device on the same LAN within 100 milliseconds. | Mandatory | Service technician |
| 3.4.1.4 | The system shall send cabinet status data over the LAN every TBD seconds. | Mandatory | Phase 1 goal |
| 3.4.1.5 | The system shall send cabinet status data to the cloud service through the Ethernet connection using TBD protocol. | Mandatory | IoT connectivity |
| 3.4.1.6 | The system shall resume LAN communication within TBD seconds after a disconnected Ethernet cable is reconnected. | Mandatory | Service technician |
| 3.4.1.7 | The system shall receive the cloud service's acknowledgment of a status message within 2 seconds of sending the message. | Mandatory | IoT connectivity |

#### 3.4.2 CAN bus (Phase 2)
| ID | Requirement | Rank | Source |
|---|---|---|---|
| 3.4.2.1 | The system shall exchange control data between the main controller and a dedicated fan controller over CAN. | Mandatory | M2M connectivity |
| 3.4.2.2 | The system shall exchange control data between the main controller and a dedicated heating element controller over CAN. | Mandatory | M2M connectivity |
| 3.4.2.3 | The system shall exchange control data between the main controller and a dedicated humidity controller over CAN. | Mandatory | M2M connectivity |

CAN bit rate, message format and timing: TBD

### 3.5 Logical database
TBD

### 3.6 Design constraints
| ID | Requirement | Rank | Source |
|---|---|---|---|
| 3.6.1 | The first prototype shall use the FRDM-MCXN947T development board. | Mandatory | Project goal |
| 3.6.2 | The main controller software shall be written in C and C++. | Mandatory | Owner |
| 3.6.3 | The main controller software shall run on the FreeRTOS real-time operating system (RTOS). | Mandatory | Owner |
| 3.6.4 | The system shall comply with TBD safety and food equipment standards. | Mandatory | Regulations |

### 3.7 System attributes
| ID | Requirement | Rank | Source |
|---|---|---|---|
| 3.7.1 | SAFETY: The system shall turn off the heating elements within TBD seconds after losing a valid temperature measurement. | Mandatory | Hazard: overheating |
| 3.7.2 | SAFETY: The system shall report a fault within TBD seconds after losing CAN communication with a dedicated controller. | Mandatory | Hazard: loss of control |

Hazard severity and likelihood: TBD

Reliability, availability, maintainability and portability: TBD

### 3.8 Security
| ID | Requirement | Rank | Source |
|---|---|---|---|
| 3.8.1 | The system shall reject a setpoint change received from an unauthorized network source. | Mandatory | Risk: unsafe food temperature |
| 3.8.2 | The system shall protect cabinet status data sent to the cloud service from disclosure to unauthorized parties. | Desirable | Risk: loss of confidentiality |

### 3.9 Supporting information
TBD

## 4. Verification

Test results in this version: Not run, except as listed here.

| ID | Date | Result |
|---|---|---|
| 3.4.1.3 | December 30, 2026 | Pass. 4 of 4 pings answered in 0.92 to 2.30 milliseconds, from one laptop on the same LAN. |

| ID | Acceptance test |
|---|---|
| 3.1.1 to 3.1.4 | TBD |
| 3.2.1 to 3.2.2 | TBD |
| 3.4.1.1 | Connect the board to the switch. Confirm that both ends report a link. |
| 3.4.1.2 | Confirm the assigned address in a Wireshark capture. |
| 3.4.1.3 | Ping the board from the laptop. Measure the reply time in Wireshark. |
| 3.4.1.4 | Capture the messages in Wireshark. Confirm the interval and that no numbered message is missing. |
| 3.4.1.5 | TBD |
| 3.4.1.6 | Unplug the cable, reconnect it, and measure the time to the first message in Wireshark. |
| 3.4.1.7 | Send a status message to the cloud service. Measure the time from sending the message to receiving the acknowledgment. |
| 3.4.2.1 to 3.4.2.3 | TBD |
| 3.6.1 to 3.6.3 | Inspect the hardware and the source code. |
| 3.6.4 | TBD |
| 3.7.1 to 3.7.2 | TBD |
| 3.8.1 to 3.8.2 | TBD |

## 5. Appendices

### 5.1 Assumptions and dependencies
- The site provides a managed switch with an available port.
- The site LAN provides a route to the cloud service.
- CAN testing needs a second CAN device: TBD.

### 5.2 Acronyms
| Acronym | Meaning |
|---|---|
| AI | Artificial intelligence |
| CAN | Controller Area Network |
| IoT | Internet of Things |
| IP | Internet Protocol |
| LAN | Local Area Network |
| M2M | Machine-to-machine |
| NPU | Neural Processing Unit |
| RTOS | Real-time operating system |
| SyRS | System Requirements Specification |
| TBD | To be determined |

### 5.3 Change record
| Version | Date | Reason |
|---|---|---|
| 0.1 | December 30, 2026 | First draft |
| 0.2 | December 30, 2026 | Removed the separate M2M interface because it duplicated the CAN bus. Selected FreeRTOS. |
| 0.3 | December 30, 2026 | Set the ping time limit to 100 milliseconds. Added the 2-second cloud acknowledgment requirement. Recorded the first ping test result. |