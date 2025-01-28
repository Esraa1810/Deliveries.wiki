```mermaid

graph TD
   User((Cargo Manager))
   Driver((Truck Driver))
   Admin((Admin))

   subgraph Shipment Management
       S1[Create Shipment]
       S2[Track Shipment]
       S3[Manage Documents]
       S4[Process Payment]
   end

   subgraph Driver Functions
       D1[View Available Jobs]
       D2[Accept Delivery]
       D3[Update Status]
       D4[Upload Proof]
   end

   subgraph Admin Functions
       A1[Manage Users]
       A2[View Analytics]
       A3[Handle Support]
   end

   User --> S1
   User --> S2
   User --> S3
   User --> S4

   Driver --> D1
   Driver --> D2
   Driver --> D3
   Driver --> D4

   Admin --> A1
   Admin --> A2
   Admin --> A3

   D3 --> S2
   D4 --> S3