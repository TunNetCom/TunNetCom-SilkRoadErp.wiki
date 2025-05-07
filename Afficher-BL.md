```mermaid
sequenceDiagram
    participant Agent as "Agent Commercial"
    participant ClientApp as "Application Client"
    participant Endpoint as "API /bons-livraison"
    participant Handler as "Query Handler"
    participant DbContext as "EF DbContext"
    participant Database as "Base de Données"

    Agent->>ClientApp: 1. Sélectionne filtres (client, période, statut)
    Agent->>ClientApp: 2. Choisit regroupement (par mois/client)
    activate ClientApp

    ClientApp->>Endpoint: 3. GET /api/bons-livraison?clientId=123&groupBy=mois
    activate Endpoint

    Endpoint->>Handler: 4. Traite(GetBonsLivraisonQuery)
    activate Handler

    Handler->>DbContext: 5. Construit la requête avec :
    DbContext->>Database: 5.1 Filtres (Where)
    DbContext->>Database: 5.2 Regroupement (GroupBy)
    DbContext->>Database: 5.3 Pagination (Take/Skip)
    Database-->>DbContext: 6. → Résultats SQL

    Handler-->>Endpoint: 7. Réponse structurée
    Endpoint-->>ClientApp: 8. 200 OK + données groupées
    deactivate Endpoint

    ClientApp->>Agent: 9. Affiche :
    alt Regroupement par mois
        ClientApp-->>Agent: - Tableau par mois<br>- Total/mois<br>- Détails dépliables
    else Regroupement par client
        ClientApp-->>Agent: - Liste clients<br>- Nombre de BL<br>- Montant total
    end
    deactivate ClientApp