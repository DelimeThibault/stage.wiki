# Vidéo 1 : Query Lite Interface
Elasticsearch permet d'exécuter des requêtes simples directement dans l'URL grâce à la syntaxe de Query String. Voici quelques exemples :

## Recherche Basique par Titre
Pour afficher les films dont le titre contient "star" :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?q=title:star&pretty"
```
## Recherche avec Conditions Multiples
Pour afficher les films sortis après 2010 et dont le titre contient "trek" :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?q=+year>2010+title:trek&pretty"
```
La même commande peut être écrite en encodant certains caractères spéciaux dans l'URL :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?q=%2Byear%3A%3E2010+%2Btitle%3Atrek&pretty"
```
>Explication :  
La différence entre ces deux versions réside uniquement dans la syntaxe d'encodage de l'URL.
>* Dans la première version, les signes +, > et : sont utilisés directement dans l'URL.  
>* Dans la seconde version, ces caractères spéciaux sont encodés pour respecter les normes URL :  
>   * %2B pour +
>   * %3E pour >
>   * %3A pour :     
>
> L'encodage assure que l'URL est correctement interprétée par le serveur, notamment si elle est passée via des outils ou environnements qui pourraient modifier ces caractères.


# Vidéo 2 : Recherche JSON en Profondeur (JSON Search In-Depth)
Elasticsearch utilise des requêtes en JSON pour interroger les données. Deux concepts clés sont à connaître :

### Filtres  
Les filtres posent une question binaire (oui/non) sur vos données. Ils sont généralement plus rapides et sont mis en cache.  
**Exemples de filtres :**

  * term : Filtre par valeur exacte

    
```json
{ "term": { "year": 2014 } }
```
  * **terms, range, exists, missing et bool** : D'autres filtres pour affiner  vos recherches.

   
### Requêtes 
Les requêtes renvoient des données en fonction de leur pertinence.
**Exemples de requêtes :**

  * **match_all** : Retourne tous les documents (par défaut) – souvent utilisé avec des filtres.
```json
{ "match_all": {} }
```
  * **match** : Effectue une recherche sur des résultats analysés (par exemple pour le texte complet).
```json
{ "match": { "title": "star" } }
```
* **multi_match, bool**, etc.

## Structure :

* Les requêtes sont regroupées dans un bloc `"query": { ... }`
* Les filtres sont placés dans un bloc `"filter": { ... }`
  
Il est possible de combiner filtres et requêtes. Par exemple, vous pouvez utiliser un filtre dans une requête booléenne pour affiner la recherche.

### Exemple Complet
La commande suivante recherche les films dont le titre contient "trek" (obligatoire grâce à `"must"`) et qui ont été réalisés à partir de 2010 (grâce au filtre `"range"` avec `gte`, qui signifie "greater than or equal", c'est-à-dire supérieur ou égal) :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?pretty" -d ' 
{
  "query": {
    "bool": {
      "must": { "term": { "title": "trek" } },
      "filter": { "range": { "year": { "gte": 2010 } } }
    }
  }
}'
```
* **must** : La clause `"must"` indique que le document doit satisfaire la condition (ici, avoir "trek" dans le titre).
* **gte** : Dans le filtre de plage `"range"`, `gte` signifie "greater than or equal", donc l'année doit être supérieure ou égale à 2010.

# Vidéo 3 : Phrase Matching

La recherche par phrase permet de trouver des documents où les termes apparaissent dans un ordre précis. Cependant, il est souvent utile de laisser une certaine marge de flexibilité. C'est là qu'intervient le paramètre **slop**.

## Notion de Slop

Le **slop** définit le nombre maximum de positions par lesquelles les termes d'une phrase peuvent être décalés tout en étant considérés comme une correspondance.  
- **slop = 0** signifie que les termes doivent apparaître exactement dans l'ordre spécifié et de manière consécutive.
- **slop = 1** autorise un décalage d'une position entre les termes.

### Exemple

