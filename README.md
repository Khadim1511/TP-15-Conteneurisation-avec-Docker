# TP-15-Conteneurisation-avec-Docker

Ce projet est une application Spring Boot conteneurisée avec Docker. Il s'agit d'un projet de démonstration configuré pour utiliser une base de données MySQL.

## Technologies Utilisées
- **Java 17**
- **Spring Boot** (Web MVC, Data JPA)
- **MySQL Connector**
- **Lombok**
- **Docker** (Image de base: `eclipse-temurin:17-jdk-jammy`)
- **Maven**

## Aperçu du projet

![Configuration IDE](images/ide.png)

## Prérequis
- Java 17 installé
- Maven installé (ou utiliser le wrapper `mvnw` inclus)
- Docker & Docker Desktop installés
- Une instance MySQL locale ou conteneurisée (port `3306`, utilisateur `root`, base de données `demo_db` - paramétrée pour être créée automatiquement)

## Configuration
Le fichier `application.properties` est configuré comme suit :
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/demo_db?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.jpa.hibernate.ddl-auto=update
server.port=8080
```
*Note : Assurez-vous d'avoir accès à une base de données MySQL sur localhost:3306 avec l'utilisateur "root" sans mot de passe, ou modifiez ces accès selon votre environnement.*

## Comment exécuter le projet localement (sans Docker)

1. Compilez le projet via Maven :
   ```bash
   ./mvnw clean install
   ```
   *Ou `mvn clean install` si Maven est installé globalement.*

2. Lancez l'application :
   ```bash
   ./mvnw spring-boot:run
   ```
   L'application sera accessible sur `http://localhost:8080`.

## Comment conteneuriser et exécuter avec Docker

Le projet inclut un `Dockerfile` pour créer une image de l'application.

1. Générez le fichier `.jar` (si ce n'est pas déjà fait) :
   ```bash
   ./mvnw clean package -DskipTests
   ```

2. Construisez l'image Docker (par exemple avec le tag `ens/springdocker:1.0` comme vu dans les captures d'écran) :
   ```bash
   docker build -t ens/springdocker:1.0 .
   ```
   
   ![Image Docker dans Docker Desktop](images/docker_image.png)

3. Lancez le conteneur Docker :
   ```bash
   docker run -d --name spring-app -p 8080:8080 ens/springdocker:1.0
   ```
   
   ![Conteneur Docker en cours d'exécution](images/docker_container.png)

Vous pourrez alors consulter l'application sur le port `8080` de votre machine hôte, et gérer le conteneur via **Docker Desktop**.

*Note : Si la base de données MySQL est en dehors de Docker (sur l'hôte), le conteneur `spring-app` devra pouvoir s'y connecter. Il est possible que `localhost` dans le conteneur ne pointe pas vers la machine hôte. Sur Mac/Windows avec Docker Desktop, utilisez `host.docker.internal` au lieu de `localhost` dans l'URL JDBC, ou lancez un conteneur MySQL dans le même réseau Docker.*
