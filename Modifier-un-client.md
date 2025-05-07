```mermaid
sequenceDiagram
    participant UI as "Interface Utilisateur"
    participant Client as "Frontend (HTTP Client)"
    participant Endpoint as "Endpoint API Minimal"
    participant Handler as "Command Handler"
    participant DbContext as "EF DbContext"
    participant Database as "Base de Données"

    UI->>Client: 1. Formulaire pré-rempli (données actuelles)
    activate Client

    Client->>Endpoint: 2. GET /clients/{id} (Chargement initial)
    activate Endpoint
    Endpoint->>Handler: 3. Traite(RequêteClientParId)
    Handler->>DbContext: 4. Recherche client par ID
    DbContext->>Database: 5. SELECT WHERE Id=...
    Database-->>DbContext: 6. → Données client
    DbContext-->>Handler: 7. → Client existant
    Handler-->>Endpoint: 8. → Réponse 200 OK
    Endpoint-->>Client: 9. → Données client
    deactivate Endpoint

    UI->>Client: 10. Modifications saisies
    Client->>Endpoint: 11. PUT /clients/{id} (Données modifiées)
    activate Endpoint

    Endpoint->>Handler: 12. Traite(CommandeModifierClient)
    activate Handler

    alt Vérification métier
        Handler->>DbContext: 13. Vérifie règles métier
        DbContext->>Database: 14. Requêtes de validation
        Database-->>DbContext: 15. → Résultats
        DbContext-->>Handler: 16. → Validations

        Handler-->>Endpoint: 17a. Erreurs métier
        Endpoint-->>Client: 18a. 400 Bad Request + erreurs
        Client-->>UI: 19a. Affiche erreurs
    else
        Handler->>DbContext: 17b. Met à jour client
        activate DbContext
        Handler->>DbContext: 18b. Sauvegarde modifications
        DbContext->>Database: 19b. UPDATE Clients SET...
        Database-->>DbContext: 20b. → Confirmation
        deactivate DbContext

        Handler-->>Endpoint: 21b. Réponse: Client modifié
        Endpoint-->>Client: 22b. 200 OK + données client
        Client-->>UI: 23b. Affiche succès
    end

    deactivate Handler
    deactivate Endpoint
    deactivate Client
