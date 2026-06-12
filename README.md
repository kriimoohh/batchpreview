# local_batchpreview

Plugin local Moodle permettant de **prévisualiser et appliquer en lot** le renommage des salles **Collaborate** ou **BigBlueButton** d'une catégorie de cours (et de ses sous-catégories), avant de modifier la base de données.

- **Composant** : `local_batchpreview`
- **Version** : 1.1.1 (`2026021701`)
- **Moodle requis** : 4.1+ (`2022112800`)
- **Capacité requise** : `moodle/site:config` (administrateur du site)

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Architecture](#architecture)
- [Flux de données](#flux-de-données)
- [Format du nouveau nom](#format-du-nouveau-nom)
- [Sécurité](#sécurité)
- [Internationalisation](#internationalisation)
- [Structure des fichiers](#structure-des-fichiers)
- [Limitations connues](#limitations-connues)

## Fonctionnalités

- Sélection d'une catégorie de cours (recherche dans toute la hiérarchie : sous-catégories incluses via `course_categories.path`).
- Choix du système cible : **Collaborate** (`mdl_collaborate`) ou **BigBlueButton** (`mdl_bigbluebuttonbn`).
- Personnalisation du préfixe et du suffixe du nouveau nom de salle.
- Options d'affichage : inclure l'ID de catégorie et/ou le nom de catégorie dans le nouveau nom.
- Aperçu d'un tableau avec, pour chaque salle : nom actuel, nouveau nom (éditable), cours, catégorie.
- Édition manuelle du nouveau nom directement dans le tableau avant application.
- Génération automatique d'un script SQL (format MySQL) :
  - requête de **vérification** (`SELECT`),
  - requête de **mise à jour** (`UPDATE ... CONCAT(...)`).
- Boutons **Copier** et **Télécharger** le SQL généré (pour exécution manuelle par un DBA).
- Bouton **Appliquer les modifications** : applique directement les nouveaux noms (potentiellement édités) en base via AJAX, dans une transaction.

## Installation

1. Copier le dossier du plugin dans `<moodle>/local/batchpreview`.
2. Se connecter en tant qu'administrateur et lancer la mise à jour :
   ```bash
   php admin/cli/upgrade.php
   ```
3. Vider les caches si nécessaire :
   ```bash
   php admin/cli/purge_caches.php
   ```
4. Le plugin apparaît dans **Administration du site** sous le nom *Batch Preview* (lien `/local/batchpreview/index.php`), et dans la navigation globale pour les utilisateurs ayant la capacité `moodle/site:config`.

## Utilisation

1. Ouvrir **Administration du site → Batch Preview**.
2. Renseigner :
   - **Type de système** : `Collaborate` ou `BigBlueButton`.
   - **ID de catégorie** : identifiant de la catégorie Moodle (cours de cette catégorie et de ses sous-catégories seront ciblés).
   - **Préfixe personnalisé** (par défaut : *Salle de Travaux Dirigés*).
   - **Suffixe personnalisé** (par défaut : *SOCIO - P10L3S5*).
   - **Options d'affichage** : inclure l'ID de catégorie et/ou le nom de catégorie dans le nouveau nom.
3. Cliquer sur **Aperçu** → redirection vers `preview.php` avec ces paramètres en query string.
4. Sur la page d'aperçu :
   - Le tableau liste toutes les salles concernées avec leur nom actuel et le nouveau nom calculé (modifiable).
   - Le bloc SQL affiche le script de vérification + mise à jour correspondant.
   - **Copier le SQL** / **Télécharger le SQL** : pour exécution manuelle par un DBA après vérification.
   - **Appliquer les modifications** : envoie les noms (par défaut ceux générés, ou modifiés manuellement) à `apply.php` via AJAX pour une mise à jour directe en base, après confirmation.

## Architecture

### Points d'entrée

| Fichier | Rôle |
|---|---|
| `index.php` | Formulaire de sélection (catégorie, système, préfixe/suffixe, options), redirige vers `preview.php`. |
| `preview.php` | Calcule et affiche le tableau d'aperçu et le SQL généré. Contient les fonctions `get_preview_data()`, `get_system_table_info()` et `generate_sql_code()`. |
| `apply.php` | Endpoint AJAX (JSON) qui applique les nouveaux noms en base, dans une transaction Moodle. |
| `lib.php` | Intégration à la navigation (menu admin, navigation globale, paramètres de catégorie). |
| `settings.php` | Enregistre la page d'administration externe sous *Plugins locaux*. |

### Formulaire

- `classes/form/category_form.php` : formulaire Moodle (`moodleform`) — sélection du système, ID de catégorie, préfixe/suffixe, options d'affichage. Valide que la catégorie existe et que la table du système choisi est présente.

### Rendu (non utilisé par le flux actuel)

- `classes/output/preview_renderer.php` définit `preview_table` et `sql_generator` (classes `renderable`/`templatable`) avec leurs templates Mustache associés (`templates/preview_table.mustache`, `templates/sql_generator.mustache`).
- **Ces classes et templates ne sont actuellement pas invoqués** : `preview.php` génère le HTML directement via `html_writer` et `html_table`. Ce code de rendu constitue une base réutilisable / du code legacy, conservé mais non câblé dans le flux actif.

### Frontend

- `js/preview_direct.js` : script **JavaScript natif (sans jQuery)**, chargé par `preview.php` via `$PAGE->requires->js(...)`. Gère :
  - le clic sur **Appliquer les modifications** (collecte des inputs `.new-name-input` / `.current-name-input`, confirmation, requête AJAX vers `apply.php`),
  - **Copier le SQL** et **Télécharger le SQL**.
- `amd/src/preview.js` : module AMD (jQuery) historique, **non chargé actuellement** (l'appel `js_call_amd` est commenté dans `index.php`). Contient une logique similaire (copie/téléchargement SQL, application des modifications) — conservé comme legacy/alternative.

### Styles

- `styles/styles.css` : mise en forme du formulaire et de la page d'aperçu (titres, tableau, sections SQL, boutons).

## Flux de données

1. **Saisie** (`index.php` + `category_form.php`) : l'utilisateur choisit la catégorie, le système, le préfixe/suffixe et les options d'affichage. Validation côté serveur (existence de la catégorie, existence de la table du système).
2. **Redirection** vers `preview.php` avec ces valeurs en paramètres GET (catégorie validée par `PARAM_INT`, système via liste blanche `collaborate`/`bigbluebuttonbn`, préfixe/suffixe limités à 100 caractères).
3. **Recherche** (`get_preview_data()` dans `preview.php`) :
   - jointure entre la table du système (`{collaborate}` ou `{bigbluebuttonbn}`), `{course}` et `{course_categories}` ;
   - filtre sur `cat.path LIKE '%/<categoryid>/%'` OU `LIKE '%/<categoryid>'` OU `cat.id = <categoryid>` (catégorie ciblée + toute sa hiérarchie de sous-catégories).
4. **Calcul du nouveau nom** : concatenation de `prefix - nom du cours - suffix [- (Cat: id)] [- [nom catégorie]]`, séparés par ` - ` (parties vides filtrées).
5. **Affichage** : tableau HTML avec, pour chaque salle, un champ texte en lecture seule (nom actuel) et un champ texte éditable (nouveau nom).
6. **Génération SQL** (`generate_sql_code()`) : produit un script MySQL avec :
   - en-tête de commentaires (date, système, catégorie cible, avertissement de sauvegarde) ;
   - une requête `SELECT` de vérification ;
   - une requête `UPDATE ... INNER JOIN ... SET name = CONCAT(...)` utilisant la même condition de filtrage sur `course_categories.path`/`id`.
7. **Application directe (optionnelle)** (`apply.php`) :
   - reçoit en POST JSON `{ categoryid, system_type, changes: [{ room_id, new_name }, ...] }` ;
   - vérifie sesskey (CSRF), capacité admin, validité de la catégorie/système/table ;
   - pour chaque changement : valide `room_id` (entier positif), `new_name` (non vide, ≤ 255 caractères, dédupliqué), vérifie que la salle appartient bien à la catégorie ciblée (même condition de path) ;
   - applique `set_field()` dans une transaction Moodle, commit uniquement si aucune erreur ; sinon rollback complet.

## Format du nouveau nom

Le nouveau nom est construit en concatenant, avec ` - ` comme séparateur, les parties non vides suivantes :

```
<préfixe> - <nom complet du cours> [- <suffixe>] [- (Cat: <id catégorie>)] [- [<nom catégorie>]]
```

- Le préfixe et le nom du cours sont toujours inclus.
- Le suffixe est inclus s'il est non vide.
- `(Cat: <id>)` est ajouté si l'option *Inclure l'ID de catégorie* est cochée.
- `[<nom catégorie>]` est ajouté si l'option *Inclure le nom de catégorie* est cochée.

Le SQL généré utilise la fonction `CONCAT()` de MySQL pour reproduire exactement cette même logique côté base de données.

## Sécurité

- Toutes les pages exigent `require_login()` et la capacité `moodle/site:config`.
- `system_type` est validé via une liste blanche (`collaborate`, `bigbluebuttonbn`) sur `index.php`, `preview.php` et `apply.php`.
- `categoryid` est typé `PARAM_INT` ; préfixe/suffixe sont tronqués à 100 caractères et échappés (apostrophes doublées) avant insertion dans le SQL généré.
- `apply.php` :
  - protège contre le CSRF via `require_sesskey()` (le sesskey peut être transmis via l'en-tête `X-Sesskey` pour les requêtes AJAX JSON) ;
  - utilise une transaction Moodle (`start_delegated_transaction`) — *tout ou rien* : si une erreur survient sur un changement, la transaction entière est annulée ;
  - vérifie l'existence de la catégorie et de la table cible avant toute écriture ;
  - revalide pour chaque enregistrement qu'il appartient bien à la catégorie ciblée (anti-IDOR) ;
  - limite la longueur des nouveaux noms à 255 caractères et nettoie les entrées via `clean_param(..., PARAM_TEXT)`.
- Le SQL téléchargeable/copiable n'est **jamais exécuté automatiquement** : il est fourni pour exécution manuelle par un DBA après vérification (en plus de la voie d'application directe via `apply.php`).

## Internationalisation

Chaînes de langue dans :

- `lang/en/local_batchpreview.php` (anglais)
- `lang/fr/local_batchpreview.php` (français)

Toutes les chaînes affichées à l'utilisateur passent par `get_string()`. Certains libellés dans les templates Mustache (non utilisés actuellement) et le texte de confirmation côté JS restent en français en dur.

## Structure des fichiers

```
local_batchpreview/
├── amd/src/preview.js                  # Module AMD (jQuery), legacy / non chargé
├── apply.php                           # Endpoint AJAX d'application directe des changements
├── classes/
│   ├── form/category_form.php          # Formulaire de sélection
│   └── output/preview_renderer.php     # Classes de rendu Mustache (non utilisées actuellement)
├── js/preview_direct.js                # Script JS natif chargé par preview.php
├── lang/
│   ├── en/local_batchpreview.php
│   └── fr/local_batchpreview.php
├── styles/styles.css                   # Styles du formulaire et de la page d'aperçu
├── templates/
│   ├── preview_table.mustache          # Template du tableau (non utilisé actuellement)
│   └── sql_generator.mustache          # Template du générateur SQL (non utilisé actuellement)
├── index.php                           # Formulaire d'entrée
├── preview.php                         # Page d'aperçu + génération SQL
├── lib.php                             # Intégration navigation/admin
├── settings.php                        # Page d'administration
└── version.php                         # Métadonnées du plugin
```

## Limitations connues

- Seules deux tables sont supportées : `collaborate` et `bigbluebuttonbn` (toutes deux avec une colonne `name` et `course`).
- La recherche par hiérarchie de catégories dépend du champ `course_categories.path` (format Moodle standard `/1/5/12`).
- Les classes de rendu Mustache (`preview_renderer.php` et templates associés) sont présentes dans le code mais ne sont pas appelées par le flux actuel (`preview.php` utilise `html_writer`/`html_table` directement) — elles peuvent être considérées comme du code mort ou une base pour une future refonte du rendu.
- Le module AMD `amd/src/preview.js` n'est pas chargé (appel `js_call_amd` commenté dans `index.php`) ; c'est `js/preview_direct.js` qui gère l'interactivité de la page d'aperçu.
