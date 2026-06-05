# CC3 DU CLOUD NATIVE

**Réalisé par :** Zaid Nouinou - Mehdi Zellal - Hatim Seddani  
**Encadrant :** Mehdi Kellouch

---

# Plateforme API ISMO

Bienvenue sur le dépôt de la **Plateforme API ISMO** ! Il s'agit d'une application backend robuste et modulaire construite avec Node.js, Express et MongoDB. Elle est conçue pour gérer divers modules académiques et administratifs tels que l'Authentification, les Filières, les Modules, les Compétences, les Absences, les Barèmes, les Notes, le scan des QCM, les Évaluations et les EFM (Examens de Fin de Module).

---

## 🚀 Fonctionnalités

- **Authentification et Sécurité :** Routes sécurisées via JWT, intégration de `helmet` et `express-rate-limit` pour une sécurité optimale.
- **Architecture Modulaire :** API RESTful bien organisée couvrant 9 modules métiers distincts.
- **Base de Données :** Intégration de MongoDB avec Mongoose pour une gestion des données flexible et évolutive.
- **Tâches en Arrière-plan :** Prise en charge intégrée de Redis et BullMQ pour le traitement asynchrone des tâches (par exemple, le traitement des scans QCM).
- **Environnement Dockerisé :** Environnement `docker-compose` entièrement configuré pour un développement et un déploiement locaux fluides.
- **Journalisation (Logging) :** Journalisation centralisée avec Winston.

## 🛠️ Stack Technique

- **Environnement d'exécution :** [Node.js](https://nodejs.org/) (Express 5.x)
- **Base de Données :** [MongoDB](https://www.mongodb.com/) (Mongoose)
- **Mise en Cache et Files d'attente :** [Redis](https://redis.io/) via `ioredis` & `bullmq`
- **Sécurité :** `helmet`, `cors`, `express-rate-limit`, `bcryptjs`, `jsonwebtoken`
- **Conteneurisation :** [Docker](https://www.docker.com/) & Docker Compose

---

## 📂 Structure du Projet

```text
├── backend
│   ├── config/          # Fichiers de configuration (Base de données, Variables d'environnement, etc.)
│   ├── controllers/     # Logique de routage et traitement des requêtes
│   ├── middlewares/     # Middlewares personnalisés (Auth, Gestion des erreurs, etc.)
│   ├── models/          # Schémas de base de données Mongoose
│   ├── public/          # Ressources statiques
│   ├── routes/          # Définitions des routes Express
│   ├── services/        # Logique métier et services externes
│   ├── api-tests.http   # Exemples de requêtes HTTP pour tester l'API
│   ├── Dockerfile       # Configuration Docker pour l'application Node.js
│   ├── docker-compose.yml # Configuration multi-conteneurs (Node.js + MongoDB)
│   ├── package.json     # Dépendances et scripts Node.js
│   └── server.js        # Point d'entrée de l'application
```

---

## 🚦 Démarrage Rapide

Vous pouvez exécuter ce projet en utilisant Docker (recommandé) ou manuellement sur votre machine locale.

### Option 1 : Exécuter avec Docker (Recommandé)

**Prérequis :** Assurez-vous d'avoir installé [Docker Desktop](https://www.docker.com/products/docker-desktop/).

1. Ouvrez votre terminal et accédez au répertoire `backend` :
   ```bash
   cd backend
   ```
2. Construisez et démarrez les conteneurs :
   ```bash
   docker-compose up --build
   ```
   *(Pour exécuter en arrière-plan, utilisez `docker-compose up -d --build`)*

L'API sera désormais accessible à l'adresse `http://localhost:5000`. MongoDB fonctionnera sur `localhost:27017`.

### Option 2 : Exécuter Manuellement (Node.js en local)

**Prérequis :** Vous devez avoir [Node.js](https://nodejs.org/) (v18+) et une instance MongoDB en cours d'exécution.

1. Accédez au répertoire `backend` :
   ```bash
   cd backend
   ```
2. Installez les dépendances :
   ```bash
   npm install
   ```
3. Créez un fichier `.env` dans le répertoire `backend` et ajoutez les variables d'environnement nécessaires :
   ```env
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/ismo_db
   JWT_SECRET=votre_cle_secrete_jwt_ici
   ```
4. Démarrez le serveur de développement :
   ```bash
   npm run dev
   ```

---

## 📡 Aperçu des Points de Terminaison (Endpoints) de l'API

L'API est divisée en plusieurs routes principales. Vous pouvez les tester en utilisant le fichier `api-tests.http` fourni, avec une extension comme REST Client pour VS Code.

- **Authentification :** `/api/auth`
- **Filières :** `/api/filieres`
- **Modules :** `/api/modules`
- **Compétences :** `/api/competences`
- **Absences :** `/api/absences`
- **Barèmes :** `/api/barremes`
- **Notes :** `/api/notes`
- **QCM et Scan :** `/api/qcm`
- **Évaluations :** `/api/evaluations`
- **Examens de Fin de Module (EFM) :** `/api/efm`

**Vérification de l'état (Health Check) :**
```bash
GET http://localhost:5000/api/health
```

---

## 🤝 Contribution

1. Forkez le projet
2. Créez votre branche de fonctionnalité (`git checkout -b feature/SuperFonctionnalite`)
3. Commitez vos modifications (`git commit -m 'Ajout d'une SuperFonctionnalite'`)
4. Poussez vers la branche (`git push origin feature/SuperFonctionnalite`)
5. Ouvrez une Pull Request

## 📝 Licence

Ce projet est sous licence ISC.
