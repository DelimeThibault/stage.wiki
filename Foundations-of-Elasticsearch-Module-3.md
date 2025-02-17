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




