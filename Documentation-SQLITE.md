# ⚡ Partie 2 : Tout savoir sur SQLite

## 1. Qu'est-ce que SQLite ?
**SQLite** est un système de gestion de base de données (SGBD) relationnel écrit en langage C qui présente une particularité unique : **l'intégralité de la base de données est stockée dans un seul et unique fichier local** (portant généralement l'extension `.db` ou `.sqlite`).

Créé en 2000, SQLite est aujourd'hui le moteur de base de données le plus déployé au monde : il est présent dans tous les smartphones (Android et iOS), les navigateurs web (Chrome, Firefox, Safari) et des millions d'applications.

---

## 2. Comment fonctionne SQLite ? (L'architecture sans serveur)
Contrairement aux bases de données classiques comme MySQL ou PostgreSQL qui fonctionnent selon un modèle **Client / Serveur** (un programme doit se connecter à un serveur distant en passant par le réseau), SQLite est **embarqué (*serverless*)** :

* **Zéro configuration :** Il n'y a aucun serveur à installer, démarrer ou administrer.
* **Accès direct au fichier :** Le programme (par exemple un script Python) lit et écrit directement dans le fichier `.db` situé sur le disque dur.
* **Natif en Python :** Le module `sqlite3` est inclus directement dans la bibliothèque standard de Python. Aucune installation externe (`pip install`) n'est nécessaire.

---

## 3. Avantages et limites de SQLite

| Avantages ✅ | Limites ⚠️ |
| :--- | :--- |
| **Ultra-léger :** La bibliothèque pèse moins de 1 Mo et ne consomme presque aucune ressource. | **Accès simultané limité :** Une seule écriture est possible à la fois sur le fichier (peu adapté aux sites web à très fort trafic). |
| **Portabilité totale :** Pour sauvegarder ou déplacer la base, il suffit de copier le fichier `.db`. | **Pas de gestion d'utilisateurs :** Il n'y a pas de système de comptes ou de droits d'accès (c'est le système de fichiers de l'ordinateur qui gère la sécurité). |
| **Fiabilité (ACID) :** Garantit que les données ne sont pas corrompues même en cas de coupure de courant ou de plantage. | **Volume de données :** Idéal jusqu'à quelques gigaoctets, mais moins performant que PostgreSQL pour des bases de plusieurs téraoctets. |

---

## 4. Les types de données dans SQLite
SQLite reste volontairement simple et utilise **5 types principaux** pour stocker les informations dans ses colonnes :

1. **`INTEGER`** : Les nombres entiers (ex. : `1`, `42`, `-10`). Idéal pour les identifiants (`id`).
2. **`TEXT`** : Les chaînes de caractères, textes, dates ou heures (ex. : `'Alice'`, `'2026-12-14'`).
3. **`REAL`** : Les nombres à virgule / décimaux (ex. : `19.99`, `3.14`).
4. **`BLOB`** : Les données binaires brutes (images, fichiers audio, etc.).
5. **`NULL`** : Représente une valeur absente ou inconnue.

---

## 5. Exemples de requêtes SQL avec SQLite
Voici les commandes essentielles pour manipuler une base de données SQLite :

### A. Créer une table
```sql
CREATE TABLE IF NOT EXISTS logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    utilisateur TEXT NOT NULL,
    date_connexion TEXT NOT NULL,
    heure_connexion TEXT NOT NULL
);
```

### B. Ajouter une donnée (`INSERT`)
```sql
INSERT INTO logs (utilisateur, date_connexion, heure_connexion)
VALUES ('Alice', '2026-12-14', '14:30:00');
```

### C. Lire des données (`SELECT`)
```sql
-- Afficher toutes les connexions enregistrées
SELECT * FROM logs;

-- Afficher uniquement les connexions d'Alice
SELECT utilisateur, date_connexion, heure_connexion 
FROM logs 
WHERE utilisateur = 'Alice';
```

### D. Modifier ou supprimer une donnée (`UPDATE` / `DELETE`)
```sql
-- Modifier le nom d'utilisateur sur la ligne n°1
UPDATE logs SET utilisateur = 'Bob' WHERE id = 1;

-- Supprimer la ligne n°1
DELETE FROM logs WHERE id = 1;
```
