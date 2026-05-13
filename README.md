# Dyslexia Project 🧠

## Description Générale

Le projet **Dyslexia** est une application complète conçue pour aider les personnes atteintes de dyslexie. Ce projet fusionné combine un backend Java robuste avec un frontend Vue.js moderne et réactif.

### Objectif
Fournir une plateforme accessible et conviviale pour les utilisateurs dyslexiques avec des outils d'apprentissage et de support personnalisés.

---

## Fonctionnalités ✨

### Backend (Java)
- Architecture solide basée sur Java
- APIs RESTful pour la gestion des données
- Authentification et autorisation sécurisées
- Gestion de base de données
- Logique métier avancée

### Frontend (Vue.js)
- Interface utilisateur moderne et intuitive
- Réactivité en temps réel
- Design responsive (mobile, tablette, desktop)
- Composants réutilisables
- Hot-reload en développement

---

## Structure du Projet 📁

```
dyslexia_project/
├── backend/                    # Application Java
│   ├── src/                   # Code source Java
│   ├── pom.xml                # Configuration Maven
│   └── [autres fichiers Java]
│
├── frontend/                   # Application Vue.js
│   ├── src/                   # Composants et logique Vue
│   ├── public/                # Assets statiques
│   ├── package.json           # Dépendances npm
│   └── vue.config.js          # Configuration Vue
│
└── README.md                   # Ce fichier
```

### Détails des Dossiers

**`/backend`**
- Backend Java original du projet dyslexia
- Gère la logique métier et l'accès aux données
- Exposed des APIs pour le frontend

**`/frontend`**
- Frontend Vue.js original du projet dyslexia_frontend_v2
- Consomme les APIs du backend
- Fourni l'interface utilisateur

---

## Installation 🚀

### Prérequis
- **Node.js** (v14 ou supérieur) - Pour le frontend
- **npm** ou **yarn** - Gestionnaire de paquets
- **Java** (JDK 8 ou supérieur) - Pour le backend
- **Maven** - Pour construire le backend

### Installation du Frontend

1. Accédez au dossier frontend :
```bash
cd frontend
```

2. Installez les dépendances :
```bash
npm install
```

3. Lancez le serveur de développement :
```bash
npm run serve
```

L'application será accessible sur `http://localhost:8080`

### Installation du Backend

1. Accédez au dossier backend :
```bash
cd backend
```

2. Compilez le projet avec Maven :
```bash
mvn clean install
```

3. Lancez l'application :
```bash
mvn spring-boot:run
```

(Ou utilisez votre IDE préféré pour exécuter l'application)

---

## Utilisation 💻

### Développement Frontend

```bash
# Depuis le dossier /frontend

# Hot-reload pour le développement
npm run serve

# Build pour la production
npm run build

# Linting et correction
npm run lint
```

### Développement Backend

1. Compilez le projet :
```bash
mvn clean compile
```

2. Testez le projet :
```bash
mvn test
```

3. Lancez l'application :
```bash
mvn spring-boot:run
```

### Flux de Développement Recommandé

1. **Backend en premier** : Démarrez le serveur backend
2. **Frontend ensuite** : Lancez le serveur de développement Vue.js
3. **Testez** : L'interface frontend communiquera avec l'API backend

---

## Stack Technologique 🛠️

### Frontend
- **Vue.js** (83% du code frontend)
- **JavaScript** (11.7%)
- **TypeScript** (4.1%)

### Backend
- **Java** - Langage principal
- **Maven** - Gestionnaire de dépendances
- *Autres technologies selon votre configuration*

---

## Contribution 🤝

Les contributions sont bienvenues ! Voici comment participer :

1. Forkez le projet
2. Créez une branche pour votre fonctionnalité (`git checkout -b feature/AmazingFeature`)
3. Commitez vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Poussez vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrez une Pull Request

---

## Structure des Branches

- `master` - Branche principale (production-ready)
- `develop` - Branche de développement
- `feature/*` - Branches de fonctionnalités

---

## Support 📞

Pour toute question ou problème :
- Consultez la documentation dans chaque dossier
- Vérifiez les issues existantes
- Créez une nouvelle issue si nécessaire

---

## Licence 📄

Ce projet est fourni sans licence spécifique. Assurez-vous d'ajouter une licence appropriée selon vos besoins.

---

## Notes Importantes ⚠️

- Assurez-vous que le backend est en cours d'exécution avant de tester le frontend
- Vérifiez que les ports sont disponibles (généralement 8080 pour Vue, 8081+ pour Java)
- Configurez les variables d'environnement si nécessaire

---

**Créé par:** Fathia-slimi  
**Mis à jour:** 2026-05-13  
**Status:** Actif ✅
