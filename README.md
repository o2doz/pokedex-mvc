# TP : Pokédex en PHP — Version MVC

## Contexte

Vous avez réalisé un Pokédex en PHP procédural (projet `pokedex/`). Ce TP consiste à **réorganiser le même projet** selon le patron d'architecture **MVC** (Modèle - Vue - Contrôleur) en utilisant des [classes PHP](https://www.php.net/manual/fr/language.oop5.basic.php).

Le résultat final est **fonctionnellement identique** : même API, même affichage, même PicoCSS. Ce qui change, c'est **l'organisation du code**.

## Rappel : qu'est-ce que le MVC ?

Le MVC sépare le code en trois responsabilités :

| Couche | Rôle | Dans notre projet |
|--------|------|-------------------|
| **Modèle** | Accès aux données (appels API, filtrage) | `models/PokemonModel.php` |
| **Vue** | Affichage HTML uniquement | `views/` |
| **Contrôleur** | Logique de la page (lire `$_GET`, appeler le modèle, choisir la vue) | `controllers/PokemonController.php` |

Un fichier supplémentaire, `index.php`, sert de **point d'entrée unique** (front controller) : toutes les URLs passent par lui, et il redirige vers la bonne méthode du contrôleur.

## Structure attendue

```
pokedex_mvc/
├── index.php                        -- Point d'entrée (routeur)
├── models/
│   └── PokemonModel.php             -- Classe modèle
├── controllers/
│   └── PokemonController.php        -- Classe contrôleur
└── views/
    ├── layout/
    │   ├── header.php                -- En-tête HTML commun
    │   └── footer.php                -- Pied de page HTML commun
    └── pokemon/
        ├── list.php                  -- Vue liste + recherche
        ├── detail.php                -- Vue fiche détaillée
        └── compare.php              -- Vue comparaison
```

Commencer par créer cette arborescence de dossiers.

## Étapes de réalisation

### Étape 1 : Le point d'entrée (`index.php`)

Dans la version procédurale, chaque page était un fichier séparé (`index.php`, `detail.php`, `compare.php`). En MVC, **un seul fichier** reçoit toutes les requêtes.

