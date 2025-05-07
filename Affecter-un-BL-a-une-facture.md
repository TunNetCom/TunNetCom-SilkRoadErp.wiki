```mermaid
sequenceDiagram
    participant Agent as "Expert-comptable"
    participant App as "Frontend (HTTP client)"
    participant API as "API /factures"
    participant Handler as "Command Handler"
    participant Db as "EF DbContext"
    participant DB as "Base de Données"

    Agent->>App: 1. Sélectionne BL et "Affecter à facture"
    App->>API: 2. POST /factures/{id}/bons-livraison
    activate API

    API->>Handler: 3. Traite AffecterBonCommand
    activate Handler

    Handler->>Db: 4. Cherche BonLivraison(bonId)
    Db->>DB: 5. SELECT * FROM BonsLivraison WHERE Id = @bonId
    DB-->>Db: 6. Retourne BonLivraison
    Db-->>Handler: 7. Résultat

    alt Bon introuvable ou déjà facturé
        Handler-->>API: 8a. Erreur métier
        API-->>App: 9a. 400 Bad Request
        App-->>Agent: 10a. Affiche erreur
    else Bon valide
        Handler->>Db: 8b. Charge Facture(factureId) avec Bons
        Db->>DB: 9b. SELECT avec JOIN
        DB-->>Db: 10b. Retourne Facture
        Db-->>Handler: 11b. Résultat

        Handler->>Db: 12b. Ajoute Bon à Facture
        Handler->>Db: 13b. Recalcule Total
        Handler->>Db: 14b. Sauvegarde
        Db->>DB: 15b. UPDATE Facture
        DB-->>Db: 16b. Confirme
        Db-->>Handler: 17b. Succès

        Handler-->>API: 18b. Facture mise à jour
        API-->>App: 19b. 200 OK + DTO
        App-->>Agent: 20b. Confirme affectation
    end

    deactivate Handler
    deactivate API