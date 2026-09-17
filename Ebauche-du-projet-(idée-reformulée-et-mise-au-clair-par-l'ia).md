J'ai demandé a l'ia de structurer mes idées pour l'infrastructure complète du projet : la plupart des technologies utilisées ont été vues en cours et sont les plus adaptées.

IL va falloir se renseigner un peu plus sur react native pour les apps mobile.
Il faut aussi regarder niveau déploiement si on peut deployer sur un vps ou si c'est mieux de le déployer chez moi pour y intégrer une partie réseau, parce que actuellement nous n'avons pas de réseau dans le projet.

Et pour l'envoie en production de l'app mobile, voir si on doit la publier sur l'AppStore/androidStore.


# Ebauche faite avec l'ia : 
# Architecture technique & stratégie de développement

## 1. Vue d'ensemble

Le projet sera composé de trois grandes parties techniques distinctes :

1. **Développement logiciel**
   - Backend
   - Application mobile
   - Firmware ESP32
   - Communication Mobile ↔ ESP32

2. **Hardware / Électronique**
   - ESP32
   - LEDs adressables
   - LED Controller
   - Alimentation
   - Câblage et PCB

3. **Infrastructure / Admin Sys / DevOps**
   - Serveur
   - Docker
   - Base de données
   - CI/CD
   - Monitoring
   - Sauvegardes
   - Déploiement

L'architecture globale sera :

```text
                         ┌───────────────────┐
                         │      CLOUD        │
                         │                   │
                         │ Cloudflare        │
                         │ VPS               │
                         │ Docker            │
                         │                   │
                         │ ┌───────────────┐ │
                         │ │    Backend    │ │
                         │ └───────┬───────┘ │
                         │         │         │
                         │ ┌───────▼───────┐ │
                         │ │  PostgreSQL   │ │
                         │ └───────────────┘ │
                         └─────────┬─────────┘
                                   │
                                HTTPS
                                   │
                                   ▼
                         ┌───────────────────┐
                         │    MOBILE APP     │
                         │                   │
                         │ React Native      │
                         │ Expo              │
                         │ TypeScript        │
                         └─────────┬─────────┘
                                   │
                                  BLE
                                   │
                                   ▼
                         ┌───────────────────┐
                         │       ESP32       │
                         │     Firmware      │
                         └─────────┬─────────┘
                                   │
                                   ▼
                            LED Controller
                                   │
                                   ▼
                                  LEDs
```

---

# 2. Développement logiciel

## 2.1 Backend

Le backend sera responsable de toute la logique métier et de la gestion des données.

### Technologies

- Node.js
- TypeScript
- NestJS ou Express
- REST API
- Prisma
- PostgreSQL
- JWT / OAuth pour l'authentification

### Responsabilités

Le backend gérera notamment :

- Authentification
- Utilisateurs
- Profils
- Boards enregistrées
- Routes / parcours
- Difficultés
- Sessions d'entraînement
- Tentatives
- Statistiques
- Historique
- Likes
- Commentaires
- Suivi d'utilisateurs
- Communauté
- Synchronisation des données

Le backend **ne communique pas directement avec les LEDs ou l'électronique de la board**.

Il reste indépendant du hardware.

---

## 2.2 Application mobile

L'application mobile sera l'interface principale utilisée par le sportif.

### Technologies

- React Native
- Expo
- TypeScript
- React Navigation
- Zustand ou Redux Toolkit
- SQLite / AsyncStorage selon les besoins
- Bluetooth Low Energy (BLE)

### Responsabilités

L'application mobile gérera :

- Inscription / connexion
- Profil utilisateur
- Recherche de parcours
- Création de parcours
- Modification de parcours
- Sélection d'une voie
- Gestion des entraînements
- Historique
- Statistiques
- Fonctionnalités communautaires
- Connexion à une board
- Communication BLE
- Conversion d'une route en template LED
- Envoi du template à l'ESP32
- Réception de l'état de la board

L'application mobile joue donc le rôle d'**interface entre le backend et la board physique**.

---

# 3. Communication avec la board

La communication suivra le principe :

```text
Backend
   │
   │ HTTPS
   ▼
Mobile App
   │
   │ BLE
   ▼
ESP32
   │
   ▼
LED Controller
   │
   ▼
LEDs
```

Le backend décrit une route de manière abstraite.

Exemple :

```json
{
  "id": 182,
  "name": "Blue Moon",
  "grade": "6B",
  "holds": [
    12,
    25,
    37,
    51
  ]
}
```

L'application mobile connaît ensuite la configuration de la board et réalise la correspondance entre les prises et les LEDs.

Exemple :

```text
Hold 12 → LED 04
Hold 25 → LED 18
Hold 37 → LED 31
Hold 51 → LED 57
```

L'application génère ensuite le template à transmettre à la board :

```text
LED 04 → GREEN
LED 18 → BLUE
LED 31 → BLUE
LED 57 → RED
```

L'ESP32 reçoit uniquement les instructions nécessaires au fonctionnement de la board.

---

# 4. ESP32 / Firmware

L'ESP32 sera le contrôleur logiciel de la partie physique.

### Technologies

- C / C++
- ESP-IDF ou Arduino Framework
- Bluetooth Low Energy

### Responsabilités

L'ESP32 sera responsable de :

- Communication BLE
- Réception des commandes
- Parsing du protocole
- Gestion de l'état de la board
- Gestion des LEDs
- Communication avec le LED Controller
- Retour d'informations vers l'application
- Gestion des erreurs
- Mise à jour du firmware à terme

L'ESP32 ne gérera pas :

- Les utilisateurs
- Les comptes
- Les routes
- Les commentaires
- Les statistiques
- La communauté

Il exécutera uniquement les instructions envoyées par l'application.

---

# 5. Architecture offline

La communication avec la board devra pouvoir fonctionner sans connexion Internet.

```text
Internet ❌

Mobile App
    │
    │ BLE
    ▼
  ESP32
    │
    ▼
LED Controller
    │
    ▼
  LEDs
```

L'application pourra conserver localement :

- Les routes téléchargées
- La configuration de la board
- Les données nécessaires à l'entraînement
- Les données en attente de synchronisation

Lorsque la connexion Internet revient :

```text
Mobile
   │
   ▼
Synchronisation
   │
   ▼
Backend
```

L'objectif est que la connexion Internet ne soit pas une dépendance pour utiliser physiquement la board.

---

# 6. Organisation du code

Le projet sera séparé en trois parties principales :

```text
project/
│
├── backend/
│   ├── auth/
│   ├── users/
│   ├── routes/
│   ├── sessions/
│   ├── statistics/
│   ├── community/
│   └── database/
│
├── mobile/
│   ├── screens/
│   ├── components/
│   ├── navigation/
│   ├── services/
│   │   ├── api/
│   │   └── bluetooth/
│   ├── store/
│   ├── database/
│   └── models/
│
└── firmware/
    ├── bluetooth/
    ├── protocol/
    ├── routes/
    └── led/
```

---

# 7. Infrastructure / Admin Sys / DevOps

## 7.1 Serveur

L'infrastructure sera basée sur un VPS Linux.

### Technologies

- Debian ou Ubuntu Server
- Docker
- Docker Compose
- SSH
- Firewall
- Cloudflare

Les différents services seront isolés dans des containers Docker.

```text
VPS
│
├── Reverse Proxy
├── Backend
├── PostgreSQL
├── Redis
└── Monitoring
```

---

# 8. Reverse Proxy

Un reverse proxy sera placé devant les services.

Technologies possibles :

- Nginx
- Traefik

Il sera responsable notamment de :

- HTTPS
- Certificats SSL
- Routage
- Headers de sécurité
- Rate limiting éventuel

Architecture :

```text
Internet
    │
    ▼
Nginx / Traefik
    │
    ▼
Backend
    │
    ▼
PostgreSQL
```

PostgreSQL et Redis ne seront pas exposés directement sur Internet.

---

# 9. Docker

Les services seront conteneurisés.

```text
Docker
│
├── Backend
├── PostgreSQL
├── Redis
├── Reverse Proxy
└── Monitoring
```

Docker Compose sera utilisé pour gérer l'environnement.

L'objectif est d'obtenir un environnement reproductible entre développement, staging et production.

---

# 10. CI/CD

Le code sera hébergé sur GitHub.

Le déploiement sera automatisé avec GitHub Actions.

```text
Developer
    │
    ▼
 GitHub
    │
    ▼
GitHub Actions
    │
    ├── Tests
    ├── Lint
    ├── Build
    └── Docker Image
            │
            ▼
        Deployment
            │
            ▼
           VPS
```

Objectif :

```text
git push
   ↓
Tests
   ↓
Build
   ↓
Déploiement
```

Le déploiement manuel devra être limité autant que possible.

---

# 11. Environnements

Trois environnements seront utilisés :

```text
Development
     │
     ▼
  Staging
     │
     ▼
 Production
```

### Development

Utilisé pour le développement quotidien.

### Staging

Utilisé pour tester une version avant sa mise en production.

### Production

Environnement utilisé par les utilisateurs finaux.

Chaque environnement devra disposer de ses propres variables de configuration et, autant que possible, de sa propre base de données.

---

# 12. Base de données et sauvegardes

PostgreSQL sera utilisé comme base de données principale.

La base devra disposer de :

- Volumes persistants
- Sauvegardes automatiques
- Rotation des sauvegardes
- Stockage externe des backups
- Procédure de restauration
- Tests réguliers de restauration

Architecture :

```text
PostgreSQL
     │
     ▼
Backup automatique
     │
     ▼
Stockage externe
```

Un backup Docker ou un simple volume local ne sera pas considéré comme une sauvegarde suffisante.

---

# 13. Redis

Redis ne sera pas obligatoire dans le MVP.

Il pourra être ajouté lorsque le besoin apparaîtra pour :

- Cache
- Sessions
- Rate limiting
- Jobs asynchrones
- Files d'attente
- Données temporaires

Architecture initiale :

```text
Backend
   │
   ▼
PostgreSQL
```

Évolution :

```text
Backend
   ├── PostgreSQL
   └── Redis
```

---

# 14. Monitoring

L'infrastructure devra être surveillée.

### Serveur

- CPU
- RAM
- Stockage
- Réseau
- État des containers

### Application

- Erreurs
- Logs
- Temps de réponse
- Disponibilité de l'API

Une première solution pourra utiliser :

- Uptime Kuma
- Docker logs

Une stack plus complète pourra être ajoutée plus tard :

- Prometheus
- Grafana
- Loki

---

# 15. Sécurité

Les mesures suivantes seront mises en place :

- SSH avec clés
- Désactivation du login root par mot de passe
- Firewall
- HTTPS obligatoire
- Secrets hors du repository Git
- Variables d'environnement
- Mises à jour régulières
- Rate limiting
- Protection des comptes
- Sauvegardes
- Ports non nécessaires fermés
- PostgreSQL non exposé publiquement
- Redis non exposé publiquement

Architecture réseau :

```text
Internet
   │
   ▼
HTTPS : 443
   │
   ▼
Reverse Proxy
   │
   ▼
Backend
   │
   ├── PostgreSQL
   └── Redis
```

---

# 16. Déploiement de l'application mobile

L'application React Native sera distribuée via :

- Apple App Store
- Google Play Store

Expo EAS pourra être utilisé pour automatiser :

- Builds
- Signatures
- Releases
- Distribution des versions de test

Architecture :

```text
GitHub
   │
   ▼
CI/CD
   │
   ├──────────────┐
   ▼              ▼
App Store       Google Play
```

---

# 17. Mise à jour du firmware

À terme, le firmware de l'ESP32 devra pouvoir être mis à jour à distance.

Principe envisagé :

```text
Firmware v1.2
      │
      ▼
Backend / Storage
      │
      ▼
Mobile App
      │
      │ BLE
      ▼
    ESP32
      │
      ▼
Firmware Update
```

La mise à jour OTA permettra d'éviter de devoir connecter physiquement chaque ESP32 à un ordinateur.

---

# 18. Architecture finale

Le projet sera donc organisé autour de trois couches principales :

```text
┌────────────────────────────────────────────────────────────┐
│                    INFRASTRUCTURE                          │
│                                                            │
│ Cloudflare → VPS → Docker → CI/CD → Monitoring → Backups │
└───────────────────────────┬────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────────┐
│                     APPLICATION                            │
│                                                            │
│ Backend ←→ PostgreSQL                                     │
│    ▲                                                       │
│    │ HTTPS                                                 │
│    ▼                                                       │
│ Mobile App ←→ Local DB                                    │
│    │                                                       │
│    │ BLE                                                   │
│    ▼                                                       │
│ ESP32 / Firmware                                           │
└───────────────────────────┬────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────────┐
│                      HARDWARE                              │
│                                                            │
│ ESP32 → LED Controller → LED Matrix                        │
└────────────────────────────────────────────────────────────┘
```

## Principe directeur

Le système doit rester **modulaire et découplé**.

- Le **Backend** gère les données et la logique métier.
- Le **Mobile** gère l'expérience utilisateur et la communication avec la board.
- L'**ESP32** exécute les commandes reçues.
- Le **LED Controller** gère le pilotage des LEDs.
- L'**infrastructure** assure le fonctionnement, le déploiement, la sécurité, les sauvegardes et la supervision.

Cette séparation doit permettre de faire évoluer indépendamment le backend, l'application mobile, le firmware et le hardware sans devoir réécrire l'ensemble du système.