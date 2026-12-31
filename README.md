# Connexion avec Google, GitHub et Discord

TP de BUT Informatique (semestre 4, module R401), publié en février 2026 : ajouter la connexion OAuth 2.0 à une application Vue.js et Express.

## Ce qui était fourni et ce que j'ai fait

- **Fourni avec le sujet** : l'application avec inscription et connexion par e-mail, les jetons JWT et la base MongoDB.
- **Demandé** : la connexion avec Google, dans `backend/config/passport.js` et `backend/routes/auth.js`.
- **Ajouté en plus du sujet** : la connexion avec GitHub et avec Discord.

## Fonctionnement

1. L'utilisateur clique sur un bouton et autorise l'accès chez Google, GitHub ou Discord.
2. Le serveur retrouve son compte ou le crée.
3. Il génère un jeton JWT et renvoie l'utilisateur vers l'application.

## Technologies

Vue 3, Vite, Express 5, Passport, JWT et MongoDB.

## Installation

Il faut Node.js 20 et MongoDB.

```bash
git clone https://github.com/ztalali09/mini-projet-Zakaria.git
cd mini-projet-Zakaria/backend
npm install
cp .env.example .env    # puis remplir les identifiants OAuth
npm run dev
```

Dans un second terminal :

```bash
cd mini-projet-Zakaria/frontend
npm install
cp .env.example .env
npm run dev
```

L'application s'ouvre sur http://localhost:5173 et le serveur sur http://localhost:3000. Chaque service demande de déclarer une adresse de retour, par exemple `http://localhost:3000/auth/google/callback`.

## Limites

- Le jeton est transmis dans l'adresse de la page de retour, ce qui convient à un exercice mais pas à un site réel.
