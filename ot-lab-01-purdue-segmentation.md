# OT Lab 01: Purdue Model & IT/OT Segmentation (Oil & Gas Pipeline)

## Objective
Map a midstream oil & gas pipeline facility across the Purdue Enterprise Reference Architecture (Levels 0–5) to demonstrate how the Industrial DMZ (Level 3.5) isolates critical physical controls from corporate IT threats.

## Architecture Diagram

```mermaid
flowchart TB
    subgraph IT ["Enterprise IT Network"]
        L5["Level 5: Corporate Enterprise (Internet, Cloud, Email)"]
        L4["Level 4: Business Logistics (Laptops, ERP, Payroll)"]
    end

    subgraph DMZ ["Level 3.5: Industrial DMZ (The Airlock)"]
        IDMZ["Firewalls / Jump Host / Read-Only Data Historian"]
    end

    subgraph OT ["Operational Technology (OT) Network"]
        L3["Level 3: Site Operations (Engineering Workstations, Patching)"]
        L2["Level 2: Supervisory Control (SCADA / HMI Dashboards)"]
        L1["Level 1: Basic Control (PLCs / RTUs)"]
        L0["Level 0: Physical Process (Pressure Sensors, Valves, Pumps)"]
    end

    L5 <--> L4
    L4 -.->|Strictly Filtered Traffic| IDMZ
    IDMZ -.->|No Direct IT-to-PLC Path| L3
    L3 <--> L2
    L2 <--> L1
    L1 <--> L0
