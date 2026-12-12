# LLM-DNA-project

---

## ⚙️ Installation

### 1. Créer l'environnement virtuel

```bash
python3 -m venv venv
```

> [!TIP]
> Cette commande crée un environnement Python isolé dans le dossier `venv/`.

### 2. Activer l'environnement virtuel

```bash
source venv/bin/activate
```

Sous Windows :

```powershell
venv\Scripts\activate
```

### 3. Mettre à jour pip

```bash
python -m pip install --upgrade pip
```

### 4. Installer les dépendances

Installer les bibliothèques nécessaires au projet :

```bash
pip install -r requirements.txt
```

### 5. Désactiver l'environnement virtuel

Une fois le travail terminé, quitter l'environnement virtuel :

```bash
deactivate
```

---

## 📁 Configuration du `.gitignore`

Le dossier `venv/` ne doit pas être versionné sur GitHub.

Ajouter les lignes suivantes dans le fichier `.gitignore` :

```gitignore
# Environnement virtuel Python
venv/

# Fichiers temporaires Python
__pycache__/
*.pyc
```
