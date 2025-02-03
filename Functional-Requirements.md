```mermaid

graph LR
    subgraph User Functions
        A[User Registration<br>Sign up, profile creation<br>and account management]
        B[Shipment Management<br>Create, edit and track<br>delivery orders]
        C[Real-time Tracking<br>Live location updates and<br>delivery status monitoring]
        D[Payment Processing<br>Secure transactions and<br>payment history]
    end
    subgraph Admin Functions
        E[User Management<br>Monitor and manage user<br>accounts and permissions]
        F[Analytics Dashboard<br>Performance metrics and<br>business insights]
        G[System Configuration<br>Platform settings and<br>integration management]
    end

    A --> B
    B --> C
    C --> D
    E --> F
    F --> G