Dans l'exemple ci-dessous, nous cherchons des documents dont le champ `title` contient la phrase "star beyond" avec un **slop** de 1 :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?pretty" -d ' 
{
    "query": {
        "match_phrase": {
            "title": {
                "query": "star beyond",
                "slop": 1
            }
        }
    }
}'
```

Avec un `slop` de 1, la recherche pourra trouver des titres où les mots "star" et "beyond" apparaissent avec au maximum un mot intervenant entre eux. Par exemple, le titre "star wars beyond" pourrait être retourné, car le mot "wars" se trouve entre "star" et "beyond" et respecte la limite fixée par le `slop`.

Cette approche offre une flexibilité dans la recherche tout en restant relativement précise sur l'ordre des termes.

# Vidéo 5 : Pagination

La pagination dans Elasticsearch permet de contrôler quels résultats d'une recherche sont renvoyés grâce aux paramètres **from** et **size**.

## Principe de "from" et "size"

- **from** : Indique l'offset, c'est-à-dire le nombre de résultats à ignorer depuis le début de l'ensemble des résultats.  
- **size** : Définit le nombre de résultats à renvoyer.

Par exemple, avec `from=2` et `size=2`, Elasticsearch ignore les deux premiers résultats et retourne ensuite les deux suivants. Cela explique pourquoi, dans l'exemple ci-dessous, seuls deux films sont affichés même si l'ensemble des résultats compte plus de documents.

## Exemple 1 : Pagination Simple

```bash
curl -XGET '127.0.0.1:9200/movies/_search?size=2&from=2&pretty'
```
Retour attendu (exemple) :

```json
{
  "took" : 2,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : { "value" : 5, "relation" : "eq" },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "movies",
        "_id" : "109487",
        "_score" : 1.0,
        "_source" : {
          "id" : "109487",
          "title" : "Interstellar",
          "year" : 2014,
          "genre" : [ "Sci-Fi", "IMAX" ]
        }
      },
      {
        "_index" : "movies",
        "_id" : "58559",
        "_score" : 1.0,
        "_source" : {
          "id" : "58559",
          "title" : "Dark Knight, The",
          "year" : 2008,
          "genre" : [ "Action", "Crime", "Drama", "IMAX" ]
        }
      }
    ]
  }
}
```
Ici, la recherche complète comptait 5 résultats, mais nous avons demandé de partir du 3ème résultat (`from=2`) et d'en afficher 2 (`size=2`), d'où l'affichage des films "Interstellar" et "Dark Knight, The".

## Exemple 2 : Pagination avec Requête
La commande suivante combine pagination et recherche par critère (ici, le genre "Sci-Fi") :

```bash
curl -XGET 127.0.0.1:9200/movies/_search?pretty -d'
{
    "from": 2,
    "size": 2,
    "query": {"match": {"genre": "Sci-Fi"}}
}'
```
Retour attendu (exemple) :

```json
{
  "took" : 4,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : { "value" : 4, "relation" : "eq" },
    "max_score" : 0.40025333,
    "hits" : [
      {
        "_index" : "movies",
        "_id" : "109487",
        "_score" : 0.40025333,
        "_source" : {
          "id" : "109487",
          "title" : "Interstellar",
          "year" : 2014,
          "genre" : [ "Sci-Fi", "IMAX" ]
        }
      },
      {
        "_index" : "movies",
        "_id" : "1924",
        "_score" : 0.40025333,
        "_source" : {
          "id" : "1924",
          "title" : "Plan 9 from Outer Space",
          "year" : 1959,
          "genre" : [ "Horror", "Sci-Fi" ]
        }
      }
    ]
  }
}
```
Dans cet exemple, la requête retourne uniquement les documents dont le champ `genre` correspond à "Sci-Fi". Avec `from=2` et `size=2`, Elasticsearch ignore les deux premiers documents correspondant au filtre et retourne les deux suivants.

## Remarque sur la Pagination Profonde
La pagination profonde (très haut offset avec **from**) peut affecter les performances, car Elasticsearch doit récupérer, trier et collecter tous les résultats avant de retourner la tranche demandée. Pour limiter l'impact sur les performances, il est recommandé de fixer une limite sur le nombre de résultats renvoyés aux utilisateurs (pas un nombre trop élevé sur le `from`).

# Vidéo 6 : Sorting

Le tri des documents dans Elasticsearch se fait grâce au paramètre **sort** dans les requêtes de recherche. Il est important de comprendre que les champs de type **string** analysés (pour la recherche en texte intégral) ne peuvent pas être utilisés directement pour trier, car ils sont découpés en termes individuels dans l'index inversé.

## Pourquoi le type Keyword est-il nécessaire pour le tri ?

Un champ de type **text** est analysé afin de permettre une recherche en texte intégral. Cela signifie que le contenu est découpé en plusieurs termes (mots) et transformé (par exemple, en minuscules) pour faciliter la recherche. Toutefois, ce processus rend impossible le tri sur le champ, car il ne conserve pas la chaîne de caractères complète.

En revanche, le type **keyword** est conçu pour stocker des chaînes de caractères non analysées. Le contenu est indexé tel quel, ce qui permet de :
- Réaliser des tris sur l'ensemble de la chaîne.
- Effectuer des agrégations et des filtrages exacts.

Pour pouvoir trier sur un champ texte, il est donc courant de définir un sous-champ de type **keyword**. Par exemple, pour le champ `title`, nous ajoutons le sous-champ `title.raw` de type **keyword**. Cela permet de trier les documents en utilisant la valeur complète et non fragmentée du titre.

## Exemple de Tri sans Mapping Adapté

La commande suivante trie les documents par année :

```bash
curl -XGET '127.0.0.1:9200/movies/_search?sort=year&pretty'
```
Mais, tenter de trier sur `title.raw` sans que celui-ci ne soit défini dans le mapping génère une erreur :

```bash
curl -XGET '127.0.0.1:9200/movies/_search?sort=title.raw&pretty'
```
Erreur typique :

```json
{
  "error" : {
    "root_cause" : [
      {
        "type" : "query_shard_exception",
        "reason" : "No mapping found for [title.raw] in order to sort on",
        "index_uuid" : "34My3H03T8G00drp-7WgSg",
        "index" : "movies"
      }
    ],
    "status" : 400
  }
}
```
## Reconfigurer le Mapping pour le Tri
Pour trier sur le champ `title`, il faut configurer un sous-champ non analysé de type **keyword** :

1. **Supprimer l'index existant** (impossible de modifier le mapping d'un index existant) :
```bash
curl -XDELETE 127.0.0.1:9200/movies
```
2. **Créer un nouvel index avec le mapping adapté** :
```bash
curl -XPUT 127.0.0.1:9200/movies/ -d '
{
    "mappings": {
        "properties": {
            "title": {
                "type" : "text",
                "fields": {
                    "raw": {
                        "type": "keyword"
                    }
                }
            }
        }
    }
}'
```
3. **Ré-indexer vos documents** (par exemple, via un import en bulk) :
```bash
curl -XPUT 127.0.0.1:9200/_bulk --data-binary @movies.json
```
## Tri avec le Champ Configuré
Une fois l'index recréé avec le mapping adapté, vous pouvez trier sur `title.raw` :

```bash
curl -XGET '127.0.0.1:9200/movies/_search?sort=title.raw&pretty'
```
Le résultat renverra les documents triés par ordre alphabétique sur le titre non analysé. Voici un exemple de retour :

```json
{
  "took" : 59,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : { "value" : 5, "relation" : "eq" },
    "max_score" : null,
    "hits" : [
      {
        "_index" : "movies",
        "_id" : "58559",
        "_score" : null,
        "_source" : {
          "id" : "58559",
          "title" : "Dark Knight, The",
          "year" : 2008,
          "genre" : [ "Action", "Crime", "Drama", "IMAX" ]
        },
        "sort" : [ "Dark Knight, The" ]
      },
      {
        "_index" : "movies",
        "_id" : "109487",
        "_score" : null,
        "_source" : {
          "id" : "109487",
          "title" : "Interstellar",
          "year" : 2014,
          "genre" : [ "Sci-Fi", "IMAX" ]
        },
        "sort" : [ "Interstellar" ]
      },
      {
        "_index" : "movies",
        "_id" : "1924",
        "_score" : null,
        "_source" : {
          "id" : "1924",
          "title" : "Plan 9 from Outer Space",
          "year" : 1959,
          "genre" : [ "Horror", "Sci-Fi" ]
        },
        "sort" : [ "Plan 9 from Outer Space" ]
      },
      {
        "_index" : "movies",
        "_id" : "135569",
        "_score" : null,
        "_source" : {
          "id" : "135569",
          "title" : "Star Trek Beyond",
          "year" : 2016,
          "genre" : [ "Action", "Adventure", "Sci-Fi" ]
        },
        "sort" : [ "Star Trek Beyond" ]
      },
      {
        "_index" : "movies",
        "_id" : "122886",
        "_score" : null,
        "_source" : {
          "id" : "122886",
          "title" : "Star Wars: Episode VII - The Force Awakens",
          "year" : 2015,
          "genre" : [ "Action", "Adventure", "Fantasy", "Sci-Fi", "IMAX" ]
        },
        "sort" : [ "Star Wars: Episode VII - The Force Awakens" ]
      }
    ]
  }
}
```
En résumé, le sous-champ **keyword** permet de stocker les valeurs textuelles sans les analyser, ce qui rend possible le tri sur ces champs. Cela contraste avec les champs de type text qui, une fois analysés, ne conservent pas la chaîne complète nécessaire au tri.

# Vidéo 7 : More with Filters

```bash
curl -XGET 127.0.0.1:9200/movies/_search?pretty -d'
{
    "query": {
        "bool": {
            "must": {"match": {"genre": "Sci-Fi"}},
            "must_not": {"match": {"title": "trek"}},
            "filter": {"range": {"year": {"gte": 2010, "lt": 2015}}}
        }
    }
}'
```

# Vidéo 8 : (Exercise) Using Filters

```bash
student@es8:~$ curl -XGET '127.0.0.1:9200/movies/_search?sort=title.raw&pretty' -d'
{
    "query": {
        "bool": {
            "must": {"match": {"genre": "Sci-Fi"}},
            "filter": {"range": {"year": {"lt": 1960}}}
        }
    }
}'
{
  "took" : 45,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 1,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [
      {
        "_index" : "movies",
        "_id" : "1924",
        "_score" : null,
        "_source" : {
          "id" : "1924",
          "title" : "Plan 9 from Outer Space",
          "year" : 1959,
          "genre" : [
            "Horror",
            "Sci-Fi"
          ]
        },
        "sort" : [
          "Plan 9 from Outer Space"
        ]
      }
    ]
  }
}
```

# Vidéo 9 : Fuzzy Queries

Les requêtes floues (fuzzy queries) permettent de prendre en compte les fautes de frappe et les erreurs d'orthographe dans les recherches. Elles reposent sur la distance d'édition de Levenshtein, qui mesure le nombre de modifications (substitutions, insertions ou suppressions) nécessaires pour transformer une chaîne de caractères en une autre.

Par exemple, dans le mot "interstellar" :
- Une substitution (interstellar → intersterller)
- Une insertion (interstellar → insterstellar)
- Une suppression (interstellar → interstelar)

Ces modifications ont toutes une distance d'édition égale à 1.

## Exemple de Fuzzy Query

La commande suivante recherche dans le champ `title` le terme "intrsteller" avec une tolérance de fuzziness de 2 :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?pretty" -d ' 
{
    "query": {
        "fuzzy": {
            "title": {
                "value": "intrsteller",
                "fuzziness": 2
            }
        }
    }
}'
```
## Paramètre Fuzziness : AUTO
Elasticsearch peut également définir automatiquement la tolérance de fuzziness :

