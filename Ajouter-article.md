```mermaid
sequenceDiagram
    participant UI as "Interface Utilisateur"
    participant Client as "Frontend (HTTP Client)"
    participant Endpoint as "Endpoint API Minimal"
    participant Handler as "Command Handler"
    participant DbContext as "EF DbContext"
    participant Database as "Base de Données"

    UI->>Client: 1. Formulaire rempli (référence, libellé, prix)
    activate Client

    Client->>Endpoint: 2. POST /articles (Requête JSON)
    activate Endpoint

    Endpoint->>Handler: 3. Traite(CommandeAjoutArticle)
    activate Handler

    Handler->>DbContext: 4. Vérifie si référence existe déjà
    activate DbContext
    DbContext->>Database: 5. Requête SQL: EXISTS référence
    Database-->>DbContext: 6. → vrai/faux
    deactivate DbContext

    alt Référence existe
        Handler-->>Endpoint: 7a. Erreur: Référence dupliquée
        Endpoint-->>Client: 8a. 409 Conflit + message
        Client-->>UI: 9a. Affiche erreur validation
    else
        Handler->>DbContext: 7b. Ajoute nouvel article
        activate DbContext
        Handler->>DbContext: 8b. Sauvegarde modifications
        DbContext->>Database: 9b. INSERT INTO Articles
        Database-->>DbContext: 10b. → ID généré
        deactivate DbContext

        Handler-->>Endpoint: 11b. Réponse: Article créé
        Endpoint-->>Client: 12b. 201 Créé + données
        Client-->>UI: 13b. Affiche succès + nouvel article
    end

    deactivate Handler
    deactivate Endpoint
    deactivate Client
