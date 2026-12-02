cat > README.md << 'EOF'
# Smart Traffic

Projet universitaire : un système qui prédit la congestion routière et recommande le meilleur itinéraire. Il repose sur la simulation de trafic (SUMO), le Machine Learning (Python) et un algorithme de plus court chemin (Dijkstra).

## Organisation du projet

    smart-traffic/
    ├── README.md
    ├── sumo/      Groupe 1 : réseau, véhicules, scénarios (à venir)
    ├── ml/        Groupe 2 : moteur Python
    │   ├── src/         fonctions du moteur (collecte, dataset, entraînement...)
    │   ├── notebooks/   essais et exploration des données
    │   ├── data/        petits échantillons de données uniquement
    │   ├── models/      modèles entraînés
    │   ├── api/         serveur reliant le moteur à l'interface
    │   └── requirements.txt
    ├── web/       interface de l'application (à décider)
    └── docs/      documentation et captures d'écran (à venir)

| Dossier | Responsable |
|---|---|
| sumo/ | (à compléter) |
| ml/ | (à compléter) |
| web/ | (à compléter) |

## Installation (moteur Python)

Prérequis : Python 3 et Git.

1. Récupérer le projet :

        git clone https://github.com/desireyoumbi/smart-traffic.git
        cd smart-traffic

2. Créer l'environnement virtuel (une seule fois) :

        python3 -m venv ~/sumo-env

3. L'activer (à chaque nouveau terminal) :

        source ~/sumo-env/bin/activate

4. Installer les outils (une seule fois) :

        pip install -r ml/requirements.txt

5. Vérifier :

        sumo --version

Version de SUMO utilisée par l'équipe : 1.28.0.

## Règles de travail

- On ne travaille jamais directement sur `main` : une branche par personne ou par tâche.
- Tout travail passe par une Pull Request, relue par au moins une autre personne.
- Chaque Pull Request contient une courte description et une capture d'écran.
- Les captures se rangent dans `docs/captures/`, nommées avec la date (ex. `2026-12-05-reseau.png`).
- Les gros fichiers (résultats de simulation, grands jeux de données) ne vont pas dans Git.

## Décisions en attente

- Outil de l'interface : Laravel ou outil Python.
- Réseau simulé : ville fictive ou zone de Douala.
- Cible de la prédiction : vitesse future ou temps de parcours.
- Variables collectées, fréquence et modèle de Machine Learning à tester.
- Mesure du gain de temps obtenu.
EOF

## Travailler avec les branches

Chaque membre travaille sur sa propre branche, une branche par tâche (courte, avec un objectif clair). On ne réutilise pas une ancienne branche : pour une nouvelle tâche, on repart de `main`.

1. Récupérer la dernière version :

        git checkout main
        git pull

2. Créer sa branche :

        git checkout -b nom-de-la-tache

3. Travailler, puis envoyer :

        git add fichier-ou-dossier
        git commit -m "Message qui décrit le contenu"
        git push -u origin nom-de-la-tache

4. Sur GitHub, ouvrir une Pull Request avec une courte description et une capture d'écran. Au moins une autre personne la relit avant la fusion dans `main`.

Convention de nommage proposée (à valider en réunion) : un préfixe selon le groupe, par exemple `sumo-reseau-routier` ou `ml-collecte-traci`.

Le dossier `sumo/` n'existe pas encore : le groupe 1 le créera dans sa première branche, avec au moins un fichier dedans (Git ne garde pas les dossiers vides).

## Installation de l'interface (Laravel)

Prérequis : PHP et Composer.

1. Se placer dans le dossier :

        cd web

2. Installer les bibliothèques (recrée le dossier `vendor/`, qui n'est pas partagé) :

        composer install

3. Créer sa configuration locale (le fichier `.env` n'est pas partagé non plus) :

        cp .env.example .env
        php artisan key:generate

4. Démarrer le serveur de test :

        php artisan serve

La page d'accueil de Laravel s'affiche à l'adresse indiquée dans le terminal (en général http://127.0.0.1:8000).

Chaque membre a son propre fichier `.env`, qui ne doit jamais être envoyé sur GitHub : il contiendra plus tard des mots de passe.
