# Model - Machine Learning for Dyslexia 🧠

## Description

Le dossier **model** contient le modèle de Machine Learning pour l'application Dyslexia.

### Technologies Utilisées
- **Format** : Jupyter Notebook
- **Langage** : Python
- **Type de Projet** : Repository original `Fathia-slimi/model`
- **Composition** : 100% Jupyter Notebook

---

## Structure du Model

```
model/
├── dyslexic.ipynb       # Notebook principal avec le modèle ML
└── README.md            # Ce fichier
```

---

## Fichiers Principaux 📊

### dyslexic.ipynb
Notebook Jupyter complet contenant :
- Importation et préparation des données
- Exploration des données (EDA)
- Entraînement du modèle ML
- Évaluation et métriques
- Visualisations
- Résultats et conclusions

---

## Installation et Configuration ⚙️

### Prérequis
- **Python** 3.7 ou supérieur
- **Jupyter Notebook** ou **JupyterLab**
- **Bibliothèques Python** : pandas, numpy, scikit-learn, matplotlib, seaborn, etc.

### Étapes d'Installation

1. **Accédez au dossier model** :
```bash
cd model
```

2. **Installez Jupyter** :
```bash
pip install jupyter
```

3. **Installez les dépendances** :
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

---

## Utilisation 🚀

### Ouvrir le Notebook

```bash
jupyter notebook dyslexic.ipynb
```

Ou avec JupyterLab :

```bash
jupyter lab dyslexic.ipynb
```

### Exécuter les Cellules

1. Ouvrez le notebook dans Jupyter
2. Exécutez les cellules dans l'ordre (Shift + Enter)
3. Consultez les résultats et visualisations

---

## Exporter le Modèle 📤

Pour utiliser le modèle entraîné dans l'application :

### Format pickle
```python
import pickle

# Sauvegarder le modèle
with open('dyslexia_model.pkl', 'wb') as f:
    pickle.dump(model, f)

# Charger le modèle
with open('dyslexia_model.pkl', 'rb') as f:
    loaded_model = pickle.load(f)
```

### Format joblib (recommandé)
```python
import joblib

# Sauvegarder le modèle
joblib.dump(model, 'dyslexia_model.joblib')

# Charger le modèle
model = joblib.load('dyslexia_model.joblib')
```

---

## Intégration avec le Backend 🔗

Pour intégrer le modèle au backend Java :

### 1. Créer une API Python Flask
```python
from flask import Flask, request, jsonify
import joblib

app = Flask(__name__)
model = joblib.load('dyslexia_model.joblib')

@app.route('/predict', methods=['POST'])
def predict():
    data = request.json
    prediction = model.predict([data['features']])
    return jsonify({'prediction': prediction[0]})
```

### 2. Appeler depuis le Backend Java
```java
// Utiliser HttpClient pour appeler l'API Python
HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("http://localhost:5000/predict"))
    .POST(HttpRequest.BodyPublishers.ofString(jsonData))
    .build();
```

---

## Dépannage 🔍

### Jupyter ne démarre pas
```bash
# Vérifiez l'installation
python -m jupyter --version

# Réinstallez si nécessaire
pip install --upgrade jupyter
```

### Erreurs d'import
```bash
# Installez les bibliothèques manquantes
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Modèle trop volumineux
- Compressez le modèle après l'entraînement
- Utilisez joblib plutôt que pickle
- Optimisez les paramètres du modèle

---

## Ressources 📚

- [Documentation Jupyter](https://jupyter.org/documentation)
- [Scikit-learn Guide](https://scikit-learn.org/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Tutorial](https://matplotlib.org/stable/tutorials/index.html)

---

## Support 💬

Pour toute question concernant le modèle :
- Consultez les commentaires dans le notebook
- Vérifiez la documentation scikit-learn
- Contactez l'équipe de développement

---

**Créé par:** Fathia-slimi  
**Mis à jour :** 2026-05-13
