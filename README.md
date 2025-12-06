# **Microservices — Gestion Keynotes & Conférences**

**Résumé du projet :**  
Ce projet propose une **architecture microservices** pour gérer des conférences et des keynotes, incluant des services backend Java/Spring Boot, une SPA Angular, et une infrastructure minimale pour l'authentification, la découverte et la configuration centralisée.

L'objectif est de fournir une **plateforme modulaire** pour créer, lire, modifier et supprimer des keynotes et conférences, ainsi que gérer les avis (reviews) sur les conférences.

---

## **Technologies principales**

- **Backend** : Java 17+, Spring Boot 3.x  
- **Spring Cloud** : Gateway, Config Server, Eureka (Discovery)  
- **Base de données** : Spring Data JPA (H2 en dev, PostgreSQL en production)  
- **Communication inter-services** : OpenFeign  
- **Résilience** : Resilience4J (retry, circuit breaker, timeouts, bulkhead)  
- **Documentation REST** : Springdoc OpenAPI / Swagger  
- **Authentification & autorisation** : Keycloak (OIDC/OAuth2)  
- **Frontend** : Angular 16+  
- **Orchestration locale** : Docker & Docker Compose  

---

## **Architecture et flux**

- Chaque microservice expose une **API REST documentée**, s’enregistre auprès du **service de découverte Eureka** et récupère sa configuration depuis le **Config Server**.  
- Les clients (SPA Angular ou autres) appellent la **Gateway**, qui applique le routage, valide les jetons JWT et relaie les requêtes vers les services backend.  
- Flux simplifié :

Client → Gateway → Service métier (via Eureka + Feign)

markdown
Copier le code

### **Diagramme ASCII simplifié**

lua
Copier le code
   +-----------+        +-------------+
   |  Keycloak | <---->  |  Angular UI |
   +-----------+        +-------------+
        ^  |                  |
        |  | JWT              | HTTPS
        |  v                  v
    +-------------------------------+
    |            Gateway            |
    |  (routage, sécurité JWT/OAuth) |
    +-------------------------------+
       |                  |     ^
+--------+ | |
| v |
+--------+ +----------------------+ |
| Config | | Eureka Server | |
| Server | +----------------------+ |
+--------+ | |
| / \ |
| / \ |
v v v |
+-----------+ +---------------+ +---------+
| keynote- | | conference- | | other |
| service | | service | | services|
+-----------+ +---------------+ +---------+

yaml
Copier le code

---

## **Services et ports locaux (exemples)**

| Service | Port local |
|---------|------------|
| Keycloak (IDP) | 8080 |
| Config Server | 8888 |
| Discovery (Eureka) | 8761 |
| Gateway | 8081 |
| Keynote Service | 8090 |
| Conference Service | 8091 |
| Angular Frontend | 4200 |

> Ces numéros sont des exemples pour un environnement de développement. En production, ajustez-les via fichiers de configuration ou orchestrateur.

---

## **API — Principaux endpoints**

### **Keynote Service (CRUD)**

| Méthode | Endpoint | Description |
|---------|---------|------------|
| GET | `/api/keynotes` | Lister toutes les keynotes |
| GET | `/api/keynotes/{id}` | Obtenir une keynote par ID |
| POST | `/api/keynotes` | Créer une nouvelle keynote |
| PUT | `/api/keynotes/{id}` | Mettre à jour une keynote |
| DELETE | `/api/keynotes/{id}` | Supprimer une keynote |

**Exemple payload KeynoteDTO :**

```json
{
  "id": 42,
  "title": "Architecture Cloud Native",
  "speaker": "Dr. A. Example",
  "durationMinutes": 45,
  "scheduledAt": "2026-05-10T14:00:00"
}
Conference Service
Endpoints Conférences :

Méthode	Endpoint	Description
GET	/api/conferences	Lister toutes les conférences
GET	/api/conferences/{id}	Détails d'une conférence
POST	/api/conferences	Créer une conférence
PUT	/api/conferences/{id}	Mettre à jour
DELETE	/api/conferences/{id}	Supprimer

Endpoints Reviews :

Méthode	Endpoint	Description
GET	/api/conferences/{confId}/reviews	Lister les avis d’une conférence
POST	/api/conferences/{confId}/reviews	Ajouter un avis
DELETE	/api/conferences/{confId}/reviews/{reviewId}	Supprimer un avis

Exemple DTO ConferenceDTO :

json
Copier le code
{
  "id": 7,
  "title": "Microservices Patterns",
  "location": "Salle A",
  "startDate": "2026-06-21",
  "endDate": "2026-06-21",
  "keynoteId": 42
}
Exemple DTO ReviewDTO :

json
Copier le code
{
  "id": 101,
  "author": "user@example.com",
  "rating": 4,
  "comment": "Session claire et bien rythmée",
  "createdAt": "2026-06-21T16:30:00"
}
Le conference-service peut récupérer les données d’une keynote via OpenFeign, découverte via Eureka.

Sécurité
Authentification & autorisation via Keycloak (OIDC)

La Gateway valide les tokens JWT et transmet l’authentification aux services backend

Vérifications complémentaires côté services pour les rôles et scopes (ADMIN / USER)

Rôle	Usage
USER	Lecture/écriture limitée (ex : ajouter un review, consulter conférences)
ADMIN	Droits étendus (CRUD complet sur ressources)

Résilience & Observabilité
Resilience4J : timeout, retry, circuit breaker, bulkhead

Spring Boot Actuator : endpoints monitoring /actuator/health, /actuator/metrics

Intégration possible avec Prometheus/Grafana

Documentation OpenAPI/Swagger disponible sur chaque service (/v3/api-docs, /swagger-ui.html)

Docker & exécution locale
docker-compose.yml (exemple)
yaml
Copier le code
version: '3.8'
services:
  keycloak:
    image: quay.io/keycloak/keycloak:21.1.1
    environment:
      - KC_HTTP_RELATIVE_PATH=/auth
    ports:
      - "8080:8080"

  config-server:
    build: ./config-service
    ports:
      - "8888:8888"

  discovery:
    build: ./discovery-service
    ports:
      - "8761:8761"

  gateway:
    build: ./gateway-service
    ports:
      - "8081:8081"

  keynote:
    build: ./keynote-service
    ports:
      - "8090:8090"

  conference:
    build: ./conference-service
    ports:
      - "8091:8091"

  angular:
    build: ./angular-front-app
    ports:
      - "4200:4200"

networks:
  default:
    driver: bridge
Commandes PowerShell
powershell
Copier le code
# Construire et lancer tous les services
docker compose up --build

# Arrêter et supprimer les services
docker compose down --volumes --remove-orphans
Notes : ajuster les images, secrets Keycloak et bases de données (H2 en dev, PostgreSQL en prod).

Bonnes pratiques recommandées
Externaliser les secrets (Vault, Secrets Manager)

Activer TLS entre Gateway et services en production

Observabilité centralisée : Prometheus + Grafana

Traces distribuées avec OpenTelemetry

Évolutions possibles
Améliorer l’interface Angular (recherche, filtres, pagination)

Ajouter notifications (emails/WebSocket) pour nouveaux reviews ou annonces

Migrer persistance vers PostgreSQL et gérer migrations (Flyway/Liquibase)

Déploiement sur Kubernetes (Helm charts, Ingress, cert-manager)

Fichiers utiles
gateway-service/ — API Gateway Spring Cloud

discovery-service/ — Eureka Server

config-service/ — Spring Cloud Config Server

keynote-service/ — microservice Keynote (CRUD)

conference-service/ — microservice Conference + Reviews

angular-front-app/ — application Angular SPA