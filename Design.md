```mermaid
classDiagram
    class User {
        +String id
        +String name
        +String email
        +String role
        +Number rating
        +Boolean verified
        +Date created
        +auth()
        +update()
    }
    
    class CargoOwner {
        +String company
        +Number shipments
        +create()
        +track()
        +rate()
    }
    
    class Driver {
        +String license
        +Number jobs
        +Number earnings
        +Boolean available
        +Object location
        +find()
        +accept()
        +update()
    }
    
    class Shipment {
        +String id
        +String type
        +String pickup
        +String delivery
        +String status
        +Number budget
        +String ownerId
        +String driverId
        +Date pickup
        +create()
        +update()
        +track()
    }
    
    class Application {
        +String id
        +String jobId
        +String driverId
        +Number bid
        +String status
        +Date applied
        +submit()
        +update()
    }
    
    class Vehicle {
        +String id
        +String type
        +String plate
        +Number capacity
        +String driverId
        +Boolean active
        +update()
        +track()
    }
    
    class Payment {
        +String id
        +String type
        +Number amount
        +String status
        +Date created
        +process()
        +escrow()
    }
    
    class Tracking {
        +String id
        +String shipmentId
        +Object location
        +Date updated
        +Array route
        +Number progress
        +update()
        +eta()
    }
    
    class Notification {
        +String id
        +String userId
        +String type
        +String message
        +Boolean read
        +send()
        +read()
    }

    %% Relationships
    User <|-- CargoOwner
    User <|-- Driver
    
    CargoOwner "1" --> "*" Shipment
    Driver "1" --> "*" Application
    Driver "1" --> "1" Vehicle
    
    Shipment "1" --> "*" Application
    Shipment "1" --> "1" Tracking
    Shipment "1" --> "1" Payment
    
    User "1" --> "*" Notification