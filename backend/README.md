# Backend - Dyslexia Application 🖥️

## Description

Le backend est une application **Java** qui fournit les APIs et la logique métier pour l'application Dyslexia.

### Technologies Utilisées
- **Langage** : Java
- **Build Tool** : Maven
- **Type de Projet** : Repository original `NidhalNaffati/dyslexia`

---

## Structure du Backend

```
backend/
├── src/
│   ├── main/
│   │   ├── java/         # Code source Java
│   │   └── resources/    # Fichiers de configuration
│   └── test/             # Tests unitaires
├── pom.xml               # Configuration Maven
└── README.md             # Ce fichier
```

---

## Installation et Configuration ⚙️

### Prérequis
- **Java JDK** 8 ou supérieur
- **Maven** 3.6 ou supérieur

### Étapes d'Installation

1. **Accédez au dossier backend** :
```bash
cd backend
```

2. **Téléchargez les dépendances** :
```bash
mvn clean install
```

3. **Compilez le projet** :
```bash
mvn compile
```

---

## Exécution 🚀

### Mode Développement
```bash
# Avec Maven
mvn spring-boot:run

# Ou avec votre IDE (IntelliJ IDEA, Eclipse, VS Code)
# Cliquez simplement sur "Run" après avoir configuré la configuration
```

### Mode Production
```bash
# Créez un JAR exécutable
mvn clean package

# Exécutez le JAR
java -jar target/dyslexia-app.jar
```

---

## Tests 🧪

Exécutez les tests unitaires :
```bash
mvn test
```

---

## Configuration 🔧

Les fichiers de configuration se trouvent généralement dans :
- `src/main/resources/application.properties`
- `src/main/resources/application.yml`

Assurez-vous de configurer :
- La base de données
- Les ports d'exécution
- Les variables d'environnement

---

## API Documentation 📚

Les endpoints API sont documentés à l'adresse :
- `http://localhost:8080/swagger-ui.html` (si Swagger est configuré)
- Ou consultez la documentation interne du projet

---

## Connexion avec le Frontend

Le frontend Vue.js fera des appels HTTP à ce backend. Assurez-vous que :

1. Le backend est en cours d'exécution
2. Les ports sont correctement configurés
3. Les headers CORS sont correctement définis

---

## Dépannage 🔍

### Port déjà utilisé
```bash
# Changez le port dans application.properties
server.port=8081
```

### Erreurs Maven
```bash
# Effacez le cache Maven
rm -rf ~/.m2/repository
mvn clean install
```

---

## Support 💬

Pour toute question concernant le backend, consultez :
- La documentation du projet original : [NidhalNaffati/dyslexia](https://github.com/NidhalNaffati/dyslexia)
- Les issues du repository
- Les commandes Maven ci-dessus

---

**Mis à jour :** 2026-05-13