* 0 pour les chaînes de 1 à 2 caractères,
* 1 pour les chaînes de 3 à 5 caractères,
* 2 pour les chaînes de plus de 5 caractères.
## Exemple de Requête Sans Fuzziness
Sans fuzzy query, une simple recherche avec `match` ne retournera rien si le terme est mal orthographié. Par exemple :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?pretty" -d ' 
{
    "query": {
        "match": {
            "title": "intersteller"
        }
    }
}'
```
Ici, la recherche ne renvoie aucun résultat car "intersteller" est mal orthographié par rapport à "interstellar".


# Vidéo 10 : Partial Matching

Les recherches partielles permettent de retrouver des documents en ne correspondant qu'à une partie du contenu d'un champ. Pour cela, on utilise notamment des requêtes **wildcard** ou **prefix**, et il existe également des requêtes basées sur des expressions régulières (regexp queries).

## Wildcard Queries

Les requêtes **wildcard** permettent d'utiliser des caractères spéciaux pour matcher des parties d'une chaîne. Par exemple, la commande suivante recherche dans le champ `year` toutes les valeurs qui commencent par "1" :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?pretty" -d ' 
{
    "query": {
        "wildcard": {
            "year": "1*"
        }
    }
}'
```
## Mapping du Champ `year`
Dans le tutoriel, le champ `year` est mappé en tant que **text** plutôt qu'en tant que **number**.  
**Pourquoi ?**  
Pour utiliser des recherches partielles (comme wildcard ou prefix) sur un champ, celui-ci doit être traité comme une chaîne de caractères.

