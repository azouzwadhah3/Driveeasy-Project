# DriveEasy — Plateforme de Location de Véhicules (Microservices)

Projet universitaire réalisé à **SESAME** (LIM3 B/C) par **Azouz Wadhah**, encadré par **Karim Ben Romdhane**.

**DriveEasy** est une application full-stack de gestion d'agence de location de véhicules reposant sur une architecture **microservices Spring Boot 3.4 / Spring Cloud** (stockage 100 % en mémoire vive `ConcurrentHashMap`, sans base de données externe) et une interface web **Angular 22**.

---

## Structure du dépôt

```text
Driveeasy-Project/
├── driveeasy-backend/     # Microservices Spring Boot & Spring Cloud (6 modules + Docker Zipkin)
├── driveeasy-frontend/    # Interface web Angular 22 (Standalone components)
└── driveeasy-rapport/     # Rapport complet du projet (HTML, PDF et captures d'écran)
```

---

## Architecture & Ports

| Composant | Rôle | Port |
| --- | --- | --- |
| `service-registry` | Annuaire Eureka Server | `8761` |
| `config-server` | Configuration centralisée (`native`) | `8888` |
| `vehicule-service` | Gestion du parc automobile et disponibilités (RAM) | `8081` |
| `client-service` | Gestion des clients, éligibilité et fidélité (RAM) | `8082` |
| `location-service` | Cycle de vie des locations, tarification et statistiques (RAM) | `8083` |
| `api-gateway` | Point d'entrée unique, routage `lb://`, CORS | `8080` |
| `zipkin` | Traçage distribué (`docker-compose.yml`) | `9411` |
| `driveeasy-frontend` | Application web Angular 22 | `4200` |

---

## Prérequis

- **Java 21** (JDK 21+)
- **Maven 3.9+**
- **Node.js 22+** & **Angular CLI 22**
- **Docker** (pour Zipkin)

---

## Lancement complet pas à pas

### 1. Démarrer Zipkin (traçage distribué)
```bash
cd driveeasy-backend
docker compose up -d
```
Interface Zipkin : <http://localhost:9411>

### 2. Compiler et démarrer le Backend (dans l'ordre)
```bash
cd driveeasy-backend
mvn clean package -DskipTests
```

Démarrer chaque service dans un terminal séparé dans cet ordre :
1. **Service Registry (Eureka)** : `cd driveeasy-backend/service-registry && mvn spring-boot:run` (<http://localhost:8761>)
2. **Config Server** : `cd driveeasy-backend/config-server && mvn spring-boot:run`
3. **Microservices métier** :
   - `cd driveeasy-backend/vehicule-service && mvn spring-boot:run`
   - `cd driveeasy-backend/client-service && mvn spring-boot:run`
   - `cd driveeasy-backend/location-service && mvn spring-boot:run`
4. **API Gateway** : `cd driveeasy-backend/api-gateway && mvn spring-boot:run`

### 3. Démarrer le Frontend Angular
```bash
cd driveeasy-frontend
npm install
npm start
```
Application accessible sur : <http://localhost:4200>

---

## Documentation détaillée

- Backend : [driveeasy-backend/README.md](driveeasy-backend/README.md)
- Frontend : [driveeasy-frontend/README.md](driveeasy-frontend/README.md)
- Rapport : [driveeasy-rapport/README.md](driveeasy-rapport/README.md) (inclut `Rapport_DriveEasy.pdf` et `Rapport_DriveEasy.html`)
