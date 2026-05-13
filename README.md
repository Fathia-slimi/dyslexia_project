# Dyslexia Project 🧠

## Description Générale

Le projet **Dyslexia** est une application complète et intelligente conçue pour aider les personnes atteintes de dyslexie. Ce projet fusionné combine un backend Java robuste, un frontend Vue.js moderne et un modèle de Machine Learning avancé.

### Objectif
Fournir une plateforme accessible et conviviale pour les utilisateurs dyslexiques avec des outils d'apprentissage, de support personnalisés et des prédictions intelligentes basées sur l'IA.

---

## Fonctionnalités ✨

### Backend (Java)
- Architecture solide basée sur Java
- APIs RESTful pour la gestion des données
- Authentification et autorisation sécurisées
- Gestion de base de données
- Logique métier avancée
- Intégration avec le modèle ML

### Frontend (Vue.js)
- Interface utilisateur moderne et intuitive
- Réactivité en temps réel
- Design responsive (mobile, tablette, desktop)
- Composants réutilisables
- Hot-reload en développement
- Affichage des prédictions ML

### Model (Machine Learning - Python)
- Modèle entraîné pour la détection et l'analyse de la dyslexie
- Notebook Jupyter complet avec EDA
- Export et déploiement du modèle
- API Flask pour les prédictions
- Intégration avec le backend Java

---

## Structure du Projet 📁

```
dyslexia_project/
├── backend/                    # Application Java
│   ├── src/                   # Code source Java
│   ├── pom.xml                # Configuration Maven
│   ├── README.md              # Documentation backend
│   └── [autres fichiers Java]
│
├── frontend/                   # Application Vue.js
│   ├── src/                   # Composants et logique Vue
│   ├── public/                # Assets statiques
│   ├── package.json           # Dépendances npm
│   ├── vue.config.js          # Configuration Vue
│   ├── README.md              # Documentation frontend
│   └── [autres fichiers Vue]
│
├── model/                      # Modèle Machine Learning
│   ├── dyslexic.ipynb         # Notebook Jupyter principal
│   ├── README.md              # Documentation modèle
│   └── [fichiers Python]
│
└── README.md                   # Ce fichier
```

### Détails des Dossiers

**`/backend`** (Java)
- Backend Java original du projet dyslexia
- Gère la logique métier et l'accès aux données
- Expose des APIs REST pour le frontend
- Intègre les prédictions du modèle ML

**`/frontend`** (Vue.js)
- Frontend Vue.js original du projet dyslexia_frontend_v2
- Consomme les APIs du backend
- Fournit l'interface utilisateur
- Affiche les résultats du modèle ML

**`/model`** (Machine Learning - Python)
- Modèle ML entraîné en Jupyter Notebook
- Ensemble de données d'entraînement et de test
- Scripts d'exportation du modèle
- Documentation d'intégration

---

## Installation 🚀

### Prérequis Globaux
- **Node.js** (v14 ou supérieur) - Pour le frontend
- **npm** ou **yarn** - Gestionnaire de paquets JavaScript
- **Java** (JDK 8 ou supérieur) - Pour le backend
- **Maven** - Pour construire le backend
- **Python** (3.7 ou supérieur) - Pour le modèle ML
- **Jupyter Notebook** - Pour exécuter le notebook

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

L'application sera accessible sur `http://localhost:8080`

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

### Installation du Modèle ML

1. Accédez au dossier model :
```bash
cd model
```

2. Installez les dépendances Python :
```bash
pip install jupyter pandas numpy scikit-learn matplotlib seaborn
```

3. Lancez Jupyter Notebook :
```bash
jupyter notebook dyslexic.ipynb
```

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

### Travail sur le Modèle ML

1. Ouvrez le notebook Jupyter :
```bash
jupyter notebook model/dyslexic.ipynb
```

2. Exécutez les cellules dans l'ordre
3. Entraînez le modèle
4. Exportez le modèle entraîné

### Flux de Développement Recommandé

1. **Modèle ML en premier** : Entraînez et testez le modèle
2. **Backend ensuite** : Créez les APIs et intégrez le modèle
3. **Frontend en dernier** : Implémentez l'interface utilisateur
4. **Test complet** : Vérifiez l'intégration end-to-end

---

## Intégration ML ↔ Backend ↔ Frontend 🔗

### Architecture d'Intégration

```
Frontend (Vue.js)
      ↓
Backend (Java APIs)
      ↓
Model ML (Python/Flask)
      ↓
Prédictions & Résultats
```

### Flux de Données

1. L'utilisateur fournit une entr��e via le frontend
2. Le frontend envoie la requête au backend Java
3. Le backend appelle l'API du modèle ML (Python)
4. Le modèle fait la prédiction
5. Les résultats sont renvoyés au frontend
6. L'interface affiche les résultats

Pour plus de détails, consultez les README de chaque dossier.

---

## Stack Technologique 🛠️

### Frontend
- **Vue.js** (83% du code frontend)
- **JavaScript** (11.7%)
- **TypeScript** (4.1%)

### Backend
- **Java** - Langage principal
- **Maven** - Gestionnaire de dépendances
- **Spring Boot** (probable)

### Machine Learning
- **Python** - Langage principal
- **Jupyter Notebook** - Interface de développement
- **Scikit-learn** - Modélisation ML
- **Pandas** - Manipulation des données
- **Numpy** - Calculs numériques
- **Matplotlib/Seaborn** - Visualisation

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

- `main` - Branche principale (production-ready)
- `develop` - Branche de développement
- `feature/*` - Branches de fonctionnalités
- `bugfix/*` - Branches de corrections

---

## Support 📞

Pour toute question ou problème :
- Consultez la documentation dans chaque dossier
- Vérifiez les issues existantes
- Créez une nouvelle issue si nécessaire
- Consultez les READMEs spécifiques :
  - `backend/README.md` - Questions backend
  - `frontend/README.md` - Questions frontend
  - `model/README.md` - Questions ML

---

## Licence 📄

Ce projet est fourni sans licence spécifique. Assurez-vous d'ajouter une licence appropriée selon vos besoins.

---

## Notes Importantes ⚠️

- Assurez-vous que le backend est en cours d'exécution avant de tester le frontend
- Assurez-vous que le modèle ML est disponible avant d'appeler l'API de prédiction
- Vérifiez que les ports sont disponibles (généralement 8080 pour Vue, 8081+ pour Java, 5000 pour Flask)
- Configurez les variables d'environnement si nécessaire
- Gardez le modèle ML à jour avec les dernières données

---

## Roadmap 🗺️

- [ ] Intégration complète ML ↔ Backend
- [ ] Optimisation du modèle ML
- [ ] Amélioration de l'interface utilisateur
- [ ] Tests unitaires complets
- [ ] Déploiement en production
- [ ] Documentation API Swagger
- [ ] Système de cache
- [ ] Métriques et monitoring

---

**Créé par:** Fathia-slimi  
**Mis à jour:** 2026-05-13  
**Status:** Actif ✅
