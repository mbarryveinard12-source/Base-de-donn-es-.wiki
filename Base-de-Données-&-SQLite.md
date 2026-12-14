# 📚 Documentation du projet : Base de Données & SQLite

Cette page regroupe les notions théoriques liées au projet ainsi que le fonctionnement du programme `JLOG2.PY`.

---

## 1. Qu'est-ce qu'une base de données ?
Une **base de données (BDD)** est un espace de stockage structuré permettant de conserver, d'organiser et de retrouver facilement de grandes quantités d'informations.

Contrairement à un simple fichier texte (comme `log.txt` dans la première version du script), une base de données organise les informations sous forme de **tables** (composées de lignes et de colonnes), ce qui permet de :
* **Structurer les données** de manière logique et uniforme.
* **Éviter les doublons** et garantir la cohérence des informations.
* **Effectuer des recherches rapides** et ciblées (ex. : filtrer les connexions d'un utilisateur précis).

---

## 2. Qu'est-ce que SQLite ?
**SQLite** est un système de gestion de base de données (SGBD) relationnel léger qui stocke l'intégralité de la base dans un **seul fichier local** (ici `connexions.db`).

Ses principaux avantages sont :
* **Sans serveur :** Il ne nécessite aucune installation lourde ni configuration de serveur externe.
* **Intégré à Python :** Le module `sqlite3` est nativement inclus dans Python, ce qui le rend idéal pour les applications locales et l'apprentissage du langage SQL.
* **Portabilité :** Le fichier `.db` peut être facilement déplacé ou partagé.

---

## 3. Évolution du programme : de `jlog1.py` à `JLOG2.PY`
* **Version 1 (`jlog1.py`) :** Les informations de connexion étaient écrites à la suite sous forme de texte brut dans `log.txt`.
* **Version 2 (`JLOG2.PY`) :** Le script se connecte à `connexions.db`, crée une table `logs` (avec les colonnes `id`, `utilisateur`, `date_connexion`, `heure_connexion`) et y insère chaque nouvelle connexion via une requête SQL `INSERT INTO`.

