# Saison Code - Python & SQL

Une app d'entraînement à Python et SQL pensée comme une saison classée de jeu compétitif : chaque mission validée rapporte de l'XP et fait monter en rang, de Recrue à Légende.

**Démo :** https://<ton-pseudo>.github.io/saison-code/

## Pourquoi cette app

J'apprends en pratiquant. Je voulais un outil qui m'oblige à écrire du code dès la première minute, qui vérifie mes réponses tout seul et qui m'aide à garder un rythme régulier malgré un emploi du temps chargé (stage, MBA, certifications).

## Fonctionnalités

- **24 missions** (12 Python, 12 SQL) réparties en trois paliers : Fondations, Intermédiaire, Avancé
- **Exécution dans le navigateur** : Python 3.12 et SQLite tournent localement grâce à Pyodide, sans serveur ni installation
- **Validation automatique** : tests Python (`assert`) et comparaison des résultats SQL avec la solution attendue
- **Données métier réalistes** : un jeu de données RH fictif (ressources, ETP, sites Paris/Porto, temps saisis) pour travailler des cas proches de la BI
- **Motivation** : XP, rangs, série de jours avec un joker par semaine, partie du jour d'environ 45 min et mode express de 10 min
- **Suivi du temps** : le temps de pratique est compté automatiquement et comparé à un objectif hebdomadaire
- **Plan de saison** : des phases de décembre à mai, avec des semaines allégées pendant les périodes de certification
- **Sauvegarde locale** : la progression est enregistrée dans le navigateur (localStorage)

## Contenu des missions

| Palier | Python | SQL |
|---|---|---|
| Fondations | Compréhensions de liste, dictionnaires, fonctions, tri avec `key` | `SELECT`, `WHERE`, `GROUP BY`, agrégats, `NULL` |
| Intermédiaire | `defaultdict`, exceptions, dataclass, pandas `groupby` | `JOIN`, `LEFT JOIN`, `HAVING`, `CASE WHEN` |
| Avancé | Générateurs, décorateurs, context managers, `pivot_table` | CTE, sous-requêtes, `ROW_NUMBER()`, `LAG()` |

## Stack technique

- HTML, CSS et JavaScript, dans un seul fichier, sans framework
- [Pyodide](https://pyodide.org) 0.26.4 : CPython compilé en WebAssembly
- SQLite via le module `sqlite3` de Python
- pandas, chargé à la demande pour les exercices qui en ont besoin

## Lancer le projet en local

```bash
git clone https://github.com/<ton-pseudo>/saison-code.git
cd saison-code
python -m http.server 8000
```

Puis ouvre http://localhost:8000. Une connexion Internet est nécessaire au premier chargement pour récupérer Pyodide.

## Ajouter une mission

Les missions sont définies dans le tableau `EX` du fichier `index.html`. Chaque mission a cette forme :

```js
{
  id: "p13",          // identifiant unique
  l: "py",            // "py" ou "sql"
  v: 2,               // palier : 1, 2 ou 3
  t: "Titre",
  c: "Le concept expliqué en deux phrases",
  task: "L'énoncé de la mission",
  start: "code de départ",
  test: "asserts Python",   // missions Python
  sol: "solution"           // pour SQL, sert aussi de référence pour la validation
}
```

## Limites

- La progression est propre à chaque navigateur : elle ne se synchronise pas entre appareils
- L'exécution du code nécessite Internet au premier chargement

## Pistes d'évolution

- Ajouter de nouvelles missions et un quatrième palier
- Exporter et importer sa progression en JSON
- Ajouter un éditeur avec coloration syntaxique (CodeMirror)

## Auteur

Cédric Boimin — Power BI Developer, étudiant en MBA Big Data & Intelligence Artificielle (MBA ESG Paris)

Les données utilisées dans l'app sont entièrement fictives.
