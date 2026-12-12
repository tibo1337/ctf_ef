# Projet XTI107 – Base de données d'une plateforme CTF

**Module :** XTI107 – Bases de données 1 : Concepts de base (EFREI)
**Partie 1 :** Modèle Conceptuel de Données (MCD) – méthode MERISE
**Groupe :** _Nom Prénom 1_ – _Nom Prénom 2_ – _Nom Prénom 3_

---

## Sommaire

1. [Sujet choisi](#1-sujet-choisi)
2. [Outil et fichiers](#2-outil-et-fichiers)
3. [Le MCD](#3-le-mcd)
4. [Dictionnaire des données](#4-dictionnaire-des-données)
5. [Entités, associations et cardinalités](#5-entités-associations-et-cardinalités)
6. [Choix de modélisation](#6-choix-de-modélisation)
7. [Règles de gestion non exprimables dans le MCD](#7-règles-de-gestion-non-exprimables-dans-le-mcd)
8. [Justification de la 3FN](#8-justification-de-la-3fn)

---

## 1. Sujet choisi

Nous avons choisi le **sujet n°1 : CTF (Capture The Flag)**. Une association étudiante de cybersécurité veut une plateforme pour organiser des CTF toute l'année : des participants (joueurs ou organisateurs), des équipes, des événements, des épreuves classées par domaine, des soumissions de flags, des indices payants et un classement par événement.

## 2. Outil et fichiers

| Fichier | Contenu |
|---|---|
| `mcd/MCD_CTF.loo` | MCD réalisé avec **Looping** (outil de modélisation cité dans le syllabus) |
| `mcd/MCD_CTF.png` | Capture d'écran du MCD |
| `README.md` | Le présent rapport |
| `sujet/` | Énoncé du projet et introduction à Git |

## 3. Le MCD

![MCD de la plateforme CTF](mcd/MCD_CTF.png)

**Lecture rapide :**

- `PARTICIPANT` est spécialisé en `JOUEUR` et `ORGANISATEUR` (héritage de type **XT** : partition, exclusif et total).
- Les joueurs forment des `EQUIPE`s ; les organisateurs créent les `EVENEMENT`s et les `EPREUVE`s.
- Une `INSCRIPTION` représente la participation d'**une** équipe à **un** événement. Elle porte le score : soumissions, déblocages d'indices et disqualification s'y rattachent.

## 4. Dictionnaire des données

Les types indiqués préparent la partie 2 (MySQL).

| Entité / association | Attribut | Signification | Type prévu | Contrainte |
|---|---|---|---|---|
| PARTICIPANT | <u>id_participant</u> | Identifiant | INT | Identifiant |
| | pseudo | Pseudo affiché | VARCHAR(30) | Obligatoire, **unique** |
| | email | Adresse e-mail | VARCHAR(255) | Obligatoire, **unique** |
| | hash_mdp | Empreinte du mot de passe | CHAR(60) | Obligatoire, taille fixe (ex. bcrypt) |
| | date_inscription | Date d'inscription sur la plateforme | DATE | Obligatoire |
| | pays | Pays du participant | VARCHAR(60) | **Facultatif** |
| EQUIPE | <u>id_equipe</u> | Identifiant | INT | Identifiant |
| | nom_equipe | Nom de l'équipe | VARCHAR(50) | Obligatoire, **unique** |
| APPARTENIR | date_adhesion | Date à laquelle le joueur a rejoint l'équipe | DATE | Obligatoire |
| EVENEMENT | <u>id_evenement</u> | Identifiant | INT | Identifiant |
| | nom_evenement | Nom | VARCHAR(100) | Obligatoire |
| | description | Description | TEXT | Obligatoire |
| | date_heure_debut | Début | DATETIME | Obligatoire |
| | date_heure_fin | Fin | DATETIME | Obligatoire, > début |
| INSCRIPTION | <u>id_inscription</u> | Identifiant | INT | Identifiant ; couple (équipe, événement) unique |
| | date_inscription | Date d'inscription de l'équipe à l'événement | DATETIME | Obligatoire |
| DISQUALIFIER | date_disqualification | Date de la disqualification | DATETIME | Obligatoire |
| | motif | Motif (triche…) | VARCHAR(255) | Obligatoire |
| DOMAINE | <u>nom_domaine</u> | Web, Crypto, Reverse, Forensics, OSINT… | VARCHAR(50) | Identifiant |
| EPREUVE | <u>id_epreuve</u> | Identifiant | INT | Identifiant |
| | titre | Titre | VARCHAR(100) | Obligatoire |
| | enonce | Énoncé | TEXT | Obligatoire |
| | difficulte | Niveau | ENUM | ∈ {facile, moyen, difficile} |
| | points | Points rapportés | INT | > 0 |
| | hash_flag | Empreinte du flag | CHAR(64) | Obligatoire, taille fixe (ex. SHA-256) |
| INDICE | <u>id_indice</u> | Identifiant | INT | Identifiant |
| | texte | Contenu de l'indice | TEXT | Obligatoire |
| | cout | Coût en points | INT | ≥ 0 |
| DEBLOQUER | date_deblocage | Date de déblocage par l'équipe | DATETIME | Obligatoire |
| SOUMISSION | <u>id_soumission</u> | Identifiant | INT | Identifiant |
| | date_heure | Date et heure de la tentative | DATETIME | Obligatoire |
| | flag_propose | Flag saisi par le joueur | VARCHAR(255) | Obligatoire |
| | est_valide | Résultat (valide / invalide) | BOOLEAN | Obligatoire |

`JOUEUR` et `ORGANISATEUR` n'ont pas d'attribut propre : ils héritent de ceux de `PARTICIPANT`.

## 5. Entités, associations et cardinalités

| Association | Entité A (card.) | Entité B (card.) | Règle de gestion traduite |
|---|---|---|---|
| *Héritage XT* | PARTICIPANT | JOUEUR, ORGANISATEUR | Un participant est soit joueur, soit organisateur, jamais les deux, jamais aucun des deux. |
| APPARTENIR | JOUEUR (0,1) | EQUIPE (1,5) | Un joueur est dans au plus une équipe ; une équipe compte de 1 à 5 membres. |
| CAPITAINE | JOUEUR (0,1) | EQUIPE (1,1) | Une équipe est créée par un seul joueur, son capitaine. |
| CREER_EVENEMENT | ORGANISATEUR (0,N) | EVENEMENT (1,1) | Un événement est créé par un seul organisateur. |
| INSCRIRE | EQUIPE (0,N) | INSCRIPTION (1,1) | Une inscription concerne une seule équipe. |
| CONCERNER | EVENEMENT (0,N) | INSCRIPTION (1,1) | Une inscription concerne un seul événement. |
| DISQUALIFIER | ORGANISATEUR (0,N) | INSCRIPTION (0,1) | Une inscription peut être disqualifiée une fois, par un organisateur. |
| PROPOSER | EVENEMENT (1,N) | EPREUVE (1,1) | Un événement propose au moins une épreuve ; une épreuve appartient à un seul événement. |
| CREER_EPREUVE | ORGANISATEUR (0,N) | EPREUVE (1,1) | Une épreuve est créée par un seul organisateur. |
| RELEVER | DOMAINE (0,N) | EPREUVE (1,1) | Une épreuve relève d'un seul domaine. |
| POSSEDER | EPREUVE (0,N) | INDICE (1,1) | Une épreuve a de 0 à n indices ; un indice appartient à une épreuve. |
| DEBLOQUER | INSCRIPTION (0,N) | INDICE (0,N) | Une équipe (dans un événement) débloque des indices ; la date est conservée. |
| SOUMETTRE | JOUEUR (0,N) | SOUMISSION (1,1) | Une soumission est faite par un seul joueur, qui peut en faire plusieurs. |
| CIBLER | EPREUVE (0,N) | SOUMISSION (1,1) | Une soumission vise une seule épreuve, qui peut être tentée plusieurs fois. |
| AU_TITRE_DE | INSCRIPTION (0,N) | SOUMISSION (1,1) | Une soumission compte pour l'inscription de l'équipe du joueur à l'événement. |

## 6. Choix de modélisation

### 6.1 Un héritage plutôt qu'un attribut « rôle »

Le sujet impose qu'un participant ait **un seul** rôle, et que seuls les organisateurs créent des événements ou des épreuves et disqualifient, et que seuls les joueurs forment des équipes et soumettent des flags.

- Un simple attribut `role` dans `PARTICIPANT` ne permettrait pas de dire, dans le MCD, que `CREER_EVENEMENT` est réservé aux organisateurs : n'importe quel participant pourrait y être relié.
- Deux entités `JOUEUR` et `ORGANISATEUR` indépendantes dupliqueraient pseudo, e-mail et empreinte, et l'unicité du pseudo et de l'e-mail ne serait plus garantie entre les deux.

**Utiliser un héritage `PARTICIPANT → JOUEUR / ORGANISATEUR` de type XT permet** de garder les données communes une seule fois, de relier chaque association au bon rôle, et d'exprimer « un et un seul rôle » (X = exclusion, T = totalité).

### 6.2 Une entité INSCRIPTION plutôt qu'une association porteuse EQUIPE–EVENEMENT

L'inscription d'une équipe à un événement pourrait être une simple association avec `date_inscription`. Mais plusieurs faits dépendent de ce couple (équipe, événement) : la disqualification, les indices débloqués, les soumissions comptées et, au final, le score.

**Utiliser une entité plutôt qu'une association avec attributs permet** de relier ces faits à la participation elle-même, puisqu'en MERISE une association ne peut pas être reliée à une autre association. L'unicité du couple (équipe, événement) est conservée comme contrainte (section 7).

### 6.3 Une soumission rattachée à l'inscription, pas seulement au joueur

L'équipe d'une soumission pourrait sembler déductible : joueur → équipe actuelle. Mais un joueur peut **changer d'équipe** ; `APPARTENIR` ne garde que son équipe actuelle. On ne pourrait alors plus savoir pour quelle équipe il jouait au moment de la tentative.

**Relier `SOUMISSION` à `INSCRIPTION` plutôt que de déduire l'équipe depuis le joueur permet** de figer l'équipe et l'événement au moment de la tentative. Il ne s'agit donc pas d'une redondance mais d'un fait historique. Cela traduit aussi la règle « on ne soumet que pour un événement auquel son équipe est inscrite » : une soumission sans inscription est impossible.

### 6.4 Le déblocage d'indice rattaché à l'inscription

Le sujet dit que c'est **l'équipe** qui débloque un indice, et que le coût est retiré **de son score pour l'événement**. **Relier `DEBLOQUER` à `INSCRIPTION` plutôt qu'à `EQUIPE` permet** d'imposer que l'équipe soit inscrite, et de placer la pénalité directement dans le calcul du score de cette participation. La paire (inscription, indice) étant l'identifiant de l'association, une équipe ne peut débloquer un même indice qu'une fois.

### 6.5 La disqualification : association (0,1) porteuse plutôt qu'entité

Une participation est disqualifiée au plus une fois, par un organisateur, avec une date et un motif. **Utiliser une association `DISQUALIFIER` de cardinalité (0,1) côté inscription plutôt qu'une entité DISQUALIFICATION permet** de garder un modèle plus simple : il n'existe aucune donnée qui dépendrait d'une disqualification. L'équipe disparaît du classement par simple filtre sur les inscriptions disqualifiées. Les soumissions sont conservées, ce qui garde une trace de la triche.

### 6.6 Capitaine et appartenance : deux associations distinctes

Être capitaine et être membre sont deux faits différents. **Utiliser une association `CAPITAINE` (1,1) côté équipe plutôt qu'un attribut booléen `est_capitaine` dans `APPARTENIR` permet** de garantir qu'une équipe a **exactement un** capitaine. Avec un booléen, rien n'empêcherait zéro ou plusieurs capitaines. Le fait que le capitaine soit aussi membre de l'équipe est une contrainte (section 7).

### 6.7 Appartenance : association porteuse de la date

`date_adhesion` dépend du couple (joueur, équipe). **La porter par l'association `APPARTENIR` plutôt que par `JOUEUR` permet** de ne pas avoir de date sans équipe pour un joueur libre.

### 6.8 Domaine en entité, difficulté en attribut

- Les domaines sont une liste **ouverte** (on peut en ajouter) et le sujet les identifie par un nom unique. **Une entité `DOMAINE` plutôt qu'un attribut texte permet** d'éviter les variantes d'écriture (« Crypto », « Cryptographie ») et de lister les domaines même sans épreuve.
- La difficulté a une liste **fermée** de trois valeurs. **Un attribut à domaine contrôlé plutôt qu'une entité permet** d'éviter une jointure pour une liste qui ne bougera pas. Elle deviendra un `ENUM` en partie 2.

### 6.9 Score et classement : calculés, pas stockés

Le score est entièrement déductible : points des épreuves validées (comptées une fois) moins coûts des indices débloqués. **Le calculer par requête plutôt que le stocker permet** de respecter la 3FN : un attribut `score` dépendrait d'autres données et pourrait devenir incohérent. C'est le cas aussi pour le départage en cas d'égalité. L'instant où le score a été atteint est la date de la dernière soumission valide comptée ou du dernier déblocage, déjà présentes dans la base.

### 6.10 Résultat de la soumission conservé

`est_valide` pourrait se recalculer en comparant l'empreinte de `flag_propose` à `hash_flag`. Le sujet demande pourtant de conserver le résultat, et **le stocker plutôt que le recalculer permet** de garder le verdict rendu à l'instant de la tentative, même si un organisateur corrige le flag d'une épreuve par la suite.

### 6.11 Sécurité : empreintes de taille fixe

`hash_mdp` et `hash_flag` sont des chaînes de **taille fixe** (CHAR), comme demandé : une fonction de hachage produit toujours une empreinte de même longueur. Le mot de passe et le flag ne sont jamais stockés en clair. Seul `flag_propose` est en clair, car le sujet demande de conserver le flag proposé.

## 7. Règles de gestion non exprimables dans le MCD

Ces règles seront garanties en partie 2 (contraintes `UNIQUE` / `CHECK`, déclencheurs ou requêtes).

| # | Règle | Mise en œuvre prévue |
|---|---|---|
| R1 | `pseudo`, `email`, `nom_equipe` sont uniques | `UNIQUE` |
| R2 | Une équipe compte au plus 5 membres | Déclencheur avant ajout d'un membre |
| R3 | Le capitaine est membre de son équipe | Déclencheur / contrôle à la création |
| R4 | Le couple (équipe, événement) d'une inscription est unique | `UNIQUE (id_equipe, id_evenement)` |
| R5 | `date_heure_fin` > `date_heure_debut` | `CHECK` |
| R6 | Une soumission ne vise qu'une épreuve **du même événement** que l'inscription | Déclencheur |
| R7 | Le joueur qui soumet est membre de l'équipe de l'inscription | Déclencheur |
| R8 | Une soumission a lieu pendant l'événement | Déclencheur |
| R9 | Un indice débloqué appartient à une épreuve de l'événement de l'inscription | Déclencheur |
| R10 | Une épreuve n'est comptée qu'une fois par équipe | Requête de score (`DISTINCT` sur les épreuves validées) |
| R11 | Une équipe disqualifiée n'apparaît pas au classement | Requête de classement (filtre) |
| R12 | `points` > 0, `cout` ≥ 0, `difficulte` ∈ {facile, moyen, difficile} | `CHECK` / `ENUM` |

## 8. Justification de la 3FN

- **1FN** : chaque entité a un identifiant et tous les attributs sont **atomiques** et mono-valués. Il n'y a pas de liste de membres dans `EQUIPE` ni de liste d'indices dans `EPREUVE` : ces données multiples sont des associations ou des entités séparées.
- **2FN** : toutes les entités ont un identifiant à un seul attribut, la 2FN y est donc automatique. Pour les associations porteuses :
  - `DEBLOQUER` (N,N) a pour identifiant le couple (inscription, indice), et `date_deblocage` dépend de ce couple entier : une même équipe débloque des indices à des dates différentes, et un même indice est débloqué par des équipes différentes.
  - `APPARTENIR` et `DISQUALIFIER` ont une patte (0,1) : un joueur, ou une inscription, détermine à lui seul l'autre entité. Leurs attributs (`date_adhesion`, `date_disqualification`, `motif`) dépendent entièrement de ce côté, sans dépendance partielle.
- **3FN** : aucun attribut non-clé ne dépend d'un autre attribut non-clé.
  - `pays` est un simple attribut facultatif de `PARTICIPANT` : aucun autre attribut n'en dépend, il n'y a donc pas lieu d'en faire une entité.
  - Les informations de l'événement (dates, nom) ne sont pas recopiées dans `EPREUVE` ou `SOUMISSION` : on y accède par les associations.
  - Le domaine, le score et le classement ne sont pas stockés en double (voir 6.8 et 6.9).
  - Le lien `SOUMISSION → INSCRIPTION` n'est pas une dépendance transitive : l'équipe n'est pas déterminée par le joueur dans le temps (voir 6.3).
