
```mermaid 
    sequenceDiagram
    Browser->>A: Place order 
    Webapp Order->>Credit Card API: Place order
    Credit Card API->>Acquisition API: Place order
    Acquisition API->>Order Mediator API: Place order
    participant Browser
    box PCI Landing Zone
    participant Webapp Order
    participant Credit Card API
    end
    box Customer Apps Landing Zone
    participant Acquisition API 
    participant Order Mediator API
    end
```
