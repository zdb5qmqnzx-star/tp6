# TP JAX-WS SOAP - Client avec Maven

Projet Maven client utilisant le plugin `jaxws-maven-plugin` pour générer le stub et consommer le service web SOAP.

## 📋 Prérequis

- JDK 17
- Maven 3.x
- Serveur SOAP démarré (voir projet `tpjaxws`)

## 🚀 Utilisation

### 1. Démarrer le serveur SOAP

Assurez-vous que le serveur est démarré sur `http://localhost:9999/ecommerce`

### 2. Générer le stub

```bash
mvn clean install
```

Cette commande va :
- Télécharger le WSDL depuis `http://localhost:9999/ecommerce?wsdl`
- Générer les classes du stub dans le package `stub`
- Compiler le projet

### 3. Annoter la classe Article

Après génération du stub, ajouter les annotations suivantes à la classe `stub.Article` :

```java
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
```

**Note** : Dans cette version, nous n'utilisons pas Lombok. Vous pouvez ajouter manuellement les getters/setters et le builder si nécessaire.

### 4. Exécuter les tests

```bash
mvn test
```

## 📦 Structure du Projet

```
tpjaxwsclientwithmaven/
├── pom.xml
├── src/
│   ├── main/java/
│   │   └── stub/                    # Classes générées par wsimport
│   └── test/java/ma/formations/soap/
│       └── TestWS.java              # Tests JUnit
```

## 🔧 Plugin jaxws-maven-plugin

Le plugin est configuré pour :
- **WSDL URL** : `http://localhost:9999/ecommerce?wsdl`
- **Package** : `stub`
- **Destination** : `src/main/java`

## 🧪 Tests Implémentés

### `testGetAll()`
Teste la récupération de tous les articles (doit retourner 5 articles).

### `testGetById(Long id)`
Test paramétré pour récupérer un article par ID (IDs : 1, 2, 3, 4, 5).

### `testDeleteById()`
Teste la suppression d'un article.

### `testSave()`
Teste la sauvegarde d'un nouvel article.

## 🛠️ Technologies Utilisées

- **JAX-WS** 4.0.2
- **JUnit** 5.7.2
- **Maven** 3.x
- **Java** 17

## ⚠️ Important

- Le serveur SOAP doit être démarré avant de générer le stub
- Le serveur doit être accessible sur `localhost:9999`
- Les tests nécessitent que le serveur soit en cours d'exécution

## 📚 Ressources

- [jaxws-maven-plugin Documentation](https://www.mojohaus.org/jaxws-maven-plugin/)
- [JUnit 5 Documentation](https://junit.org/junit5/docs/current/user-guide/)
