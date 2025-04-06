#Manage customers sequence diagram

```mermaid
sequenceDiagram
    participant U as User
    participant A as API Endpoints
    participant D as Database

    %% Create Client
    U->>A: POST /api/clients {name, address, phone, email}
    A->>D: Save new Client (name, address, phone, email)
    D-->>A: Client ID
    A-->>U: 201 Created {id, name, address, phone, email}

    %% Read Client(s)
    alt Get Single Client
        U->>A: GET /api/clients/{id}
        A->>D: Fetch Client by ID
        D-->>A: Client Data {id, name, address, phone, email}
        A-->>U: 200 OK {id, name, address, phone, email}
    else Get All Clients
        U->>A: GET /api/clients
        A->>D: Fetch All Clients
        D-->>A: List of Clients
        A-->>U: 200 OK [Client List]
    end

    %% Update Client
    U->>A: PUT /api/clients/{id} {name, address, phone, email}
    A->>D: Update Client by ID (name, address, phone, email)
    D-->>A: Updated Client Data
    A-->>U: 200 OK {id, name, address, phone, email}

    %% Delete Client
    U->>A: DELETE /api/clients/{id}
    A->>D: Remove Client by ID
    D-->>A: Success
    A-->>U: 204 No Content
```