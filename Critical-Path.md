```mermaid
graph LR
    A[Login] --> B[Create Shipment]
    B --> C[Driver Assignment]
    C --> D[Pickup]
    D --> E[Delivery]
    E --> F[Payment]