```mermaid
classDiagram
    class User {
        <<abstract>>
        +String id
        +String name
        +String email
        +String phone
        +String role
        +String profilePicture
        +Number rating
        +Boolean isVerified
        +Timestamp createdAt
        +Timestamp lastActive
        +Object preferences
        +authenticate()
        +updateProfile()
        +logout()
    }
    
    class CargoOwner {
        +String companyName
        +String businessLicense
        +Number totalShipments
        +Array~String~ preferredDrivers
        +createShipment()
        +trackShipment()
        +rateDriver()
        +viewAnalytics()
    }
    
    class TruckDriver {
        +String licenseNumber
        +Number completedJobs
        +Number totalEarnings
        +String vehicleId
        +Boolean isAvailable
        +Object currentLocation
        +String workingHours
        +findJobs()
        +acceptJob()
        +updateLocation()
        +manageEarnings()
    }
    
    class Shipment {
        +String id
        +String title
        +String cargoType
        +String pickupLocation
        +String deliveryLocation
        +Object pickupCoordinates
        +Object deliveryCoordinates
        +String status
        +Number budget
        +String cargoOwnerId
        +String assignedDriverId
        +Timestamp pickupDate
        +Timestamp deliveryDate
        +Object requirements
        +Array~String~ images
        +Boolean isUrgent
        +createShipment()
        +updateStatus()
        +calculateRoute()
        +generateTrackingData()
    }
    
    class JobApplication {
        +String id
        +String jobId
        +String driverId
        +String cargoOwnerId
        +Number bidAmount
        +String status
        +String message
        +Number estimatedTime
        +Timestamp appliedAt
        +Timestamp respondedAt
        +Number cargoOwnerRating
        +Object jobInfo
        +Object driverInfo
        +submitApplication()
        +updateStatus()
        +calculateMatch()
    }
    
    class Vehicle {
        +String id
        +String type
        +String licensePlate
        +String model
        +String year
        +Number capacity
        +String driverId
        +Boolean isActive
        +Object currentLocation
        +String fuelType
        +Number mileage
        +Timestamp lastMaintenance
        +updateDetails()
        +trackLocation()
        +scheduleMaintenancnce()
    }
    
    class Transaction {
        +String id
        +String type
        +String fromUserId
        +String toUserId
        +String jobId
        +Number amount
        +String currency
        +String status
        +String paymentMethod
        +Timestamp createdAt
        +Object escrowDetails
        +String disputeId
        +processPayment()
        +createEscrow()
        +resolveDispute()
    }
    
    class Notification {
        +String id
        +String userId
        +String type
        +String title
        +String body
        +Object data
        +String priority
        +Boolean isRead
        +Timestamp createdAt
        +Timestamp readAt
        +sendNotification()
        +markAsRead()
        +scheduleNotification()
    }
    
    class TrackingData {
        +String id
        +String shipmentId
        +Object currentLocation
        +String currentAddress
        +Timestamp lastUpdate
        +Array~Object~ route
        +Timestamp estimatedDelivery
        +Object driverInfo
        +Number progress
        +String nextMilestone
        +updateLocation()
        +calculateETA()
        +generateInsights()
    }
    
    class EarningsReport {
        +String id
        +String userId
        +String period
        +Number totalEarnings
        +Number jobCount
        +Number averagePerJob
        +Object dailyEarnings
        +Timestamp startDate
        +Timestamp endDate
        +Number projectedMonthly
        +generateReport()
        +exportData()
    }
    
    class AIInsights {
        +String id
        +String shipmentId
        +Number deliveryProbability
        +Boolean trafficOptimized
        +String weatherConditions
        +Timestamp estimatedArrival
        +Array~String~ recommendations
        +calculateOptimalRoute()
        +predictDeliveryTime()
        +generateRecommendations()
    }
    
    class Document {
        +String id
        +String shipmentId
        +String userId
        +String type
        +String fileName
        +String url
        +Number fileSize
        +String mimeType
        +Timestamp uploadedAt
        +Boolean isVerified
        +uploadDocument()
        +verifyDocument()
        +deleteDocument()
    }

    %% Inheritance relationships
    User <|-- CargoOwner
    User <|-- TruckDriver
    
    %% Composition and Association relationships
    CargoOwner "1" --> "many" Shipment : creates
    TruckDriver "1" --> "many" JobApplication : submits
    TruckDriver "1" --> "1" Vehicle : owns
    
    Shipment "1" --> "many" JobApplication : receives
    Shipment "1" --> "1" TrackingData : has
    Shipment "1" --> "many" Document : contains
    Shipment "1" --> "1" AIInsights : analyzes
    
    JobApplication "1" --> "1" Transaction : generates
    User "1" --> "many" Notification : receives
    TruckDriver "1" --> "1" EarningsReport : has
    
    Transaction "many" --> "1" EarningsReport : contributes to
    Vehicle "1" --> "many" TrackingData : provides location
    
    %% Additional relationships
    User "many" --> "many" User : rates
    Shipment "1" --> "many" Transaction : involves payment
    
    classDef userClass fill:#E3F2FD
    classDef shipmentClass fill:#E8F5E8
    classDef paymentClass fill:#FFF3E0
    classDef trackingClass fill:#F3E5F5
    classDef serviceClass fill:#FFEBEE
    
    class User,CargoOwner,TruckDriver userClass
    class Shipment,JobApplication shipmentClass
    class Transaction,EarningsReport paymentClass
    class TrackingData,AIInsights trackingClass
    class Notification,Document,Vehicle serviceClass