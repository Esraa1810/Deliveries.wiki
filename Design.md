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
        +Array preferredDrivers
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
        +Array images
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
        +scheduleMaintenance()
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
        +Array route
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
        +Array recommendations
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
    CargoOwner "1" --> "*" Shipment : creates
    TruckDriver "1" --> "*" JobApplication : submits
    TruckDriver "1" --> "1" Vehicle : owns
    
    Shipment "1" --> "*" JobApplication : receives
    Shipment "1" --> "1" TrackingData : has
    Shipment "1" --> "*" Document : contains
    Shipment "1" --> "1" AIInsights : analyzes
    
    JobApplication "1" --> "1" Transaction : generates
    User "1" --> "*" Notification : receives
    TruckDriver "1" --> "1" EarningsReport : has
    
    Transaction "*" --> "1" EarningsReport : contributes_to
    Vehicle "1" --> "*" TrackingData : provides_location
    
    %% Additional relationships
    User "*" --> "*" User : rates
    Shipment "1" --> "*" Transaction : involves_payment