1. Inclure les fichiers du modèle et du contrôleur avec [`require_once`](https://www.php.net/manual/fr/function.require-once.php)
2. Créer une instance de `PokemonModel` avec le mot-clé [`new`](https://www.php.net/manual/fr/language.oop5.basic.php#language.oop5.basic.new)
3. Créer une instance de `PokemonController` en lui passant le modèle en paramètre du [constructeur](https://www.php.net/manual/fr/language.oop5.decon.php#language.oop5.decon.constructor)
4. Lire le paramètre `page` dans `$_GET` (valeur par défaut : `list`)
5. Utiliser un [`switch`](https://www.php.net/manual/fr/control-structures.switch.php) pour appeler la bonne méthode du contrôleur selon la valeur de `page` :
   - `list` (défaut) : appeler la méthode `list()`
   - `detail` : appeler la méthode `detail()`
   - `compare` : appeler la méthode `compare()`

Les URLs deviennent donc :
- Liste : `index.php?page=list`
- Détail : `index.php?page=detail&id=25`
- Comparaison : `index.php?page=compare&id1=25&id2=6`

### Étape 2 : Le modèle (`models/PokemonModel.php`)

Le modèle reprend la logique qui était dans `functions.php` de la version procédurale, mais organisée dans une [classe](https://www.php.net/manual/fr/language.oop5.basic.php).

Créer une classe `PokemonModel` avec :

#### 2.1 — Propriété privée `$apiBase`

Déclarer une [propriété](https://www.php.net/manual/fr/language.oop5.properties.php) `private` de type `string` contenant l'URL de base de l'API : `https://tyradex.app/api/v1`. La [visibilité `private`](https://www.php.net/manual/fr/language.oop5.visibility.php) empêche l'accès depuis l'extérieur de la classe.

#### 2.2 — Méthode privée `appelApi`

C'est l'équivalent de la fonction `appeler_api` de la version procédurale. La logique cURL est identique.

La différence : c'est maintenant une [méthode](https://www.php.net/manual/fr/language.oop5.basic.php#language.oop5.basic.class) `private` de la classe. Les autres méthodes y accèdent via [`$this->appelApi()`](https://www.php.net/manual/fr/language.oop5.basic.php#language.oop5.basic.properties-methods).

#### 2.3 — Méthode publique `getTous`

Équivalent de `recuperer_tous_les_pokemon()`. Appelle `$this->appelApi()` avec `$this->apiBase . '/pokemon'` et filtre les résultats. Le mot-clé [`$this`](https://www.php.net/manual/fr/language.oop5.basic.php#language.oop5.basic.properties-methods) permet d'accéder aux propriétés et méthodes de l'instance courante.

#### 2.4 — Méthode publique `getParId`

Équivalent de `recuperer_pokemon()`. Prend un identifiant et retourne le résultat de l'appel API.

#### 2.5 — Méthode publique `rechercher`

Équivalent de `rechercher_pokemon()`. Même logique de filtrage avec `array_filter`, `mb_strtolower`, `str_contains` et le mot-clé `use`.

### Étape 3 : Le contrôleur (`controllers/PokemonController.php`)

Le contrôleur contient la logique qui était **en haut de chaque fichier PHP** dans la version procédurale (lecture de `$_GET`, appels au modèle, choix de la vue).

Créer une classe `PokemonController` avec :

#### 3.1 — Propriété et constructeur

Déclarer une propriété `private` de type `PokemonModel` pour stocker le modèle. Créer un [`__construct`](https://www.php.net/manual/fr/language.oop5.decon.php#language.oop5.decon.constructor) qui reçoit le modèle en paramètre et le stocke dans `$this->model`.

#### 3.2 — Méthode privée `afficherVue`

Cette méthode prend en paramètre le chemin de la vue (ex : `pokemon/list`) et un tableau associatif de données.

Elle utilise [`extract()`](https://www.php.net/manual/fr/function.extract.php) pour transformer les clés du tableau en variables locales (ex : `['titre_page' => 'Accueil']` crée `$titre_page`). Ces variables seront ensuite disponibles dans les fichiers de vue inclus.

Ensuite, elle inclut dans l'ordre :
1. `views/layout/header.php`
2. `views/{chemin_de_la_vue}.php`
3. `views/layout/footer.php`

#### 3.3 — Méthode publique `list`

Reprend la logique du début de `index.php` procédural :
1. Lire `$_GET['q']`
2. Appeler `$this->model->getTous()`
3. Filtrer si recherche avec `$this->model->rechercher()`
4. Appeler `$this->afficherVue('pokemon/list', [...])` en passant les variables nécessaires à la vue

#### 3.4 — Méthode publique `detail`

Reprend la logique de `detail.php` procédural :
1. Lire `$_GET['id']`, rediriger si absent
2. Appeler `$this->model->getParId($id)`
3. Appeler `$this->afficherVue('pokemon/detail', [...])` avec le Pokémon (ou `null` s'il n'existe pas)

#### 3.5 — Méthode publique `compare`

Reprend la logique de `compare.php` procédural :
1. Lire `$_GET['id1']` et `$_GET['id2']`
2. Appeler `$this->model->getParId()` pour chacun (si fourni)
3. Appeler `$this->afficherVue('pokemon/compare', [...])` avec les deux Pokémon

### Étape 4 : Le layout (`views/layout/`)

Le `header.php` et `footer.php` sont quasi identiques à la version procédurale. La seule différence : **les liens de navigation** pointent désormais vers `index.php?page=list` et `index.php?page=compare` au lieu de `index.php` et `compare.php`.

### Étape 5 : Les vues

Les vues contiennent **uniquement du HTML et de l'affichage PHP** (`<?= ?>`, `foreach`, `if`). Elles n'accèdent jamais à `$_GET` et n'appellent jamais le modèle directement.

Les variables sont disponibles grâce à l'appel `extract()` fait par le contrôleur avant l'inclusion.

#### 5.1 — `views/pokemon/list.php`

Reprendre le HTML de `index.php` procédural (tout ce qui est sous `require_once 'header.php'`). Adaptations :
- Le formulaire de recherche doit inclure un champ caché `<input type="hidden" name="page" value="list">` pour conserver le routage
- Les liens vers les fiches deviennent `index.php?page=detail&id=...`
- Le code d'affichage des types, qui était dans la fonction `afficher_types()`, est maintenant écrit directement dans la vue avec un `foreach` (les vues ne devraient pas appeler de fonctions globales dans un vrai MVC)

#### 5.2 — `views/pokemon/detail.php`

Reprendre le HTML de `detail.php` procédural. Adaptations :
- Le lien retour pointe vers `index.php?page=list`
- Les liens d'évolution pointent vers `index.php?page=detail&id=...`
- Les barres de statistiques sont écrites directement dans la vue avec un `foreach` sur un tableau associatif des stats, en utilisant la balise `<progress>`
- L'affichage des types est fait en boucle dans la vue

#### 5.3 — `views/pokemon/compare.php`

Reprendre le HTML de `compare.php` procédural. Adaptations :
- Le formulaire inclut un champ caché `<input type="hidden" name="page" value="compare">`
- Les liens vers les fiches deviennent `index.php?page=detail&id=...`
- L'affichage des types est fait en boucle dans la vue

### Correspondance procédural / MVC

| Version procédurale | Version MVC | Rôle |
|---------------------|-------------|------|
| `functions.php` (fonctions cURL, filtrage) | `models/PokemonModel.php` (classe) | Accès aux données |
| Début de `index.php` (lecture `$_GET`, appels fonctions) | `controllers/PokemonController.php::list()` | Logique |
| Début de `detail.php` | `controllers/PokemonController.php::detail()` | Logique |
| Début de `compare.php` | `controllers/PokemonController.php::compare()` | Logique |
| HTML de `index.php` | `views/pokemon/list.php` | Affichage |
| HTML de `detail.php` | `views/pokemon/detail.php` | Affichage |
| HTML de `compare.php` | `views/pokemon/compare.php` | Affichage |
| `header.php` / `footer.php` | `views/layout/header.php` / `footer.php` | Layout |
| _(n'existait pas)_ | `index.php` (front controller) | Routage |

## Ressources

| Ressource | Lien |
|-----------|------|
| Classes et objets en PHP | https://www.php.net/manual/fr/language.oop5.basic.php |
| Constructeur `__construct` | https://www.php.net/manual/fr/language.oop5.decon.php |
| Visibilité (public/private) | https://www.php.net/manual/fr/language.oop5.visibility.php |
| Propriétés de classe | https://www.php.net/manual/fr/language.oop5.properties.php |
| `$this` | https://www.php.net/manual/fr/language.oop5.basic.php#language.oop5.basic.properties-methods |
| `extract()` | https://www.php.net/manual/fr/function.extract.php |
| Documentation API Tyradex | https://tyradex.app/docs |
| PicoCSS | https://picocss.com/docs |
