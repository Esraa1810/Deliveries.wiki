# Architecture

# Design
```mermaid

classDiagram
    class User {
        String id
        String name
        String role
    }
    
    class Shipment {
        String id
        String origin
        String destination
        String status
        String driverId
        Number price
        Timestamp createdAt
    }
    
    class Vehicle {
        String id
        String type
        String licensePlate
        String driverId
    }
    
    class Transaction {
        String id
        String shipmentId
        Number amount
        String status
        Timestamp date
    }
    
    class Document {
        String id
        String shipmentId
        String type
        String url
    }

    User "1" -- "many" Shipment : manages
    Vehicle "1" -- "many" Shipment : assigned-to
    User "1" -- "many" Shipment : receives notifications
    Shipment "1" -- "many" Document : has
