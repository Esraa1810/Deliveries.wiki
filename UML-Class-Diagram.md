```mermaid

classDiagram
    class User {
        +String id
        +String name
        +String role
        +createShipment()
        +trackDelivery()
    }
    class Shipment {
        +String id
        +String status
        +Location origin
        +Location destination
        +updateStatus()
    }
    class Driver {
        +String id
        +String vehicle
        +acceptDelivery()
        +updateLocation()
    }
    User "1" -- "*" Shipment
    Shipment "1" -- "1" Driver