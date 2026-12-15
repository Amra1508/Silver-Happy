# Silver-Happy

![Go](https://img.shields.io/badge/Go-1.25.3-00ADD8?logo=go&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-10.11-003545?logo=mariadb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

## Présentation

**Silver-Happy** est une plateforme web destinée à mettre en relation les seniors et des prestataires de services. Elle centralise la recherche de prestations, les réservations, les événements, les échanges entre utilisateurs et la gestion administrative et financière.

Le projet repose sur une interface web en PHP, une API HTTP développée en Go et une base de données relationnelle MariaDB. Deux configurations Docker Compose permettent de distinguer les environnements de développement et de production.

## Fonctionnalités

Les modules suivants correspondent aux fonctionnalités exposées par les routes de l'API.

### Espace seniors

- Inscription, connexion et gestion du profil.
- Recherche de prestataires, services et événements.
- Réservation de prestations, inscription aux événements et consultation du planning.
- Gestion du panier, des paiements, des abonnements et des factures.
- Consultation de conseils, ajout d'avis et messagerie.

### Espace prestataires

- Création et gestion du compte professionnel.
- Gestion des services, événements, disponibilités et participants.
- Consultation du planning, des historiques et des avis.
- Échanges de messages, acceptation ou refus de propositions.
- Gestion des documents, abonnements, revenus et factures mensuelles.
- Intégration de Stripe Connect et options de mise en avant des prestations.

### Administration et comptabilité

- Gestion des seniors, prestataires, produits, catégories, services et événements.
- Gestion des codes, avis, conseils et documents.
- Tableau de bord : utilisateurs, abonnements et revenus.
- Consultation des factures pour la comptabilité et génération de PDF.
- Tâches planifiées pour les notifications et la facturation.

## Technologies utilisées

| Domaine | Technologies |
| --- | --- |
| Backend | Go 1.25.3, bibliothèque standard `net/http` |
| Interface web | PHP 8.2, Apache HTTP Server |
| Base de données | MariaDB 10.11, pilote MySQL pour Go |
| Authentification et cryptographie | JWT, `golang.org/x/crypto` (dépendances Go) |
| Paiements | Stripe, Stripe Connect |
| Documents | GoFPDF |
| Communication | Gomail, intégration OneSignal |
| Automatisation | Tâches cron (`robfig/cron`) |
| Infrastructure | Docker, Docker Compose, Nginx Proxy Manager |
| Administration technique | phpMyAdmin, Dockhand |

## Architecture

```mermaid
flowchart LR
    U[Utilisateurs] --> W[Interface web PHP / Apache]
    W --> A[API Go :8082]
    A --> DB[(MariaDB)]
    A --> S[Stripe / Stripe Connect]
    A --> N[Notifications]
    P[phpMyAdmin] --> DB
```

En production, Nginx Proxy Manager est disponible pour configurer le reverse proxy et les certificats TLS. Les services partagent le réseau Docker `silver-happy-net`. Les données MariaDB sont conservées dans le dossier local `mariadb/`.

## Structure du projet

```text
Silver-Happy/
├── api/                      # API et logique métier Go
│   ├── admin/                # Administration et comptabilité
│   ├── auth/                 # Authentification
│   ├── communication/        # Messages, conseils et avis
│   ├── dashboard/            # Indicateurs et statistiques
│   ├── db/                   # Accès à la base de données
│   ├── providers/            # Fonctionnalités prestataires
│   ├── services/             # Produits, services et événements
│   ├── users/                # Gestion des utilisateurs
│   ├── main.go               # Déclaration des routes et serveur HTTP
│   ├── go.mod                # Dépendances Go
│   └── Dockerfile
├── web/                      # Application web PHP
│   └── Dockerfile
├── doc/                      # Documentation du projet
├── mission3/                 # Éléments de la mission 3
├── docker-compose.dev.yml     # Configuration de développement
├── docker-compose.prod.yml    # Configuration de production
└── .gitignore
```

## Installation en local

### Prérequis

- Git
- Docker Engine ou Docker Desktop
- Docker Compose v2 (`docker compose`)
- Des ports locaux disponibles : 80, 8081 et 8082.

### 1. Cloner le dépôt

```bash
git clone https://github.com/Amra1508/Silver-Happy.git
cd Silver-Happy
```

### 2. Configurer les variables d'environnement

Créer un fichier `.env` à la racine du projet. Exemple minimal correspondant aux variables référencées par les configurations Compose :

```dotenv
DB_ROOT_PASS=change_me_root
DB_NAME=silver_happy
DB_USER=silver_happy
DB_PASS=change_me_user
API_URL=http://api-silver-happy:8082
```

Adapter les valeurs au projet et remplacer les mots de passe d'exemple. `API_URL` ci-dessus illustre une URL interne au réseau Docker ; si elle est utilisée depuis le navigateur, une URL accessible par le client sera nécessaire. Les paramètres complémentaires attendus par l'API (connexion à la base, authentification, Stripe, notifications et messagerie) doivent être renseignés selon le code et la documentation. Ce fichier n'est pas une configuration exhaustive.

Ne jamais versionner le fichier `.env`, les clés d'API ou les données personnelles. Le dépôt exclut déjà `.env` et les dossiers de données et de fichiers téléversés indiqués dans `.gitignore`.

### 3. Démarrer l'environnement de développement

```bash
docker compose -f docker-compose.dev.yml up -d --build
```

| Service | Adresse locale |
| --- | --- |
| Application web | http://localhost |
| API Go | http://localhost:8082 |
| phpMyAdmin | http://localhost:8081 |

La configuration de développement monte les sources locales dans les conteneurs. L'API est exécutée avec `go run .` ; un redémarrage du service peut être nécessaire après une modification du code Go.

MariaDB crée la base configurée au premier démarrage d'un répertoire de données vide. Vérifier ensuite que les tables et les données de départ nécessaires ont bien été initialisées selon le projet avant d'utiliser l'application.

### 4. Vérifier le démarrage

```bash
docker compose -f docker-compose.dev.yml ps
docker compose -f docker-compose.dev.yml logs -f api-silver-happy
curl http://localhost:8082/
```

La racine de l'API retourne `API Go : En ligne !` lorsque le serveur répond. Ce contrôle ne garantit pas le fonctionnement de toutes les fonctionnalités métier.

### 5. Arrêter les services

```bash
docker compose -f docker-compose.dev.yml down
```

Les données enregistrées dans le dossier `mariadb/` sont conservées.

## Environnement de production

Le fichier `docker-compose.prod.yml` utilise des images applicatives préconstruites et ajoute Nginx Proxy Manager et Dockhand. Configurer le fichier `.env`, l'accès aux images et les paramètres des services externes avant le déploiement.

```bash
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d
```

| Service | Port publié |
| --- | --- |
| Nginx Proxy Manager (HTTP / HTTPS) | 80 / 443 |
| Administration du reverse proxy | 81 |
| Application web | 8080 |
| API Go | 8082 |
| phpMyAdmin | 8081 |
| Dockhand | 3000 |

Les images applicatives déclarées sont `rmvlx/web-silver-happy:latest` et `rmvlx/api-silver-happy:latest`. Elles doivent être accessibles depuis le registre pour utiliser cette configuration. Ne pas lancer simultanément les deux environnements sans adapter les noms des conteneurs et les ports.

Avant une mise en ligne publique, configurer les domaines, le HTTPS et les règles de pare-feu, restreindre l'accès aux interfaces d'administration (notamment Dockhand, qui monte le socket Docker), vérifier la persistance des fichiers téléversés et utiliser les identifiants Stripe de test pendant les essais.

## Exemples de routes API

L'API est organisée par domaine fonctionnel. Quelques routes déclarées dans `api/main.go` :

| Route | Fonction |
| --- | --- |
| `/` | Vérification de la disponibilité de l'API |
| `/auth/register` | Inscription |
| `/auth/login` | Connexion |
| `/service/read` | Consultation des services |
| `/evenement/read` | Consultation des événements |
| `/prestataires/read` | Consultation des prestataires |
| `/senior/reservations/create` | Création d'une réservation |
| `/prestataire/planning/{id}/available` | Disponibilités d'un prestataire |
| `/panier/get` | Consultation du panier |
| `/factures/user/{id}` | Factures d'un utilisateur |
| `/dashboard/revenus` | Indicateurs de revenus |
| `/comptable/factures` | Consultation des factures pour la comptabilité |

Les méthodes HTTP, paramètres, corps de requête et exigences d'authentification doivent être consultés dans les handlers associés. Les chemins ci-dessus ne constituent pas une spécification OpenAPI complète.

## Compétences techniques mises en pratique

- Développement d'une application web et d'une API en Go.
- Organisation du backend en modules métier et gestion des données relationnelles.
- Authentification et intégration de services tiers.
- Gestion de réservations, de transactions et de documents PDF.
- Conteneurisation multi-services, réseaux Docker, contrôles de santé et persistance.
- Séparation des environnements de développement et de production.
- Versionnement du code et organisation d'un projet avec Git.

## Contributeurs

Retrouvez les contributions au projet dans [l'historique GitHub](https://github.com/Amra1508/Silver-Happy/graphs/contributors).

