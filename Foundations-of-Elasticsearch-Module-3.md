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