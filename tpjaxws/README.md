# TP JAX-WS SOAP - Serveur

Projet Maven implémentant un service web SOAP avec JAX-WS pour la gestion d'articles (CRUD).

## 📋 Prérequis

- JDK 17
- Maven 3.x
- Connexion Internet (pour télécharger les dépendances)

## 🚀 Démarrage

### Compilation du projet

```bash
mvn clean install
```

### Démarrage du serveur

```bash
mvn exec:java -Dexec.mainClass="ma.formations.soap.Main"
```

Le serveur démarrera sur le port **9999**.

**WSDL disponible à** : `http://localhost:9999/ecommerce?wsdl`

## 📦 Structure du Projet

```
tpjaxws/
├── pom.xml
└── src/main/java/ma/formations/soap/
    ├── Main.java                          # Point d'entrée
    ├── presentation/
    │   └── ArticleSoapController.java     # Contrôleur SOAP
    └── service/
        ├── IService.java                  # Interface du service
        ├── ServiceImpl.java               # Implémentation
        └── model/
            └── Article.java               # Modèle de données
```

## 🔧 Opérations Exposées

### 1. `getAll()`
Récupère la liste de tous les articles.

### 2. `getById(Long id)`
Récupère un article par son ID.

### 3. `saveArticle(Article article)`
Sauvegarde un article (ajout ou modification).

### 4. `deleteById(Long id)`
Supprime un article par son ID.

## 🛠️ Technologies Utilisées

- **JAX-WS** 4.0.2 (Java API for XML Web Services)
- **SOAP** (Document/Literal style)
- **Java** 17
- **Maven** 3.x

## 📝 Annotations JAX-WS

- `@WebService` : Marque la classe comme service web
- `@WebMethod` : Marque une méthode comme opération du service
- `@WebParam` : Personnalise le nom du paramètre dans le WSDL
- `@WebResult` : Personnalise le nom du résultat dans le WSDL
- `@PostConstruct` : Initialisation après construction

## 🧪 Test avec SoapUI

1. Télécharger SoapUI : https://www.soapui.org/downloads/soapui/
2. Créer un nouveau projet SOAP
3. Importer le WSDL : `http://localhost:9999/ecommerce?wsdl`
4. Tester les opérations

## 📚 Ressources

- [Documentation JAX-WS](https://eclipse-ee4j.github.io/metro-jax-ws/)
- [SOAP Specifications](https://www.w3.org/TR/soap/)
