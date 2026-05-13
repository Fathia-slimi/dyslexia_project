# Frontend - Dyslexia Application 🎨

## Description

Le frontend est une application **Vue.js** moderne qui fournit l'interface utilisateur pour l'application Dyslexia.

### Technologies Utilisées
- **Framework** : Vue.js
- **Langage** : JavaScript/TypeScript
- **Gestionnaire de Paquets** : npm
- **Type de Projet** : Repository original `NidhalNaffati/dyslexia_frontend_v2`

### Composition du Code
- **Vue.js** : 83%
- **JavaScript** : 11.7%
- **TypeScript** : 4.1%
- **Autres** : 1.2%

---

## Structure du Frontend

```
frontend/
├── src/
│   ├── components/       # Composants Vue réutilisables
│   ├── views/           # Pages principales
│   ├── assets/          # Images, icônes, styles
│   ├── App.vue          # Composant racine
│   └── main.js          # Point d'entrée
├── public/              # Fichiers statiques
├── package.json         # Dépendances npm
├── vue.config.js        # Configuration Vue
└── README.md            # Ce fichier
```

---

## Installation et Configuration ⚙️

### Prérequis
- **Node.js** v14 ou supérieur
- **npm** v6 ou supérieur (ou yarn)

### Étapes d'Installation

1. **Accédez au dossier frontend** :
```bash
cd frontend
```

2. **Installez les dépendances** :
```bash
npm install
```

(Ou avec yarn : `yarn install`)

3. **Vérifiez l'installation** :
```bash
npm --version
node --version
```

---

## Scripts Disponibles 📝

### Développement
```bash
npm run serve
```
Lance le serveur de développement avec hot-reload.  
Accédez à : `http://localhost:8080`

### Production
```bash
npm run build
```
Crée une build optimisée pour la production.  
Les fichiers seront dans le dossier `dist/`

### Linting
```bash
npm run lint
```
Analyse et corrige les erreurs de code selon les standards du projet.

---

## Configuration 🔧

### Variables d'Environnement

Créez un fichier `.env.local` à la racine du dossier `frontend/` :

```env
# Backend API URL
VUE_APP_API_URL=http://localhost:8080/api

# Mode développement
VUE_APP_ENV=development
```

### Pour la Production

Créez un fichier `.env.production` :

```env
# Backend API URL (production)
VUE_APP_API_URL=https://api.votredomaine.com/api

# Mode production
VUE_APP_ENV=production
```

---

## Connexion avec le Backend 🔗

L'application frontend communique avec le backend Java via les APIs REST.

### Configuration Recommandée

1. **Assurez-vous que le backend est en cours d'exécution** :
```bash
# Terminal 1 - Backend
cd backend
mvn spring-boot:run
```

2. **Lancez le frontend** :
```bash
# Terminal 2 - Frontend
cd frontend
npm run serve
```

3. **Testez la connexion** :
   - Vérifiez que l'interface charge correctement
   - Consultez la console pour les erreurs de connexion
   - Vérifiez les DevTools du navigateur (F12 > Network)

---

## Développement 🚀

### Structure des Composants

```
src/
├── components/
│   ├── Header.vue       # Composant Header
│   ├── Navigation.vue   # Composant Navigation
│   └── ...
├── views/
│   ├── Home.vue        # Page d'accueil
│   ├── Dashboard.vue   # Tableau de bord
│   └── ...
└── App.vue             # Composant racine
```

### Hot Module Replacement (HMR)

Lors du développement avec `npm run serve`, toute modification de fichier rechargera automatiquement l'application.

### DevTools Vue

Installez l'extension [Vue DevTools](https://devtools.vuejs.org/) pour déboguer facilement.

---

## Build et Déploiement 📦

### Build pour Production

```bash
npm run build
```

Cela crée un dossier `dist/` avec tous les fichiers optimisés.

### Déploiement

Vous pouvez déployer le contenu du dossier `dist/` sur :
- GitHub Pages
- Netlify
- Vercel
- Heroku
- Votre serveur web personnel

---

## Dépannage 🔍

### Le frontend ne se connecte pas au backend
- Vérifiez que le backend est en cours d'exécution
- Vérifiez l'URL de l'API dans `.env.local`
- Consultez les erreurs CORS dans la console du navigateur

### Le port 8080 est déjà utilisé
```bash
# Spécifiez un port différent
npm run serve -- --port 3000
```

### Erreurs npm
```bash
# Supprimez les dépendances et réinstallez
rm -rf node_modules package-lock.json
npm install
```

### Hot-reload ne fonctionne pas
- Vérifiez que le serveur de développement est bien lancé
- Rechargez la page manuellement (F5)
- Redémarrez le serveur

---

## Ressources 📚

- [Documentation Vue.js](https://vuejs.org/)
- [Vue CLI Guide](https://cli.vuejs.org/)
- [Axios (pour les requêtes HTTP)](https://axios-http.com/)
- [Repository Original](https://github.com/NidhalNaffati/dyslexia_frontend_v2)

---

## Support 💬

Pour toute question concernant le frontend :
- Consultez la documentation Vue.js
- Vérifiez les issues du repository
- Contactez l'équipe de développement

---

**Mis à jour :** 2026-05-13