* Si `year` était mappé en tant que numérique, vous ne pourriez pas appliquer des opérateurs de correspondance partielle sur ce champ.
* En le mappant en **text**, il devient possible d'utiliser des requêtes telles que `prefix` pour rechercher, par exemple, tous les films dont l'année commence par "201".
  
Par exemple, la commande suivante recherche tous les films dont l'année commence par "201" :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?pretty" -d ' 
{
    "query": {
        "prefix": {
            "year": "201"
        }
    }
}'
```
Ainsi, pour que les recherches partielles fonctionnent correctement sur un champ comme `year`, il est recommandé de le mapper en **text**.

# Vidéo 11 : Query-Time Search-As-You-Type

Cette technique permet d'obtenir des suggestions en temps réel pendant que l'utilisateur tape sa requête. On utilise généralement des requêtes partielles, comme `match_phrase_prefix`, pour récupérer des documents correspondant au début d'une phrase.

## Principes de Base

- **Search-As-You-Type** : Permet de lancer une recherche progressive dès que l'utilisateur saisit quelques caractères, sans nécessiter de pré-indexation spécifique pour l'autocomplétion.
- **Utilisation de requêtes partielles** : Des requêtes telles que `match_phrase_prefix` ou `prefix` sont utilisées pour retourner des documents dont le contenu commence par le terme saisi.

## Focus sur le Paramètre "slop"

Le paramètre **slop** définit le nombre maximum de positions par lesquelles les termes d'une phrase peuvent être déplacés tout en étant considérés comme correspondants.

- **slop = 0** : Les termes doivent être consécutifs et dans l'ordre exact.
- **slop > 0** : Permet une certaine flexibilité dans l'ordre ou l'espacement. Par exemple, avec `slop: 2`, même si un mot est intercalé ou si l'ordre n'est pas parfait, le document peut être retourné.

Ce réglage est particulièrement utile dans le cadre du "search-as-you-type", où la saisie est souvent incomplète et peut contenir des variations.

## Exemple de Requête

```bash
curl -XGET "127.0.0.1:9200/movies/_search?pretty" -d '
{
    "query": {
        "match_phrase_prefix": {
            "title": {
                "query": "star",
                "slop": 2
            }
        }
    }
}'
```

# Vidéo 13 : N-Grams - Part 2

Les **n-grams** sont une technique qui consiste à découper un mot en sous-unités (ou segments) de différentes longueurs. Cette méthode est très utile pour améliorer la recherche partielle et l'autocomplétion, car elle permet d'indexer non seulement le mot complet, mais aussi ses différentes parties. Par exemple, pour le mot **"star"** :
- **Unigram** : découpe chaque lettre séparément  
  Exemple : `[s, t, a, r]`
- **Bigram** : groupes de 2 lettres consécutives  
  Exemple : `[st, ta, ar]`
- **Trigram** : groupes de 3 lettres  
  Exemple : `[sta, tar]`
- **4-gram** : le mot complet  
  Exemple : `[star]`

Ainsi, si l'utilisateur saisit "sta", l'index peut déjà identifier le mot complet grâce aux n-grams générés.

---

## Mise en Place d'un Analyseur Edge N-Gram dans Elasticsearch

Ce tutoriel montre comment configurer un index pour utiliser un analyseur personnalisé basé sur l'edge n-gram.

1. **Suppression de l'index existant :**

 On commence par supprimer l'index existant pour repartir d'une configuration propre.

```bash
curl -XDELETE 127.0.0.1:9200/movies
```
2. **Création d'un nouvel index avec un analyseur personnalisé :**

On crée un nouvel index en définissant un filtre edge n-gram nommé `autocomplete_filter` avec une longueur minimale de 1 et maximale de 20. Ensuite, on crée un analyseur personnalisé, nommé `autocomplete`, qui utilise le tokenizer standard, convertit le texte en minuscules et applique le filtre n-gram.

```bash
curl -XPUT '127.0.0.1:9200/movies?pretty' -d '
{
    "settings": {
        "analysis": {
            "filter": {
                "autocomplete_filter": {
                    "type": "edge_ngram",
                    "min_gram": 1,
                    "max_gram": 20
                }
            },
            "analyzer": {
                "autocomplete": {
                    "type": "custom",
                    "tokenizer": "standard",
                    "filter": [
                        "lowercase",
                        "autocomplete_filter"
                    ]
                }
            }
        }
    }
}'
```
3. **Vérification de l'analyseur :**

On teste l'analyseur "autocomplete" avec le texte "sta". La commande ci-dessous devrait retourner plusieurs tokens (par exemple, "s", "st" et "sta") qui montrent comment le texte est découpé.

```bash
curl -XGET '127.0.0.1:9200/movies/_analyze?pretty' -d '
{
    "analyzer": "autocomplete",
    "text": "sta"
}'
```

4. **Mise à jour du mapping pour appliquer l'analyseur au champ `title` :**

Pour que les documents soient indexés avec ce nouvel analyseur, on met à jour le mapping de l'index afin d'appliquer l'analyseur `autocomplete` au champ `title`.

```bash
curl -XPUT '127.0.0.1:9200/movies/_mapping?pretty' -d '
{
    "properties": {
        "title": {
            "type": "text",
            "analyzer": "autocomplete"
        }
    }
}'
```

5. **Ré-indexation des documents :**

On insère ou ré-indexe les documents dans l'index (par exemple, à partir d'un fichier JSON nommé `movies.json`) pour qu'ils soient traités avec le nouvel analyseur.

```bash
curl -XPUT 127.0.0.1:9200/_bulk?pretty --data-binary @movies.json
```
6. **Recherche de test avec l'analyseur n-gram :** 

Une recherche sur le champ `title` avec le terme "sta" devrait retourner des documents dont les titres commencent par ce préfixe, grâce aux n-grams générés.

```bash
curl -XGET 127.0.0.1:9200/movies/_search?pretty -d '
{
    "query": {
        "match": {
            "title": {
                "query": "sta"
            }
        }
    }
}'
```

Il est possible que certains documents inattendus, comme "Plan 9 from Outer Space", soient retournés si les tokens générés par l'analyseur correspondent partiellement à d'autres titres.

7. **Comparaison avec l'analyseur standard :**

Pour voir la différence, une recherche similaire en spécifiant l'analyseur standard (sans n-grams) ne retournera pas les mêmes documents.

```bash
curl -XGET 127.0.0.1:9200/movies/_search?pretty -d '
{
    "query": {
        "match": {
            "title": {
                "query": "sta",
                "analyzer": "standard"
            }
        }
    }
}'
```

Ce processus montre comment la configuration d'un analyseur edge n-gram permet d'améliorer la recherche partielle et l'autocomplétion dans Elasticsearch, en découpant les mots en préfixes utilisables pour matcher des requêtes incomplètes.

# Vidéo 14 : "Search-As-You-Type" Field Type

http://media.sundog-soft.com/es/sayt.txt

Le champ de type **search_as_you_type** est spécialement conçu pour améliorer l'autocomplétion directement au moment de la recherche. Il permet d'indexer le contenu en générant plusieurs n-grams (tokens de différentes longueurs) à partir d'un champ textuel, de sorte que, dès que l'on tape une partie du mot, on puisse retrouver rapidement des correspondances. Cela permet une expérience de recherche en temps réel et progressive.

On va voir le processus complet :

---

## 1. Tester le Comportement d'un Edge N-Gram

On utilise l'API `_analyze` pour observer comment le tokenizer standard combiné à un filtre edge n-gram découpent le mot "Star". Le filtre est configuré pour produire des tokens de 1 à 4 caractères.

```bash
curl --silent --request POST 'http://localhost:9200/movies/_analyze?pretty' \
--data-raw '{
   "tokenizer" : "standard",
   "filter": [{"type":"edge_ngram", "min_gram": 1, "max_gram": 4}],
   "text" : "Star"
}'
```
Le résultat montre que "Star" est décomposé en :

* "S"
* "St"
* "Sta"
* "Star"

## 2. **Création de l'Index avec le Champ "search_as_you_type"**
On crée un nouvel index nommé **autocomplete** dans lequel on définit le mapping pour les champs `title` et `genre` en utilisant le type **search_as_you_type**. Ce type permet d'indexer automatiquement plusieurs versions du champ pour faciliter l'autocomplétion.

```bash
curl --request PUT 'http://localhost:9200/autocomplete' \
-d '{
   "mappings": {
       "properties": {
           "title": {
               "type": "search_as_you_type"
           },
           "genre": {
               "type": "search_as_you_type"
           }
       }
   }
}'
```
## 3. **Réindexation des Documents**
On ré-indexe les documents de l'index **movies** dans le nouvel index **autocomplete**. Cela permet de traiter les documents avec le nouveau mapping.

```bash
curl --silent --request POST 'http://localhost:9200/_reindex?pretty' --data-raw '{
 "source": {
   "index": "movies"
 },
 "dest": {
   "index": "autocomplete"
 }
}' | grep "total\|created\|failures"
```
On peut ensuite vérifier le mapping pour confirmer que les champs sont bien configurés :

```bash
curl 127.0.0.1:9200/autocomplete/_mapping?pretty
```
## 4. Recherche de Test avec le Champ "search_as_you_type"
Une requête de recherche utilisant une requête **multi_match** de type **bool_prefix** est lancée. On interroge les champs `title`, `title._2gram` et `title._3gram` pour profiter des différents n-grams générés par le type **search_as_you_type**.

```bash
curl -s --request GET 'http://localhost:9200/autocomplete/_search?pretty' --data-raw '{
   "size": 5,
   "query": {
       "multi_match": {
           "query": "Sta",
           "type": "bool_prefix",
           "fields": [
               "title",
               "title._2gram",
               "title._3gram"
           ]
       }
   }
}'
```
Cette requête renvoie les documents dont le titre commence par "Sta" ou dont les n-grams associés correspondent au préfixe.

## 5. Simulation Interactive "Search-As-You-Type"
Ce script en boucle lit la saisie de l'utilisateur caractère par caractère et lance une recherche pour afficher les suggestions en temps réel. On utilise la même requête multi_match pour interroger les champs générés par **search_as_you_type**.

```bash
INPUT=''
while true
do
 IFS= read -rsn1 char
 INPUT=$INPUT$char
 echo $INPUT
 curl --silent --request GET 'http://localhost:9200/autocomplete/_search' \
 --data-raw '{
     "size": 5,
     "query": {
         "multi_match": {
             "query": "'"$INPUT"'",
             "type": "bool_prefix",
             "fields": [
                 "title",
                 "title._2gram",
                 "title._3gram"
             ]
         }
     }
 }' | jq .hits.hits[]._source.title | grep -i "$INPUT"
done
```

Ce script simule le comportement d'une autocomplétion en affichant, au fur et à mesure de la saisie, les titres correspondant aux n-grams générés.

Ce processus démontre comment le champ **search_as_you_type** simplifie la mise en œuvre d'une autocomplétion efficace en indexant plusieurs versions d'un même champ, ce qui permet d'obtenir des suggestions de recherche en temps réel à mesure que l'on tape.





