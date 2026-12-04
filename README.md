# Station météo IoT – DHT11 avec Django

Application web Django qui reçoit les mesures d'un capteur **DHT11** (température et humidité), les stocke, les affiche dans un tableau de bord avec un graphique, et envoie une **alerte WhatsApp** quand un seuil est dépassé.

## Fonctionnalités

| Fonction | Détail |
|---|---|
| Réception des mesures | API REST (`POST /api/add/`) : le capteur, via un microcontrôleur ou tout client HTTP, envoie `temperature` et `humidite` |
| Stockage | Base SQLite, modèle `DHT11` (température, humidité, date) |
| Tableau de bord | Page `/` avec l'historique des mesures et une courbe (Chart.js) |
| Seuils d'alerte | Page de configuration : température max, humidité max, numéro WhatsApp |
| Alertes WhatsApp | Envoi via l'API Twilio quand un seuil est dépassé, avec un délai de 5 min entre deux alertes |
| Tests | Boutons « Tester la notification » et « Simuler une alerte » |

## API

| Méthode | URL | Rôle |
|---|---|---|
| `POST` | `/api/add/` | Ajouter une mesure (`{"temperature": 25.4, "humidite": 61}`) |
| `GET` | `/api/last/` | Dernière mesure |
| `GET` | `/api/all/` | Toutes les mesures, de la plus récente à la plus ancienne |

## Technologies

| Outil | Usage |
|---|---|
| Python, Django 5.2 | Application web |
| Django REST Framework | API des mesures |
| SQLite | Base de données |
| Chart.js | Graphique du tableau de bord |
| Twilio (WhatsApp) | Notifications d'alerte |
| Capteur DHT11 | Température et humidité |

## Installation

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/mhandibrahim6-del/Projet-Django.git
   cd Projet-Django
   ```
2. Créer un environnement virtuel et installer les dépendances :
   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows  (Linux/Mac : source venv/bin/activate)
   pip install -r requirements.txt
   ```
3. Créer la base de données :
   ```bash
   python manage.py migrate
   ```
4. Lancer le serveur (accessible depuis le réseau local pour que le capteur puisse envoyer ses mesures) :
   ```bash
   python manage.py runserver 0.0.0.0:8000
   ```
5. Ouvrir `http://127.0.0.1:8000/`. Ajouter l'adresse IP du PC dans `ALLOWED_HOSTS` (`projet/settings.py`) si nécessaire.
6. Pour les alertes WhatsApp, renseigner le SID et le jeton Twilio et le numéro de destination dans la page de configuration.

## Auteur

Brahim MAHANDI – élève ingénieur, Génie des Systèmes Industriels, option Mécatronique, EHEIM Oujda
