# BiblioTech — Médiathèque

Projet de base de données relationnelle consacré à la gestion d'une médiathèque : adhérents, ouvrages, catégories, prêts et retours.

## Sommaire

1. [Présentation du projet](#1-présentation-du-projet)
2. [Fonctionnalités](#2-fonctionnalités)
3. [Structure de la base de données](#3-structure-de-la-base-de-données)
4. [Structure du projet](#4-structure-du-projet)
5. [Installation et configuration](#5-installation-et-configuration)
6. [Requêtes SQL](#6-requêtes-sql)
7. [Contraintes et intégrité des données](#7-contraintes-et-intégrité-des-données)
8. [Tests manuels](#8-tests-manuels)
9. [Exemples d'utilisation](#9-exemples-dutilisation)
10. [Auteur](#10-auteur)

## 1. Présentation du projet

### Description

**BiblioTech** est un projet SQL de gestion d'une médiathèque. Il repose sur une base de données relationnelle nommée `mediatheque`, créée et alimentée par des scripts SQL. Le dépôt contient uniquement les scripts de base de données, un journal de tests manuels et un diagramme ERD au format PDF : aucune application web, aucun backend et aucune interface graphique ne sont fournis.

### Objectifs

- Modéliser les adhérents, les ouvrages, les catégories et les prêts.
- Mettre en place les relations entre tables et les règles d'intégrité référentielle.
- Fournir un jeu de données de démonstration cohérent.
- Proposer des requêtes d'exploitation : listes, jointures, filtres, tris, limites et agrégations.
- Documenter le comportement attendu des contraintes et les tests manuels associés.

### Technologies

| Technologie | Utilisation dans le projet |
|---|---|
| SQL | Langage de définition, de manipulation et d'interrogation des données. |
| MySQL / MariaDB | SGBD cible des scripts. Aucune version minimale n'est précisée dans le dépôt. |
| phpMyAdmin | Interface d'administration conseillée pour exécuter et importer les scripts. Non fournie dans le dépôt. |
| XAMPP | Environnement local conseillé (Apache + MySQL + phpMyAdmin). Non fourni ni configuré dans le dépôt. |

## 2. Fonctionnalités

La gestion est assurée au niveau de la base de données, par des requêtes SQL. Il n'existe pas de scripts CRUD applicatifs, de vues, de triggers ni de procédures stockées dans le projet.

| Domaine | Fonctionnalités couvertes |
|---|---|
| Adhérents | Enregistrement d'un identifiant, d'un nom, d'un prénom et d'un email unique. |
| Ouvrages | Enregistrement d'un identifiant, d'un titre, d'un auteur et d'une date de publication. |
| Catégories | Enregistrement de catégories et association de plusieurs catégories à un ouvrage via la table pivot `ouvrage_categories`. |
| Prêts et retours | Association d'un adhérent et d'un ouvrage avec une date d'emprunt, une date de retour prévue et une date de retour effective facultative. Une date de retour effective `NULL` correspond à un prêt non retourné. |
| Relations | Intégrité référentielle entre les prêts et leurs adhérents/ouvrages, et entre les associations et leurs ouvrages/catégories. |

**Périmètre actuel :** le schéma ne prévoit pas de colonne ISBN, de gestion des exemplaires ou du stock, de statut de prêt, de montant d'amende ni de contrainte `CHECK`. Les identifiants ne sont pas auto-incrémentés : ils doivent être fournis explicitement, comme dans `data.sql`.

## 3. Structure de la base de données

La base de données porte le nom **`mediatheque`** et contient cinq tables.

| Table | Rôle | Colonnes | Clé primaire |
|---|---|---|---|
| `adherents` | Conserver les informations des adhérents. | `id_adherent`, `nom`, `prenom`, `email` (`UNIQUE`) | `id_adherent` |
| `ouvrages` | Conserver les informations descriptives des ouvrages. | `id_ouvrage`, `titre`, `auteur`, `date_publication` | `id_ouvrage` |
| `categories` | Répertorier les catégories d'ouvrages. | `id_categorie`, `nom` | `id_categorie` |
| `prets` | Enregistrer chaque prêt d'un ouvrage par un adhérent et son retour éventuel. | `id_pret`, `date_emprunt`, `date_retour_prevue`, `date_retour_effective` (nullable), `id_adherent`, `id_ouvrage` | `id_pret` |
| `ouvrage_categories` | Table pivot assurant la relation plusieurs-à-plusieurs entre ouvrages et catégories. | `id_ouvrage`, `id_categorie` | `(id_ouvrage, id_categorie)` |

### Relations et clés étrangères

| Clé étrangère | Table source | Table cible | Nullabilité | Action `ON DELETE` |
|---|---|---|---|---|
| `id_adherent` | `prets` | `adherents` | `NOT NULL` | `RESTRICT` |
| `id_ouvrage` | `prets` | `ouvrages` | `NOT NULL` | `RESTRICT` |
| `id_ouvrage` | `ouvrage_categories` | `ouvrages` | `NOT NULL` | `CASCADE` |
| `id_categorie` | `ouvrage_categories` | `categories` | `NOT NULL` | `CASCADE` |

- Un adhérent peut avoir zéro ou plusieurs prêts ; chaque prêt concerne exactement un adhérent.
- Un ouvrage peut être référencé par zéro ou plusieurs prêts ; chaque prêt concerne exactement un ouvrage.
- Un ouvrage peut être associé à plusieurs catégories et une catégorie peut regrouper plusieurs ouvrages, via la clé primaire composite `(id_ouvrage, id_categorie)` qui empêche les doublons d'association.
- Aucune clause `ON UPDATE` n'est définie dans le schéma.

### Diagramme relationnel

```mermaid
erDiagram
    ADHERENTS ||--o{ PRETS : "effectue"
    OUVRAGES ||--o{ PRETS : "concerne"
    OUVRAGES ||--o{ OUVRAGE_CATEGORIES : "possede"
    CATEGORIES ||--o{ OUVRAGE_CATEGORIES : "regroupe"

    ADHERENTS {
        int id_adherent PK
        varchar nom
        varchar prenom
        varchar email UK
    }

    OUVRAGES {
        int id_ouvrage PK
        varchar titre
        varchar auteur
        date date_publication
    }

    CATEGORIES {
        int id_categorie PK
        varchar nom
    }

    PRETS {
        int id_pret PK
        date date_emprunt
        date date_retour_prevue
        date date_retour_effective
        int id_adherent FK
        int id_ouvrage FK
    }

    OUVRAGE_CATEGORIES {
        int id_ouvrage PK, FK
        int id_categorie PK, FK
    }
```

## 4. Structure du projet

Le dépôt ne contient aucun sous-dossier.

```text
BiblioTech/
├── diagrame de ERD.pdf
├── data.sql
├── queries.sql
├── README.md
├── schema.sql
└── tests-manual.md
```

| Fichier | Rôle |
|---|---|
| `schema.sql` | Crée la base `mediatheque` et les cinq tables avec leurs clés et clés étrangères. Contient aussi deux blocs de test : une requête de sélection d'un adhérent ayant un prêt (`TEST 1`) et un `ALTER TABLE` définissant `DEFAULT NULL` sur `prets.date_retour_effective` (`TEST 2`). À exécuter en premier. |
| `data.sql` | Sélectionne la base `mediatheque`, insère les catégories, les ouvrages, les adhérents, les associations ouvrage-catégorie et les prêts, puis exécute des requêtes de contrôle (retards, retours effectués, données orphelines). À exécuter après `schema.sql`. |
| `queries.sql` | Regroupe onze requêtes d'interrogation et d'analyse documentées par des commentaires : listes, jointures, filtres, tri, limitation, comptages et regroupements. |
| `tests-manual.md` | Journal de cinq tests manuels : unicité, suppression avec prêt, valeur par défaut, contrainte `CHECK` et insertion invalide. |
| `diagrame de ERD.pdf` | Diagramme ERD fourni au format PDF. |
| `README.md` | Documentation du projet (le présent fichier). |

## 5. Installation et configuration

> **Ordre d'exécution impératif :** exécuter `schema.sql` en premier, puis `data.sql`. Le script `data.sql` commence par `USE mediatheque;` et insère des données dans les tables créées par `schema.sql`.

### 5.1 Démarrer XAMPP et accéder à phpMyAdmin

XAMPP et phpMyAdmin ne sont pas inclus dans le dépôt ; ils constituent l'environnement local le plus simple pour exécuter les scripts sous Windows.

1. Ouvrir **XAMPP Control Panel**.
2. Cliquer sur **Start** pour **Apache**, puis sur **Start** pour **MySQL**.
3. Vérifier que les deux modules sont démarrés sans erreur.
4. Ouvrir un navigateur et accéder à [http://localhost/phpmyadmin](http://localhost/phpmyadmin).
5. Se connecter avec le compte MySQL configuré dans l'installation XAMPP.

### 5.2 Créer la base et exécuter `schema.sql`

Le script `schema.sql` contient lui-même `CREATE DATABASE mediatheque;` et `USE mediatheque;`. Pour une installation neuve, il ne faut donc pas créer la base manuellement au préalable.

1. Dans phpMyAdmin, ouvrir l'onglet **SQL**.
2. Copier le contenu complet de `schema.sql` dans la zone de saisie.
3. **Point d'attention :** dans le fichier fourni, la requête `SELECT` du `TEST 1` (`... LIMIT 1`) ne se termine pas par un point-virgule avant le `ALTER TABLE` du `TEST 2`. Pour éviter une erreur de syntaxe lors d'une exécution groupée, ajouter `;` après `LIMIT 1` **dans la copie collée dans phpMyAdmin** (sans modifier le fichier du projet), ou exécuter séparément le bloc de création puis les deux tests en terminant chaque requête par `;`.
4. Cliquer sur **Exécuter**.
5. Vérifier que la base `mediatheque` et les cinq tables apparaissent dans le panneau de gauche : `adherents`, `categories`, `ouvrages`, `ouvrage_categories`, `prets`.

L'onglet **Importer** de phpMyAdmin peut également être utilisé avec le fichier `schema.sql`, à condition de tenir compte du même point-virgule manquant dans une copie du script.

### 5.3 Importer les données avec `data.sql`

1. Sélectionner la base **`mediatheque`** dans le panneau de gauche de phpMyAdmin.
2. Ouvrir l'onglet **Importer**, choisir le fichier `data.sql`, puis cliquer sur **Exécuter** (ou coller le contenu de `data.sql` dans l'onglet **SQL**).
3. Pour visualiser les résultats des requêtes de contrôle situées en fin de script, exécuter ces `SELECT` dans l'onglet **SQL**.

Contenu inséré par `data.sql` :

| Table | Nombre de lignes |
|---|---|
| `categories` | 3 |
| `ouvrages` | 20 |
| `adherents` | 10 |
| `ouvrage_categories` | 15 |
| `prets` | 15 |

### 5.4 Points d'attention pour l'exécution

- **Base déjà existante :** `CREATE DATABASE mediatheque;` échoue si la base existe déjà. Pour une installation neuve, sauvegarder puis supprimer l'ancienne base avant de recommencer.
- **Rejeu de `data.sql` :** réexécuter le script sur une base déjà alimentée provoque des erreurs de doublons de clés primaires. Repartir d'une base vide.
- **`queries.sql` :** les onze requêtes du fichier ne comportent pas de point-virgule final. Copier une requête à la fois dans phpMyAdmin en ajoutant `;` à la fin, ou l'exécuter seule.
- **Scripts de contrôle :** les `SELECT` de contrôle de `schema.sql` et `data.sql` ne modifient pas les données ; ils servent uniquement à l'observation.

## 6. Requêtes SQL

Le fichier `queries.sql` contient onze requêtes, chacune précédée d'un commentaire décrivant le besoin.

| # | Objectif | Tables et jointures | Clauses utilisées |
|---|---|---|---|
| 1 | Afficher tous les ouvrages | `ouvrages` | `SELECT` |
| 2 | Afficher tous les adhérents | `adherents` | `SELECT` |
| 3 | Liste des prêts détaillés (nom, prénom, titre) | `prets` `INNER JOIN` `adherents`, `INNER JOIN` `ouvrages` | `SELECT`, `INNER JOIN` |
| 4 | Afficher les prêts en cours | `prets` | `SELECT`, `WHERE ... IS NULL` |
| 5 | Afficher les prêts retournés en retard | `prets` | `SELECT`, `WHERE` avec comparaison `>` |
| 6 | Afficher les ouvrages jamais empruntés | `ouvrages` `LEFT JOIN` `prets` | `SELECT`, `LEFT JOIN`, `WHERE ... IS NULL` |
| 7 | Nombre de prêts par adhérent | `prets` `INNER JOIN` `adherents` | `SELECT`, `INNER JOIN`, `COUNT(*)`, `GROUP BY` |
| 8 | Afficher les ouvrages avec leurs catégories | `ouvrages`, `ouvrage_categories`, `categories` (`INNER JOIN`) | `SELECT`, `INNER JOIN` |
| 9 | Lister cinq ouvrages d'identifiant supérieur à 5, triés par titre | `ouvrages` | `SELECT`, `WHERE`, `ORDER BY`, `LIMIT` |
| 10 | Adhérents ayant plus d'un prêt | `prets` | `SELECT`, `COUNT(*)`, `GROUP BY`, `HAVING` |
| 11 | Ouvrages ayant plus d'un prêt | `ouvrages` `INNER JOIN` `prets` | `SELECT`, `INNER JOIN`, `COUNT`, `GROUP BY`, `HAVING` |

### Clauses utilisées

- **`SELECT`** : choisit les colonnes affichées ; `SELECT *` retourne toutes les colonnes de la table concernée.
- **`WHERE`** : filtre les lignes, par exemple avec `IS NULL`, une comparaison `>` ou une condition sur `id_ouvrage`.
- **`INNER JOIN ... ON`** : ne conserve que les lignes ayant une correspondance dans les deux tables. Utilisé pour les prêts détaillés, les comptages par adhérent et les associations ouvrage-catégorie.
- **`LEFT JOIN ... WHERE ... IS NULL`** : conserve toutes les lignes de la table de gauche et permet de détecter les lignes sans correspondance. Utilisé pour les ouvrages jamais empruntés et pour les contrôles de données orphelines dans `data.sql`.
- **`ORDER BY ... ASC`** : trie les résultats par ordre croissant (requête 9).
- **`LIMIT 5`** : limite le résultat à cinq lignes (requête 9). Aucune pagination (`OFFSET`) n'est utilisée.
- **`COUNT(*)` / `COUNT(colonne)`** : compte les lignes ou les valeurs non nulles d'une colonne (requêtes 7, 10 et 11).
- **`GROUP BY`** : regroupe les lignes pour les calculs d'agrégats par adhérent ou par ouvrage.
- **`HAVING`** : filtre les groupes après agrégation, ici pour ne conserver que les groupes dont le nombre de prêts est supérieur à 1 (requêtes 10 et 11).

**Précisions sur les résultats :**

- La requête 4 considère un prêt comme « en cours » lorsque `date_retour_effective` est `NULL`.
- La requête 5 compare uniquement les prêts déjà retournés dont la date de retour effective est postérieure à la date de retour prévue ; elle ne détecte pas un prêt en cours dont la date prévue est dépassée.
- Avec les données fournies, les prêts référencent les ouvrages 1 à 15 : la requête 6 cible donc les ouvrages 16 à 20, et la requête 11 ne renvoie aucun ouvrage puisqu'aucun ouvrage n'a plus d'un prêt.

## 7. Contraintes et intégrité des données

### Clés primaires

- `adherents.id_adherent`
- `ouvrages.id_ouvrage`
- `categories.id_categorie`
- `prets.id_pret`
- `ouvrage_categories(id_ouvrage, id_categorie)` (clé primaire composite)

### Unicité

- **`adherents.email`** est la seule colonne déclarée `UNIQUE` dans `schema.sql`.
- Le projet ne comporte pas de colonne `isbn` et aucune autre colonne (titre, nom de catégorie, etc.) n'est soumise à une contrainte `UNIQUE`.

### Clés étrangères et actions de suppression

- `prets.id_adherent` → `adherents.id_adherent` avec `ON DELETE RESTRICT` : la suppression d'un adhérent possédant au moins un prêt est refusée.
- `prets.id_ouvrage` → `ouvrages.id_ouvrage` avec `ON DELETE RESTRICT` : la suppression d'un ouvrage référencé par au moins un prêt est refusée.
- `ouvrage_categories.id_ouvrage` → `ouvrages.id_ouvrage` avec `ON DELETE CASCADE` : la suppression d'un ouvrage supprime automatiquement ses associations dans `ouvrage_categories` si aucune autre contrainte ne l'empêche.
- `ouvrage_categories.id_categorie` → `categories.id_categorie` avec `ON DELETE CASCADE` : la suppression d'une catégorie supprime automatiquement ses associations dans `ouvrage_categories`.

### Colonnes obligatoires et facultatives

- `adherents` : `nom` et `prenom` sont `NOT NULL` ; `email` est facultatif (nullable) mais unique s'il est renseigné.
- `ouvrages` : `titre`, `auteur` et `date_publication` sont `NOT NULL`.
- `categories` : `nom` est `NOT NULL`.
- `prets` : `date_emprunt`, `date_retour_prevue`, `id_adherent` et `id_ouvrage` sont `NOT NULL` ; `date_retour_effective` est nullable.
- `ouvrage_categories` : `id_ouvrage` et `id_categorie` sont `NOT NULL`.

### Valeurs par défaut, `CHECK` et automatismes

- **`DEFAULT` :** une seule valeur par défaut est définie explicitement, à la dernière ligne de `schema.sql` : `ALTER TABLE prets MODIFY date_retour_effective DATE DEFAULT NULL;`. Aucune autre clause `DEFAULT` n'est présente.
- **`CHECK` :** aucune contrainte `CHECK` n'est définie dans `schema.sql`.
- **`AUTO_INCREMENT` :** aucune colonne n'est auto-incrémentée ; les identifiants sont fournis dans les `INSERT`.
- **Index :** aucun index explicite (`CREATE INDEX`) n'est défini dans le schéma.

## 8. Tests manuels

### 8.1 Journal des tests (`tests-manual.md`)

| Test | Objectif | Résultat attendu | Résultat obtenu (journal) | Statut (journal) |
|---|---|---|---|---|
| 1 | Unicité de l'ISBN et de l'email | Les valeurs dupliquées sont refusées | « Les deux colonnes possèdent une contrainte `UNIQUE` (`Non_unique = 0`) » | Réussi |
| 2 | Suppression d'un adhérent possédant un prêt | La suppression est refusée par `ON DELETE RESTRICT` | À compléter après exécution | À tester |
| 3 | Valeur par défaut de `date_retour_effective` | `NULL` est attribué automatiquement si aucune date n'est fournie | À compléter après exécution | À tester |
| 4 | Contrainte `CHECK` sur les dates de prêt | L'insertion d'une date de retour prévue antérieure à la date d'emprunt est refusée | À compléter après exécution | À tester |
| 5 | Insertion d'un email déjà utilisé | L'insertion est refusée par la contrainte `UNIQUE` | À compléter avec le message d'erreur exact | À tester |

### 8.2 Contrôles présents dans les scripts

| Fichier | Contrôle | Objet |
|---|---|---|
| `schema.sql` | `TEST 1` : `SELECT` avec `INNER JOIN` entre `adherents` et `prets`, puis `LIMIT 1` | Sélectionner un adhérent ayant au moins un prêt, en préparation du test de suppression. Aucune suppression n'est exécutée. |
| `schema.sql` | `TEST 2` : `ALTER TABLE prets MODIFY date_retour_effective DATE DEFAULT NULL;` | Définir explicitement la valeur par défaut `NULL` de `date_retour_effective`. |
| `data.sql` | `SELECT * FROM prets WHERE date_retour_effective > date_retour_prevue;` | Repérer les retours effectués après la date de retour prévue. |
| `data.sql` | `SELECT * FROM prets WHERE date_retour_effective IS NOT NULL;` | Afficher les prêts déjà retournés. |
| `data.sql` | Quatre requêtes `LEFT JOIN ... WHERE ... IS NULL` | Vérifier l'absence de données orphelines dans `prets` (adhérents et ouvrages) et dans `ouvrage_categories` (catégories et ouvrages). |

### 8.3 État de validation

- **Test 1 :** le journal le déclare réussi et mentionne `Non_unique = 0`. Toutefois, `schema.sql` ne contient aucune colonne ISBN : seule l'unicité de `adherents.email` est réellement définie. La partie « ISBN » du test ne peut donc pas être vérifiée avec le schéma actuel. Aucune sortie SQL brute d'exécution n'est archivée dans le dépôt.
- **Tests 2 à 5 :** ils sont documentés mais leur statut est **À tester** ; aucun résultat d'exécution n'est fourni.
- **Test 4 :** aucune contrainte `CHECK` n'existe dans `schema.sql`. Ce test ne peut pas être validé sans ajouter au préalable une contrainte correspondante dans le schéma.
- **Test 3 :** la valeur par défaut `DEFAULT NULL` est mise en place par le `ALTER TABLE` du `TEST 2` en fin de `schema.sql`, mais le test n'est pas déclaré exécuté.
- **Contrôles de `data.sql` :** ils sont fournis sous forme de requêtes de contrôle et ne constituent pas des tests automatisés ; aucun résultat d'exécution n'est archivé. Pour les quatre recherches de données orphelines, le résultat attendu est aucune ligne.

## 9. Exemples d'utilisation

Les requêtes ci-dessous sont extraites de `queries.sql` (un point-virgule final a été ajouté pour la lisibilité). Se placer dans la base avec `USE mediatheque;` avant de les exécuter.

**Prêts en cours (non retournés) :**

```sql
SELECT * FROM prets WHERE date_retour_effective IS NULL;
```

**Détail des prêts (adhérent et ouvrage) :**

```sql
SELECT adherents.nom, adherents.prenom, ouvrages.titre
FROM prets
INNER JOIN adherents ON prets.id_adherent = adherents.id_adherent
INNER JOIN ouvrages ON prets.id_ouvrage = ouvrages.id_ouvrage;
```

**Ouvrages jamais empruntés :**

```sql
SELECT ouvrages.id_ouvrage, ouvrages.titre
FROM ouvrages
LEFT JOIN prets ON ouvrages.id_ouvrage = prets.id_ouvrage
WHERE prets.id_ouvrage IS NULL;
```

**Cinq ouvrages d'identifiant supérieur à 5, triés par titre :**

```sql
SELECT * FROM ouvrages WHERE id_ouvrage > 5 ORDER BY titre ASC LIMIT 5;
```

**Adhérents ayant plus d'un prêt :**

```sql
SELECT id_adherent, COUNT(*) AS nombre_prets
FROM prets
GROUP BY id_adherent
HAVING COUNT(*) > 1;
```

## 10. Auteur

- **Yassine Aouaj** — auteur du projet, d'après l'historique Git du dépôt.
- Dépôt GitHub : [aouajyassine-ship-it/BiblioTech](https://github.com/aouajyassine-ship-it/BiblioTech)
