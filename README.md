# TP 15 - Service GraphQL avec Spring Boot

Ce projet implémente un service bancaire utilisant GraphQL avec Spring Boot, permettant la gestion de comptes et de transactions.

## 🚀 Fonctionnalités

### Gestion des Comptes
- **Créer un compte** : `saveCompte`
- **Lister tous les comptes** : `allComptes`
- **Rechercher un compte par ID** : `compteById`
- **Statistiques sur les soldes** : `totalSolde`

### Gestion des Transactions
- **Ajouter une transaction** : `addTransaction`
- **Lister les transactions d'un compte** : `compteTransactions`
- **Lister toutes les transactions** : `allTransactions`
- **Statistiques sur les transactions** : `transactionStats`

## 🛠️ Technologies Utilisées

- **Spring Boot 3.2.0** : Framework principal
- **Spring for GraphQL** : Support GraphQL
- **Spring Data JPA** : Persistance des données
- **H2 Database** : Base de données en mémoire
- **Lombok** : Réduction du code boilerplate
- **Maven** : Gestion des dépendances

## 📋 Structure du Projet

```
src/main/java/com/example/banqueservice/
├── BanqueServiceApplication.java     # Classe principale
├── Compte.java                     # Entité Compte
├── Transaction.java                 # Entité Transaction
├── TypeCompte.java                  # Énumération TypeCompte
├── TypeTransaction.java              # Énumération TypeTransaction
├── TransactionRequest.java           # DTO pour les transactions
├── CompteRepository.java            # Repository JPA pour Compte
├── TransactionRepository.java         # Repository JPA pour Transaction
└── CompteControllerGraphQL.java       # Contrôleur GraphQL

src/main/resources/
├── application.properties            # Configuration de l'application
└── graphql/
    └── schema.graphqls             # Schéma GraphQL
```

## 🏃‍♂️ Démarrage

### Prérequis
- Java 17 ou supérieur
- Maven 3.6 ou supérieur

### Lancer l'application

```bash
cd banque-service
mvn spring-boot:run
```

L'application sera disponible sur :
- **API GraphQL** : http://localhost:8082/graphql
- **Interface GraphiQL** : http://localhost:8082/graphiql
- **Console H2** : http://localhost:8082/h2-console

### Configuration H2 Console
- **JDBC URL** : `jdbc:h2:mem:banque`
- **Username** : `sa`
- **Password** : (vide)

## 📊 Schéma GraphQL

### Types
```graphql
type Compte {
    id: ID
    solde: Float
    dateCreation: String
    type: TypeCompte
}

type Transaction {
    id: ID
    montant: Float
    date: String
    type: TypeTransaction
    compte: Compte
}

type SoldeStats {
    count: Int
    sum: Float
    average: Float
}

type TransactionStats {
    count: Int
    sumDepots: Float
    sumRetraits: Float
}
```

### Requêtes (Queries)
```graphql
query {
    allComptes {
        id
        solde
        type
        dateCreation
    }
}

query {
    compteById(id: 1) {
        id
        solde
        type
    }
}

query {
    totalSolde {
        count
        sum
        average
    }
}

query {
    compteTransactions(id: 1) {
        id
        montant
        type
        date
    }
}

query {
    transactionStats {
        count
        sumDepots
        sumRetraits
    }
}
```

### Mutations
```graphql
mutation {
    saveCompte(compte: {
        solde: 1500.0
        dateCreation: "2024-11-18"
        type: COURANT
    }) {
        id
        solde
        type
    }
}

mutation {
    addTransaction(transaction: {
        compteId: 1
        montant: 500.0
        date: "2024-11-18"
        type: DEPOT
    }) {
        id
        montant
        type
    }
}
```

## 🎯 Exemples d'Utilisation

### 1. Créer un compte
```graphql
mutation {
    saveCompte(compte: {
        solde: 1000.0
        dateCreation: "2024-01-01"
        type: COURANT
    }) {
        id
        solde
        type
        dateCreation
    }
}
```

### 2. Ajouter une transaction
```graphql
mutation {
    addTransaction(transaction: {
        compteId: 1
        montant: 200.0
        date: "2024-01-02"
        type: DEPOT
    }) {
        id
        montant
        type
        compte {
            id
            solde
        }
    }
}
```

### 3. Consulter les statistiques
```graphql
query {
    totalSolde {
        count
        sum
        average
    }
    transactionStats {
        count
        sumDepots
        sumRetraits
    }
}
```

## 🔧 Configuration

### Base de données
- Base de données H2 en mémoire
- Auto-génération des tables avec `ddl-auto=update`
- Console H2 activée pour le debug

### GraphQL
- GraphiQL activé pour les tests
- Endpoint disponible sur `/graphql`
- Schéma défini dans `schema.graphqls`

## 📝 Notes

- Les données sont volatiles (perdues au redémarrage) car H2 est en mémoire
- L'application utilise Spring Boot 3.2.0 avec Java 17
- Le schéma GraphQL est centralisé dans un fichier `.graphqls`
- Les repositories utilisent des requêtes JPQL personnalisées pour les agrégations

## 🎉 Résultat

Le projet implémente avec succès un service bancaire GraphQL avec :
- ✅ CRUD complet pour les comptes
- ✅ Gestion des transactions
- ✅ Statistiques en temps réel
- ✅ Interface GraphiQL pour les tests
- ✅ Base de données H2 avec console d'administration
