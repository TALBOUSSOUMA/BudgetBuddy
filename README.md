
# BudgetBuddy

> Application web de gestion de budget personnel qui permet de suivre ses dépenses, les organiser par catégorie et visualiser leur évolution dans le temps.


![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Stack](https://img.shields.io/badge/stack-React%2FNode.js%2FPostgreSQL-informational)
![Statut](https://img.shields.io/badge/statut-en%20développement-yellow)

---

## Sommaire

- [Présentation](#présentation)
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Lancement](#lancement)
- [Variables d'environnement](#variables-denvironnement)
- [Tests](#tests)
- [Structure du projet](#structure-du-projet)
- [Équipe](#équipe)

---

## Présentation

BudgetBuddy aide les utilisateurs à mieux gérer leur argent au quotidien en offrant une vision claire et simple de leurs finances personnelles. L'application s'adresse à toute personne souhaitant suivre ses dépenses sans complexité.

**Fonctionnalités principales :**

- Authentification : Inscription, connexion et déconnexion des utilisateurs (avec JWT)
- Suivi des dépenses : Ajouter, modifier et supprimer des transactions personnelles
- Visualisation graphique : Afficher l'évolution des dépenses avec des graphiques

---

## Prérequis

Avant de commencer, assure-toi d'avoir installé :

| Outil | Version minimale | Lien |
|---|---|---|
| Node.js | 20.x | [https://nodejs.org/] |
| npm | 10.x | inclus avec Node.js |
| PostgreSQL | 15.x | [https://www.postgresql.org/] |
| Git | 2.x | [https://git-scm.com/] |

---

## Installation

```bash
# 1. Cloner le dépôt
git clone https://github.com/[votre-organisation]/budgetbuddy.git
cd budgetbuddy

# 2. Installer les dépendances
# Backend
cd backend
npm install

# Frontend (dans un autre terminal)
cd ../frontend
npm install

# 3. Copier les fichiers d'environnement
cd ../backend
cp .env.example .env

# 4. Configurer la base de données (voir section Variables d'environnement)

# 5. Initialiser la base de données
npm run db:migrate
npm run db:seed
```

---

## Lancement

```bash
# Terminal 1 - Backend (API)
cd backend
npm run dev
# API accessible sur : http://localhost:3001

# Terminal 2 - Frontend (application React)
cd frontend
npm start
# Application accessible sur : http://localhost:3000
---

## Variables d'environnement

Le fichier `.env` doit contenir les variables suivantes :

```env
# Serveur
PORT=3001
NODE_ENV=development

# Base de données PostgreSQL
DB_HOST=localhost
DB_PORT=5432
DB_NAME=budgetbuddy_dev
DB_USER=postgres
DB_PASSWORD=postgres

# JWT (pour l'authentification)
JWT_SECRET=votre_secret_jwt
JWT_EXPIRES_IN=7d

# Frontend URL (pour CORS)
FRONTEND_URL=http://localhost:3000
```

> ⚠️ Ne jamais committer le fichier `.env`. Il doit être dans le `.gitignore`.

---

## Tests

```bash
# Backend
cd backend
npm test                 # Lance tous les tests
npm run test:watch       # Lance les tests en mode watch
npm run test:coverage    # Génère un rapport de couverture

# Frontend
cd frontend
npm test                 # Lance les tests React

---

## Structure du projet

```
budgetbuddy/
├── backend/                 # API Node.js/Express
│   ├── src/
│   │   ├── controllers/     # Logique métier
│   │   ├── models/          # Modèles de données
│   │   ├── routes/          # Routes API
│   │   ├── middleware/      # Middlewares (auth, validation)
│   │   └── utils/           # Fonctions utilitaires
│   ├── tests/               # Tests unitaires et d'intégration
│   ├── .env.example         # Template des variables d'environnement
│   ├── .gitignore           # Fichiers ignorés par Git (backend)
│   └── package.json
│
├── frontend/                # Application React
│   ├── src/
│   │   ├── components/      # Composants réutilisables
│   │   ├── pages/           # Pages de l'application
│   │   ├── services/        # Appels API
│   │   ├── utils/           # Fonctions utilitaires
│   │   └── styles/          # Fichiers CSS
│   ├── public/
│   ├── .gitignore           # Fichiers ignorés par Git (frontend)
│   └── package.json
│
├── .gitignore               # Fichiers ignorés par Git (racine)
└── README.md                # Ce fichier
```

---

## Équipe

| Nom | Rôle | Contact |
|---|---|---|
| Benedicte TALBOUSSOUMA | Dev FullStack | [GitHub : TALBOUSSOUMA] |


---

## Licence

Usage interne uniquement — Projet personnel

---

*Dernière mise à jour : 18 mars 2026
