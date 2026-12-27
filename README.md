# BadWallet – Backend

API de portefeuille électronique : dépôts, retraits, transferts entre utilisateurs et paiement de factures. Le backend est composé de deux microservices Spring Boot qui communiquent en HTTP.

**Stack :** Java 17 · Spring Boot 3.2 · Spring Data JPA · WebClient · PostgreSQL · Maven

> Projet académique (Licence 3, 2026), réalisé par Marie Diagne.

## L'écosystème BadWallet

| Repo | Rôle | Technologie |
|---|---|---|
| **badwallet-backend** (ce repo) | API et logique métier | Spring Boot |
| [badwallet-dashboard](https://github.com/MarieDiagne/badwallet-dashboard) | Interface web agent et client | Angular |
| [badwallet-mobile](https://github.com/MarieDiagne/badwallet-mobile) | Application mobile client | Flutter |

## Architecture

```mermaid
flowchart LR
    Web[Dashboard Angular] --> API[badwallet-api :8080]
    Mobile[App Flutter] --> API
    API -->|WebClient| PAY[payment-service :8081]
    API --> DB1[(badwallet_db)]
    PAY --> DB2[(payment_db)]
```

- **badwallet-api** gère les portefeuilles et les transactions. Il sert aussi de proxy vers les factures.
- **payment-service** gère les factures des services `ISM` et `WOYAFAL`.
- Chaque service a sa propre base de données.

## Fonctionnalités

- Création, recherche et liste paginée des portefeuilles
- Dépôt, et retrait avec 1 % de frais plafonnés à 5 000 XOF
- Transfert entre portefeuilles, avec contrôle du solde
- Paiement de la facture du mois ou d'une sélection de factures
- Historique des transactions
- Génération de données de test

## Lancer le projet

**Prérequis :** Java 17+, Maven 3.8+, PostgreSQL

1. Récupérer le code, qui se trouve sur la branche `develop` :

```bash
git clone -b develop https://github.com/MarieDiagne/badwallet-backend.git
```

2. Créer les bases de données :

```sql
CREATE DATABASE badwallet_db;
CREATE DATABASE payment_db;
```

3. Démarrer chaque service dans son propre terminal, avec votre mot de passe PostgreSQL :

```bash
cd badwallet-backend/payment-service
SPRING_DATASOURCE_PASSWORD=votre_mot_de_passe mvn spring-boot:run
```

```bash
cd badwallet-backend/badwallet-api
SPRING_DATASOURCE_PASSWORD=votre_mot_de_passe mvn spring-boot:run
```

4. Générer des données de test :

```bash
curl -X POST "http://localhost:8080/api/wallets/seed?numWallets=10&eventsPerWallet=100"
curl -X POST "http://localhost:8081/api/factures/seed?numWallets=10"
```

Le fichier `test.http` contient des exemples de requêtes à lancer depuis VS Code avec l'extension REST Client.

## API principale (port 8080)

| Méthode | Endpoint | Description |
|---|---|---|
| POST | `/api/wallets` | Créer un portefeuille |
| GET | `/api/wallets?page=0&size=10` | Lister les portefeuilles |
| GET | `/api/wallets/{phone}` | Consulter un portefeuille |
| GET | `/api/wallets/{phone}/balance` | Consulter le solde |
| GET | `/api/wallets/{phone}/transactions` | Consulter l'historique |
| POST | `/api/wallets/{id}/deposit` | Faire un dépôt |
| POST | `/api/wallets/withdraw` | Faire un retrait |
| POST | `/api/wallets/transfer` | Transférer de l'argent |
| POST | `/api/wallets/pay` | Payer la facture du mois |
| POST | `/api/wallets/pay-factures` | Payer plusieurs factures |
| GET | `/api/external/factures/{code}/current` | Factures impayées du mois |
| GET | `/api/external/factures/{code}/periode?debut=…&fin=…` | Factures impayées sur une période |

## Méthode de travail

Développement en GitFlow : une branche `feature/*` par fonctionnalité, intégrée dans `develop`.

## Pistes d'amélioration

- Authentification des utilisateurs (Spring Security, JWT)
- Tests unitaires et d'intégration
- Lancement de l'ensemble avec Docker Compose
