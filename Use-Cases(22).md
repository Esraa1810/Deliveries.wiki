```mermaid

graph TD
   CargoManager(("CARGO MANAGER")):::mainUser
   TruckDriver(("TRUCK DRIVER")):::mainUser

   subgraph "Cargo Functions"
       C1["CREATE SHIPMENT"]:::bigFont
       C2["TRACK SHIPMENTS"]:::bigFont
       C3["MANAGE DOCUMENTS"]:::bigFont
       C4["PROCESS PAYMENT"]:::bigFont
       C5["RATE DRIVERS"]:::bigFont
   end

   subgraph "Driver Functions"
       D1["VIEW AVAILABLE JOBS"]:::bigFont
       D2["ACCEPT DELIVERY"]:::bigFont
       D3["UPDATE STATUS"]:::bigFont
       D4["UPLOAD PROOF"]:::bigFont
       D5["RATE CLIENTS"]:::bigFont
   end

   CargoManager --> C1
   CargoManager --> C2
   CargoManager --> C3
   CargoManager --> C4
   CargoManager --> C5

   TruckDriver --> D1
   TruckDriver --> D2
   TruckDriver --> D3
   TruckDriver --> D4
   TruckDriver --> D5

   D3 --> C2
   D4 --> C3

   classDef mainUser fill:#1B4965,stroke:#333,stroke-width:4px,color:white,font-size:26px,font-weight:bold;
   classDef bigFont font-size:24px,font-weight:bold;