# Polymathee - API

API Flask du projet Polymathee, réalisé en groupe pendant l'année universitaire 2024-2025.

Le projet porte sur l'exploitation de données publiques relatives à l'apprentissage en Île-de-France, notamment le jeu de données 2008-2009 utilisé pendant le projet ([data.gouv.fr](https://www.data.gouv.fr/fr/datasets/apprentissage-effectifs-detailles-2008-2009-idf/)). L'API interroge une base relationnelle et fournit les résultats utilisés par l'application web pour présenter différentes statistiques.

Dans le cadre du projet, ma contribution principale a été le développement de l'application web et de son intégration avec l'API, en complément du travail de l'équipe sur le modèle de données, la préparation des données et les requêtes SQL.

## Fonctionnalités de l'API

Les routes sont regroupées sous le préfixe `/apprentis` :

| Route | Utilisation |
|---|---|
| `GET /hello-world` | Vérification simple de l'API |
| `GET /most-common-specialties` | Spécialités les plus représentées par type de diplôme |
| `GET /top-schools-by-diplomas` | Établissements proposant le plus de diplômes différents |
| `GET /diplomes` | Liste des diplômes disponibles |
| `GET /ville-jeunes?diplome=...&annee=...` | Principales villes d'origine pour un diplôme et une année |
| `GET /duree-formation?annee=...` | Durée moyenne des formations par type de diplôme |
| `GET /organismes-gestion?annee=...` | Établissements rattachés aux organismes de gestion |
| `GET /specialites-handicap?annee=...` | Part des jeunes déclarés en situation de handicap par spécialité |
| `GET /annee-scolaire` | Années scolaires présentes dans la base |

Les résultats sont renvoyés au format JSON. Les routes qui reçoivent des paramètres d'année ou de diplôme s'appuient sur les données présentes dans la base.

## Technologies

- Python 3.11 ou supérieur
- Flask et Flask-RESTful
- MySQL avec `mysql-connector-python`
- `python-dotenv` pour la configuration locale
- Pytest, Bandit et outils de qualité de code dans les dépendances de développement

## Prérequis

- Python 3.11 ou supérieur
- Un serveur MySQL accessible
- Une base créée avec les tables attendues par les requêtes de l'API

Le schéma SQL et les données de travail ne sont pas fournis dans ce dépôt. Le compte rendu du projet décrit le modèle de données et les requêtes utilisées. Le script de préparation automatisée des données était livré séparément dans le cadre du cours.

## Installation locale

Depuis la racine du dépôt :

```bash
python -m venv .venv
```

Activer l'environnement virtuel :

```bash
# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Installer le projet :

```bash
python -m pip install --upgrade pip
python -m pip install -e .
```

## Configuration

Le backend charge ses paramètres depuis les variables d'environnement. Pour un lancement local, créer un fichier `.env` à la racine du dépôt. Ne jamais y placer de vrais identifiants dans un commit.

Variables utilisées par la configuration :

```dotenv
FRONT_END_URL=http://localhost:4200

DB_HOST=localhost
DB_PORT=3306
DB_NAME=polymathee
DB_USER=YOUR_DATABASE_USER
DB_PWD=YOUR_DATABASE_PASSWORD

FLASK_DEBUG=false
FLASK_HOST=127.0.0.1
FLASK_PORT=5050

# Chemins de certificats si la configuration locale en utilise
CERTIFICATE_CRT_FOLDER=
CERTIFICATE_KEY_FOLDER=
```

Adapter les paramètres à votre instance MySQL et à votre environnement. Le compte MySQL doit avoir accès à la base et aux tables attendues par les requêtes.

> À vérifier avant de construire l’image : `pyproject.toml` déclare Python `>3.10`, alors que le Dockerfile utilise actuellement `python:3.10`. Les deux fichiers doivent être alignés pour garantir une installation cohérente.

## Démarrer l'API

```bash
python polymathee_sme/rest_api.py
```

L'adresse et le port d'écoute sont définis par `FLASK_HOST` et `FLASK_PORT`.

## Tests

Les dépendances de développement sont déclarées dans `pyproject.toml` :

```bash
python -m pip install -e ".[dev]"
pytest
```

La configuration exacte des variables et de la base doit être adaptée à l'environnement de test.

## Dépôts associés

- [Polymathee-SApp](https://github.com/nayren23/Polymathee-SApp) - interface Angular

## Équipe

Projet réalisé avec Maxime Fahim, Abdel-Waheb Sakkal et Vidjay Velayoudam.

## État du projet

Projet universitaire terminé en 2025. Le dépôt est conservé pour présenter le travail réalisé ; il n'est pas annoncé comme un service de production maintenu.
