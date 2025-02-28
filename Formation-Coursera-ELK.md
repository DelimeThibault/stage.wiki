# 1.1 Foundations of Elasticsearch

Pour l'installation : voir ces commandes : https://media.sundog-soft.com/es8/install.txt

Pour lancer le service elasticsearch sur Linux : `sudo /bin/systemctl start elasticsearch`  

# Vidéo Introducing HTTP and RESTful APIs 11 min


Exemple typique de commande ...  
```curl -H "Content-Type: application/json" <URL> -d '<BODY>'```

Exemple concret :
```
curl -H "Content-Type: application/json" -XGET '127.0.0.1:9200/shakespeare/_search?pretty' -d '
{
    "query" : {
        "match_phrase" : {
            "text_entry" : "to be or not to be"
        }   
    }
}'
```  

# 1.2 Foundations of Elasticsearch

# Vidéo 1 : Connecting to your Cluster
Connexion SSH  

1. **Modification du fichier de configuration NAT**
Dans `C:\ProgramData\VMware\vmnetnat.conf`, ajoutez sous `[incomingtcp]` :

```bash
22 = 192.168.227.128:22
9200 = 192.168.227.128:9200
5601 = 192.168.227.128:5601
```
**Note : `127.0.0.1` peut fonctionner, mais j'ai utilisé l'IP réelle de ma VM.**

2. **Redémarrage du service NAT**
```bash
net stop
net start
```

3. **Installation et activation du serveur SSH sur la VM**
```bash
sudo apt-get install openssh-server
sudo systemctl enable ssh
```

4. **Connexion SSH depuis macOS**
```bash
ssh student@127.0.0.1 -p 22
```

# Vidéo 3 : Analysers
Un mapping définit le schéma d'un index. Par exemple :

```bash
curl -XPUT "127.0.0.1:9200/movies" -d ' 
{
  "mappings": {
    "properties": {
      "year": { "type": "date" }
    }
  }
}'
```
## Exemples de Common Mappings
* **Field Types**  
Déclaration d'un champ numérique :

```json
"properties": {
  "user_id": { "type": "long" }
}
```
* **Indexation**  
Spécifier si un champ est indexé pour la recherche :

```json
"properties": {
  "genre": { "index": "not_analyzed" }
}
```
* **Analyseur**  
Définir un analyseur pour transformer le texte :

```json
"properties": {
  "description": { "analyzer": "english" }
}
```
## Concepts Clés sur les Analyseurs
* **Filtres de caractères** : Nettoient le texte (ex. suppression de l'encodage HTML).  
* **Tokeniseur** : Découpe la chaîne en tokens (mots) selon des séparateurs (espaces, ponctuation).  
* **Filtre de jetons** : Transforme les tokens (minuscule, racinisation, synonymes, stopwords).
## Choix des Analyseurs
* **Standard** : Sépare selon les limites de mots, retire la ponctuation et met en minuscules.
* **Simple** : Sépare sur tout ce qui n'est pas une lettre et met en minuscules.
* **Whitespace** : Sépare uniquement sur les espaces, sans transformation.
* **Langue** (ex. anglais) : Applique des traitements spécifiques à la langue (mots vides, racinisation).

# Vidéo 4 : Import a Single Movie through JavaScript Object

Après vous être connecté en SSH, procédez comme suit :

1. **Créez un dossier bin dans `/home/student` et éditez le script curl :**

```bash
mkdir bin
cd bin
nano curl
```

2. **Dans le fichier curl, ajoutez :**

```bash
#!/bin/bash
/usr/bin/curl -H "Content-Type: application/json" "$@"
```

3. **Rendez le script exécutable :**
```bash
chmod a+x curl
```
4. **Rechargez le profil et vérifiez :**
```bash
cd ~
source .profile
which curl
```
5. **Création d'un mapping pour l'index "movies" :**

```bash
curl -XPUT "127.0.0.1:9200/movies" -d ' 
{
  "mappings": {
    "properties": {
      "year": { "type": "date" }
    }
  }
}'
```
Retour attendu :  
`{"acknowledged":true,"shards_acknowledged":true,"index":"movies"}`

6. **Afficher le mapping :**

```bash
curl -XGET "127.0.0.1:9200/movies/_mapping"
```

Retour attendu :  
`{"movies":{"mappings":{"properties":{"year":{"type":"date"}}}}}`

7. **Insertion d'un film :**
```bash
curl -XPUT "127.0.0.1:9200/movies/_doc/109487?pretty" -d ' 
{
  "genre": ["IMAX", "Sci-Fi"],
  "title": "Interstellar",
  "year": 2014
}'
```

Retour attendu :  
```json
{
  "_index": "movies",
  "_id": "109487",
  "_version": 1,
  "result": "created",
  "_shards": { "total": 2, "successful": 1, "failed": 0 },
  "_seq_no": 0,
  "_primary_term": 1
}
```

# Vidéo 5 : Inserting Many Movies

1. **Téléchargement du fichier JSON :**
```bash
wget http://media.sundog-soft.com/es8/movies.json
```

2. **Insertion en masse dans l'index :**
```bash
curl -XPUT "127.0.0.1:9200/_bulk?pretty" --data-binary @movies.json
```

3. **Vérification des films insérés :**
```bash
curl -XGET "127.0.0.1:9200/movies/_search?pretty"
```
# Vidéo 6 : Updating Data

Pour modifier un document, vous pouvez :

1. **Mettre à jour le document en entier (PUT) :**
Cette méthode écrase le document et incrémente sa version.

2. **Modifier partiellement le document (UPDATE) :**
```bash
curl -XPOST "127.0.0.1:9200/movies/_update/109487" -d ' 
{
  "doc": {
    "title": "Interstellar"
  }
}'
```

Vérifiez ensuite la mise à jour :
```bash
curl -XGET "127.0.0.1:9200/movies/_doc/109487?pretty"
```
# Vidéo 7 : Deleting Data

1. **Recherche d'un film par mot-clé (exemple : "Dark") :**
```bash
curl -XGET '127.0.0.1:9200/movies/_search?q=Dark&pretty'
```

2. **Suppression du document (en utilisant l'ID récupéré) :**
```bash
curl -XDELETE "127.0.0.1:9200/movies/_doc/58559?pretty"
```
# Vidéo 9 : Dealing with Concurrency

## Concurrence dans Elasticsearch
 
Elasticsearch utilise un contrôle de concurrence optimiste pour éviter que deux opérations concurrentes n'écrasent l'une l'autre. Chaque document possède des champs de version (`_seq_no` et `_primary_term`) qui garantissent que les mises à jour ne s'appliquent que si le document est dans l'état attendu. En cas de désaccord (par exemple, si le `_primary_term` ne correspond pas).

## Exemples :
**Mise à jour avec contrôle de version**  
La commande suivante met à jour le document uniquement si le `_seq_no` vaut 6 et le `_primary_term` vaut 1 :

```bash
curl -XPUT "127.0.0.1:9200/movies/_doc/109487?if_seq_no=6&if_primary_term=1" -d '
{
  "genre" : ["IMAX", "Sci-Fi"],
  "title" : "Interstellar foo",
  "year" : 2014
}'
```
**Consultation des valeurs de `_seq_no` et `_primary_term`**  
Après une mise à jour, vous pouvez vérifier ces valeurs avec :

```bash
student@thib-VMware-Virtual-Platform:~$ curl -XGET "127.0.0.1:9200/movies/_doc/109487?pretty"
{
  "_index" : "movies",
  "_id" : "109487",
  "_version" : 6,
  "_seq_no" : 10,
  "_primary_term" : 5,
  "found" : true,
  "_source" : {
    "genre" : [
      "IMAX",
      "Sci-Fi"
    ],
    "title" : "Interstellar test",
    "year" : 2014
  }
}
```
**Gestion automatique des conflits**  > Pour gérer automatiquement les conflits, vous pouvez utiliser le paramètre `retry_on_conflict` lors d'une mise à jour :

```bash
curl -XPOST "127.0.0.1:9200/movies/_update/109487?retry_on_conflict=5" -d ' 
{
    "doc": {
        "title": "Interstellar"
    }
}'
```
Ici, Elasticsearch tentera jusqu'à 5 fois de réappliquer la mise à jour en cas de conflit.

# Vidéo 10 : Using Analyzers and Tokenizers
Lorsque vous effectuez une recherche, Elasticsearch utilise les analyseurs et tokenizers pour découper et transformer le texte. Par exemple, une recherche sur "Star Trek" peut également retourner "Star Wars" si le tokenizer se base sur des correspondances partielles :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?pretty" -d ' 
{
  "query": {
    "match": {
      "title": "Star Trek"
    }
  }
}'
```
Ici, la casse (lower_case ou upper_case) n'est pas prise en compte.

Pour une recherche plus précise, par exemple avec `match_phrase` sur le champ `genre`, même si la casse n'est pas affectée :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?pretty" -d ' 
{
  "query": {
    "match_phrase": {
      "genre": "sci"
    }
  }
}'
```

Dans l'exemple de la vidéo, tous les films ont été supprimés :

```bash
curl -XDELETE "127.0.0.1:9200/movies"
```
Puis, l'index a été recréé avec un mapping adapté pour que le champ `genre` soit case-sensitive (utilisation du type `keyword`) et pour appliquer un analyseur anglais sur le champ `title`  :

```bash
curl -XPUT "127.0.0.1:9200/movies" -d ' 
{
  "mappings": {
    "properties": {
      "id":    { "type": "integer" },
      "year":  { "type": "date" },
      "genre": { "type": "keyword" },
      "title": { "type": "text", "analyzer": "english" }
    }
  }
}'
```

Enfin, pour réimporter les films à partir du fichier JSON précédemment téléchargé :

```bash
curl -XPUT "127.0.0.1:9200/_bulk?pretty" --data-binary @movies.json
```

Désormais, la recherche prend en compte la casse pour le champ `genre` (grâce au type `keyword`), tandis que le champ `title` reste analysé avec l'analyseur anglais, ce qui n'applique pas le case-sensitive.

# Vidéo 12 : Data Modeling and Parent/Child Relationships - Part 2

Elasticsearch permet de modéliser des relations hiérarchiques entre documents grâce au type **join**. Cela permet d'associer des documents "parents" à des documents "enfants" sans dupliquer les données. On peut ensuite exécuter des requêtes pour rechercher des parents en fonction de critères définis dans leurs enfants, et inversement.

## Création de l'Index avec la Relation Parent/Child
On créer un index **series** où le champ `film_to_franchise` définit la relation entre les franchises (parents) et les films (enfants) :

```bash
curl -XPUT "127.0.0.1:9200/series" -d ' 
{
  "mappings": {
    "properties": {
      "film_to_franchise": {
        "type": "join",
        "relations": {
          "franchise": "film"
        }
      }
    }
  }
}'
```

Ensuite, téléchargez le fichier contenant les documents :
```bash
sudo wget http://media.sundog-soft.com/es8/series.json
```

Et insérez les documents dans l'index :

```bash
curl -XPUT "127.0.0.1:9200/_bulk?pretty" --data-binary @series.json
```

## Requêtes Parent/Child
### Recherche par Parent
Pour rechercher des films appartenant à une franchise (parent) dont le titre correspond à "Star Wars", vous utilisez une requête `has_parent` :

```bash
curl -XGET "127.0.0.1:9200/series/_search?pretty" -d ' 
{
  "query": {
    "has_parent": {
      "parent_type": "franchise",
      "query": {
        "match": {
          "title": "Star Wars"
        }
      }
    }
  }
}'
```

Cette requête retourne le document parent (la franchise) associé à "Star Wars".

### Recherche par Enfant
Pour rechercher une franchise en fonction d'un critère défini dans l'enfant, par exemple trouver une franchise dont l'un des films a pour titre "The Force Awakens", on utilise `has_child` :

```bash
curl -XGET "127.0.0.1:9200/series/_search?pretty" -d ' 
{
  "query": {
    "has_child": {
      "type": "film",
      "query": {
        "match": {
          "title": "The Force Awakens"
        }
      }
    }
  }
}'
```

Le résultat renvoie, par exemple :
```json
{
  "took": 5,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1.0,
    "hits": [
      {
        "_index": "series",
        "_id": "1",
        "_score": 1.0,
        "_routing": "1",
        "_source": {
          "id": "1",
          "film_to_franchise": {
            "name": "franchise"
          },
          "title": "Star Wars"
        }
      }
    ]
  }
}
```
# Vidéo 13 : Flattened Datatype
Les mappings **flattened** permettent d'indexer des objets JSON de manière dynamique tout en évitant la complexité et le coût des objets imbriqués (nested). Avec ce type de mapping, tous les champs d'un objet sont "aplatis", ce qui facilite certaines recherches, mais rend la recherche par sous-champ (par exemple une recherche partielle ou sur une partie d'un mot) plus limitée et case sensitive.

Pour suivre les différentes commandes, référez-vous à l'URL suivante :
http://media.sundog-soft.com/es/flattened.txt

## Visualiser un Document
Pour consulter un document par son ID dans l'index `demo-flattened` :

```bash
curl -XGET "127.0.0.1:9200/demo-flattened/_doc/1?pretty=true"
```
## Visualiser le Mapping de l'Index
Pour afficher le mapping de l'index et voir comment les champs sont structurés :

```bash
curl -XGET "http://127.0.0.1:9200/demo-flattened/_mapping?pretty=true"
```
## Liste des Documents
Pour obtenir la liste des documents dans l'index :
``` bash
curl -XGET "http://127.0.0.1:9200/demo-flattened/_search?pretty=true"
```

## Recherche avec le Flattened Datatype
Dans l'exemple, le champ `"host.osVersion"` a pour valeur `"Bionic Beaver"`. La recherche d'un terme exact sur ce champ est sensible à la casse et nécessite de fournir la valeur complète pour obtenir un résultat.

Par exemple, la requête suivante recherche exactement `"Bionic Beaver"` :

```bash
curl -XGET "http://127.0.0.1:9200/demo-flattened/_search?pretty=true" -d '{
  "query": {
    "term": {
      "host.osVersion": "Bionic Beaver"
    }
  }
}'
```
Le résultat renvoie le document correspondant.

En revanche, rechercher avec uniquement `"Beaver"` ne retourne rien, car la recherche sur un champ flattené est strictement case sensitive et ne fait pas de découpage de la valeur :

```bash
curl -XGET "http://127.0.0.1:9200/demo-flattened/_search?pretty=true" -d '{
  "query": {
    "term": {
      "host.osVersion": "Beaver"
    }
  }
}'
```
Ce comportement montre que le type **flattened** est adapté quand vous souhaitez indexer des objets complexes sans avoir besoin de recherches approfondies sur chaque sous-champ.

![image](https://github.com/user-attachments/assets/5a9455a4-5ba9-4d41-a171-fa27ae811879)

# Vidéo 14 : Dealing with Mapping Extensions
Dans cette vidéo, nous abordons la gestion des mappings dans Elasticsearch, en particulier la différence entre explicit mapping et dynamic mapping, ainsi que quelques extensions utiles.

## Explicit Mapping vs Dynamic Mapping
* **Explicit Mapping :**
Vous définissez précisément le type de chaque champ. Par exemple, vous spécifiez que `port` doit être un entier. Cela garantit une validation stricte des données.

* **Dynamic Mapping :**
Elasticsearch détecte automatiquement le type des champs lors de l'indexation. Cela peut être pratique, mais risque d'entraîner des incohérences si des données inattendues sont envoyées.

## Exemple de Mapping Explicit
Nous créons l'index `microservice-logs` avec un mapping explicitement défini pour quelques champs :

```bash
curl --request PUT 'http://localhost:9200/microservice-logs' \
--data-raw '{
  "mappings": {
    "properties": {
      "timestamp": { "type": "date" },
      "service":   { "type": "keyword" },
      "host_ip":   { "type": "ip" },
      "port":      { "type": "integer" },
      "message":   { "type": "text" }
    }
  }
}'
```
Dans ce mapping, si vous envoyez par exemple `"port": "15000"`, Elasticsearch convertit la valeur. En revanche, si vous envoyez `"port": "NONE"`, cela ne fonctionnera pas car "NONE" ne peut pas être converti en entier.

Exemple d'insertion qui fonctionne (conversion de `"15000"` en entier) :

```bash
curl --request POST 'http://localhost:9200/microservice-logs/_doc?pretty' \
--data-raw '{"timestamp": "2020-04-11T12:34:56.789Z", "service": "XYZ", "host_ip": "10.0.2.15", "port": "15000", "message": "Hello!" }'
```
## Gestion des Exceptions et des Erreurs de Mapping
### Fermeture de l'Index pour Modifier les Paramètres
Certaines modifications de paramètres de mapping ne peuvent être faites que sur un index fermé. Par exemple, la commande suivante ferme l'index `microservice-logs` :

```bash
curl --request POST 'http://localhost:9200/microservice-logs/_close'
```
>Explication :  
Fermer l'index rend celui-ci temporairement indisponible pour les recherches et les indexations, mais permet de modifier certains paramètres, comme l'option ignore_malformed.

### Ignorer les Erreurs de Mapping
Pour permettre l'insertion de documents même si certaines valeurs ne respectent pas le mapping (par exemple, `"NONE"` pour un champ numérique), activez l'option `ignore_malformed` :

```bash
curl --location --request PUT 'http://localhost:9200/microservice-logs/_settings' \
--data-raw '{
  "index.mapping.ignore_malformed": true
}'
```
Après cette modification, réessayez l'insertion avec `"port": "NONE"`, qui sera alors ignorée au lieu de provoquer une erreur.

## Exemples d'Insertion de Documents
### Cas d'Erreur : Insertion d'un Objet dans un Champ Texte
L'envoi d'un objet dans le champ `message` (défini en tant que texte) provoque une erreur :

```bash
curl --request POST 'http://localhost:9200/microservice-logs/_doc?pretty' \
--data-raw '{"timestamp": "2020-04-11T12:34:56.789Z", "service": "ABC", "host_ip": "10.0.2.15", "port": 12345, "message": {"data": {"received": "here"}}}'
```
Ce document échoue car Elasticsearch attend du texte pour `message`.

### Insertion Correcte : Séparer le Texte et l'Objet
Pour corriger cela, insérez le texte dans `message` et placez les données supplémentaires dans un autre champ (ici, `payload`) :

```bash
curl --request POST 'http://localhost:9200/microservice-logs/_doc?pretty' \
--data-raw '{"timestamp": "2020-04-11T12:34:56.789Z", "service": "ABC", "host_ip": "10.0.2.15", "port": 12345, "message": "Received...", "payload": {"data": {"received": "here"}}}'
```

## Modification des Limites de Mapping
Elasticsearch impose par défaut une limite de **1000** champs par index. Pour illustrer, nous créons un document avec 1001 champs :

```bash
thousandone_fields_json=$(echo {1..1001} | jq -Rn '( input | split(" ") ) as $nums | $nums[] | . as $key | [{key:($key|tostring), value:($key|tonumber)}] | from_entries' | jq -cs 'add')
```
Puis nous créons un index `big-objects` :

```bash
curl --location --request PUT '127.0.0.1:9200/big-objects'
```

L'insertion initiale échoue :

```bash
curl --request POST '127.0.0.1:9200/big-objects/_doc?pretty' \
--data-raw "$thousandone_fields_json"
```
Pour autoriser plus de champs, modifiez la limite :

```bash
curl --location --request PUT '127.0.0.1:9200/big-objects/_settings' \
--data-raw '{
  "index.mapping.total_fields.limit": 1001
}'
```
Ensuite, l'insertion réussit :

```bash
curl --request POST '127.0.0.1:9200/big-objects/_doc?pretty' \
--data-raw "$thousandone_fields_json"
```
Vous pouvez vérifier le contenu avec :

```bash
curl -XGET "127.0.0.1:9200/big-objects/_search?pretty"
```
## Visualiser le Mapping
Pour afficher le mapping complet de l'index `microservice-logs` :

```bash
curl --request GET '127.0.0.1:9200/microservice-logs/_mappings?pretty'
```

# 1.3. Foundations of Elasticsearch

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

# 1.4. Quizz Final Foundations of Elasticsearch

# Synthèse Quiz Elasticsearch

## 1. Contraintes fondamentales de REST
- **Client-Serveur** : Séparation claire entre le client et le serveur.
- **Sans état (Stateless)** : Le serveur ne conserve aucun état entre les requêtes.
- **Cacheabilité (Cacheable)** : Les réponses indiquent leur possibilité d'être mises en cache.
- **Interface Uniforme (Uniform Interface)** : Standardise l'interaction avec les ressources (identification, représentation, hypermédia, etc.).
- **Système en Couches (Layered System)** : Architecture pouvant être composée de plusieurs couches (proxy, load balancer, etc.).
- **Code à la Demande (Code on Demand)** *(optionnel)* : Permet d'envoyer du code (ex. JavaScript) pour étendre les fonctionnalités côté client.

---

## 2. Elasticsearch et REST
- **Méthode HTTP** : Indique l'action à effectuer sur la ressource (GET, POST, PUT, DELETE, etc.).
- **Connexion SSH** :
  - Utiliser un terminal ou une application SSH (PuTTY sur Windows, Terminal sur macOS, client SSH sur Linux).
  - Le port **22** doit être ouvert sur le serveur.
- **Import d'un Document** :
  - Utiliser la méthode `POST` ou `PUT` sur l'URL de l'index (exemple : `curl -X POST "http://localhost:9200/mon_index/_doc"`).
  - Ajouter l'en-tête `Content-Type: application/json`.
  - Fournir le document en JSON dans le corps de la requête (ex. : `-d '{ "champ": "valeur" }'`).

---

## 3. Index Inversé
- Permet de **mapper** les termes aux documents dans lesquels ils apparaissent.
- Facilite une **recherche en texte intégral** rapide en localisant efficacement les documents contenant les termes recherchés.

---

## 4. TF-IDF (Term Frequency - Inverse Document Frequency)
- Mesure l'**importance** d'un terme dans un document par rapport à l'ensemble du corpus.
- Un TF-IDF élevé indique que le terme est fréquent dans le document mais **rare** dans l'ensemble des documents.

---

## 5. Composants de l'Elastic Stack
- **Elasticsearch** : Moteur de recherche et d'analyse distribué.
- **Logstash** : Pipeline de collecte et de transformation des données.
- **Kibana** : Interface de visualisation et d'exploration des données.
- **Beats** : Agents légers pour la collecte des données (Filebeat, Metricbeat, etc.).
- **X-Pack** : Ensemble de fonctionnalités (sécurité, monitoring, alerting, machine learning).

---

## 6. Datatype Flattened dans Elasticsearch
- **Avantages** :
  - Évite l'explosion des mappings lorsque les clés ne sont pas connues à l'avance.
- **Limitations** :
  1. Support limité pour les requêtes complexes (absence de structure imbriquée).
  2. Augmentation potentielle de l'espace de stockage avec un grand nombre de clés uniques.
  3. Flexibilité réduite pour interroger individuellement les champs.
  4. Impact possible sur les performances d'indexation en cas de forte variabilité des clés.

---

## 7. Paramètres de Mapping et Stratégies
- **ignore_malformed** : Permet d'ignorer les champs malformés lors de l'indexation.
- **Désactivation du mapping dynamique** : Évite la création automatique de champs non souhaités.
- **Établir des directives claires** pour structurer les données (par exemple, pour les logs).

---

## 8. Champs Keyword vs. Text
- **Keyword** :
  - Utilisé pour des correspondances exactes.
  - Ne subit pas d'analyse (pas de tokenisation ni de stemming).
  - Idéal pour les identifiants, les tags ou les catégories.
- **Text** :
  - Utilisé pour la recherche en texte intégral.
  - Analyse du contenu (tokenisation, mise en minuscule, etc.).
  - Adapté aux longs textes.

---

## 9. Analyse de Texte : Tokenisation et Filtres
- **Tokenisation** : Découpage du texte en unités (tokens, mots).
- **Filtres** : Application de transformations sur les tokens (conversion en minuscules, suppression des stopwords, synonymes, etc.).

---

## 10. Requêtes de Proximité et Floues
- **Requête Fuzzy (Floue)** : Corrige les fautes de frappe et gère les variations d'orthographe.
- **match_phrase avec slop** : Permet de trouver des documents où les termes sont proches, même avec un ordre différent ou des mots supplémentaires.

---

## 11. search_as_you_type
- Améliore l'expérience utilisateur en fournissant des suggestions et des résultats **en temps réel** lors de la saisie de la requête.

---

## 12. Format de Requête JSON
- **Avantages** :
  - Évite les problèmes liés à l'encodage d'URL.
  - Plus lisible et maintenable.
  - Permet des requêtes complexes et imbriquées avec une logique booléenne.

---

## 13. Implémentation d'une Interface de Recherche
- **Configuration des mappings** : Définir correctement les types de champs et les analyseurs.
- **Mise en place de la pagination** : Utiliser `from` et `size` ou `search_after` pour gérer les ensembles de résultats volumineux.
- **Options supplémentaires** :
  - Intégrer `search_as_you_type` pour l'auto-complétion.
  - Utiliser des requêtes avancées (par exemple, `query_string`) selon les besoins.

# 2.1. Learn Data Integration and Visualization with Elasticsearch

https://github.com/packtpublishing/elasticsearch-7-and-elastic-stack---in-depth-and-hands-on-

# Vidéo 1 : Importing Data With a Script

Cette vidéo montre comment importer des données dans Elasticsearch à partir d'un script. L'idée est de télécharger et préparer un jeu de données, le convertir en JSON et enfin l'importer dans l'index "movies". Voici le processus complet :

1. **Installer unzip**  
   Installer l'outil `unzip` pour extraire les fichiers compressés.
   ```bash
   sudo apt install unzip
   ```
   
2. **Télécharger le fichier de données**  
Télécharger le dataset depuis GroupLens.

```bash
sudo wget http://files.grouplens.org/datasets/movielens/ml-latest-small.zip
```
3. **Extraire le fichier zip**  
Décompresser l'archive téléchargée.

```bash
unzip ml-latest-small.zip
```
4. **Télécharger le script Python**  
Télécharger le fichier Python qui va convertir le CSV en JSON.

```bash
sudo wget media.sundog-soft.com/es8/MoviesToJson.py
```
Voici le script Python utilisé :

```py
import csv
import re

csvfile = open('ml-latest-small/movies.csv', 'r')

reader = csv.DictReader(csvfile)
for movie in reader:
    print("{ \"create\" : { \"_index\": \"movies\", \"_id\" : \"" , movie['movieId'], "\" } }", sep='')
    title = re.sub(" \(.*\)$", "", re.sub('"', '', movie['title']))
    year = movie['title'][-5:-1]
    if (not year.isdigit()):
        year = "2016"
    genres = movie['genres'].split('|')
    print("{ \"id\": \"", movie['movieId'], "\", \"title\": \"", title, "\", \"year\":", year, ", \"genre\":[", end='', sep='')
    for genre in genres[:-1]:
        print("\"", genre, "\",", end='', sep='')
    print("\"", genres[-1], "\"", end='', sep='')
    print("] }")
```
5. **Exécuter le script et générer le fichier JSON**  
Lancer le script Python et rediriger la sortie vers un fichier JSON.

```bash
python3 MoviesToJson.py >> moremovies.json
```

6. **Supprimer l'index "movies" existant**  
Supprimer l'ancien index pour repartir d'une configuration propre.

```bash
curl -XDELETE 127.0.0.1:9200/movies
```

7. **Importer les films à partir du fichier JSON**  
Utiliser l'API Bulk pour importer les données depuis le fichier JSON généré.

```bash
curl -XPUT 127.0.0.1:9200/_bulk --data-binary @moremovies.json
```

8. **Afficher les films contenant "mary poppins"**
Vérifier l'importation en recherchant un film spécifique.

```bash
curl -XGET "127.0.0.1:9200/movies/_search?q=mary%20poppins&pretty"
```
***
Ce processus permet d'automatiser l'importation des données dans Elasticsearch en utilisant un script Python pour transformer le CSV en JSON, suivi d'une commande Bulk pour l'indexation. Chaque étape est conçue pour être simple et directe, facilitant ainsi la manipulation des données pour une utilisation ultérieure dans Elasticsearch.

# Vidéo 2 : Importing Data With Client Libraries

Ce tutoriel montre comment importer des données dans Elasticsearch en utilisant des bibliothèques clientes en Python. L'objectif est d'utiliser un script Python pour lire des fichiers CSV, créer des documents à partir des données et les indexer dans Elasticsearch.

## Étapes du Processus

1. **Installer python-pip**  
   Installer `pip3` pour pouvoir installer les packages Python.
   ```bash
   sudo apt install python3-pip
   ```
2. **Installer la bibliothèque Elasticsearch pour Python**  
Installer le package Elasticsearch pour Python.  
(Note : la commande indiquée est `sudo apt install python3-elasticsearch`, mais souvent on installe via pip avec `pip3 install elasticsearch`.)

   ```bash
   sudo apt install python3-elasticsearch
   ```
3. **Télécharger le script Python**  
Télécharger le script qui va lire les fichiers CSV et indexer les ratings dans Elasticsearch.

   ```bash
   sudo wget media.sundog-soft.com/es8/IndexRatings.py
   ```

```py
import csv
from collections import deque
import elasticsearch
from elasticsearch import helpers

def readMovies():
    csvfile = open('ml-latest-small/movies.csv', 'r', encoding="utf8")

    reader = csv.DictReader( csvfile )

    titleLookup = {}

    for movie in reader:
            titleLookup[movie['movieId']] = movie['title']

    return titleLookup

def readRatings():
    csvfile = open('ml-latest-small/ratings.csv', 'r', encoding="utf8")

    titleLookup = readMovies()

    reader = csv.DictReader( csvfile )
    for line in reader:
        rating = {}
        rating['user_id'] = int(line['userId'])
        rating['movie_id'] = int(line['movieId'])
        rating['title'] = titleLookup[line['movieId']]
        rating['rating'] = float(line['rating'])
        rating['timestamp'] = int(line['timestamp'])
        yield rating


es = elasticsearch.Elasticsearch(["http://127.0.0.1:9200"])

es.indices.delete(index="ratings",ignore=404)
deque(helpers.parallel_bulk(es,readRatings(),index="ratings", request_timeout=300), maxlen=0)
es.indices.refresh()
```


## Explication du Code Python
Le script effectue les actions suivantes :

* **Lecture des films :**  
La fonction `readMovies()` ouvre le fichier CSV `movies.csv` et crée un dictionnaire (`titleLookup`) qui associe chaque `movieId` au titre correspondant.  
* **Lecture des ratings :**  
La fonction `readRatings()` ouvre le fichier CSV `ratings.csv`, utilise le dictionnaire des titres obtenu précédemment, et pour chaque ligne crée un dictionnaire représentant une note, avec les clés :
  * `user_id` : identifiant de l'utilisateur (converti en entier)
  * `movie_id` : identifiant du film (converti en entier)
  * `title` : titre du film (récupéré via le dictionnaire)
  * `rating` : note (convertie en flottant)
  * `timestamp` : horodatage (converti en entier)  
  La fonction utilise `yield` pour renvoyer chaque document un par un, ce qui permet un traitement par flux (streaming).  
* **Connexion et Indexation dans Elasticsearch :**  
Le script crée une instance d'Elasticsearch, **supprime l'index `ratings` s'il existe**, puis utilise `helpers.parallel_bulk` pour indexer les documents de manière parallèle dans l'index `ratings`. Enfin, il rafraîchit l'index pour rendre les données immédiatement disponibles.

4. **Exécuter le script Python**  
Lancer le script pour indexer les données.

   ```bash
   python3 IndexRatings.py
   ```
5. **Vérifier les données indexées**  
Utiliser une requête GET pour afficher les données dans l'index ratings.

   ```bash
   curl -XGET 127.0.0.1:9200/ratings/_search?pretty
   ```
6. **Pourquoi on n'obtient pas toujours les mêmes films en réexécutant le script ?**  
Si on répète l'exécution du script et qu'on interroge l'index, l'ordre des documents retournés peut varier. Cela s'explique par plusieurs raisons :
   * **Ordre non déterministe par défaut :**  
Par défaut, une recherche dans Elasticsearch ne garantit pas l'ordre des documents si aucun tri explicite (`sort`) n'est spécifié. Les résultats peuvent donc apparaître dans un ordre différent à chaque requête.
   * **Indexation parallèle :**  
L'utilisation de `helpers.parallel_bulk` pour indexer les documents se fait en parallèle. Cela peut entraîner un ordre d'indexation non déterministe, influençant l'ordre de stockage des documents.
   * **Rafraîchissement de l'index :**  
Même après un rafraîchissement, l'ordre des documents dans l'index peut varier car il dépend de la manière dont Elasticsearch gère les shards et le tri par défaut (souvent basé sur la pertinence ou l'ordre d'insertion).

Ainsi, même si les mêmes documents sont indexés à chaque exécution, l'ordre de présentation lors d'une recherche sans tri explicite peut changer.

# Vidéo 3 : Importing Data with a Script

**Enoncé de l'exercice :**  
Écrire un script pour importer les données du fichier `tags.csv` du dataset `ml-latest-small` dans un nouvel index nommé "tags".

## 1. Création du Script

Ce script lit d'abord le fichier `movies.csv` pour créer un dictionnaire associant chaque `movieId` à son titre, puis lit le fichier `tags.csv` pour générer des documents enrichis (en ajoutant le titre du film) et les indexer dans Elasticsearch.

```py
import csv
from collections import deque
import elasticsearch
from elasticsearch import helpers

def readMovies():
    csvfile = open('ml-latest-small/movies.csv', 'r')
    reader = csv.DictReader(csvfile)
    titleLookup = {}
    for movie in reader:
        titleLookup[movie['movieId']] = movie['title']
    return titleLookup

def readTags():
    csvfile = open('ml-latest-small/tags.csv', 'r')
    titleLookup = readMovies()
    reader = csv.DictReader(csvfile)
    for line in reader:
        tag = {}
        tag['user_id'] = int(line['userId'])
        tag['movie_id'] = int(line['movieId'])
        tag['title'] = titleLookup[line['movieId']]
        tag['tag'] = line['tag']
        tag['timestamp'] = int(line['timestamp'])
        yield tag

es = elasticsearch.Elasticsearch()

es.indices.delete(index="tags", ignore=404)
deque(helpers.parallel_bulk(es, readTags(), index="tags"), maxlen=0)
es.indices.refresh()
```

2. Exécution du Script
Exécuter le script pour importer les données dans l'index "tags" :

```bash
python3 IndexTags.py
```
3. Affichage des Résultats sur Elasticsearch
Vérifier que l'importation a réussi en interrogeant l'index "tags" :

```bash
curl -XGET 127.0.0.1:9200/tags/_search?pretty
```
Ce script permet d'importer les données de `tags.csv` en enrichissant chaque enregistrement avec le titre correspondant (récupéré depuis `movies.csv`) et de les indexer dans Elasticsearch sous le nouvel index "tags".

# Vidéo 5 : Installing Logstash

Ce tutoriel montre comment installer et configurer Logstash pour ingérer un fichier de log dans Elasticsearch.

## 1. Télécharger un fichier de log pour l'exemple

On télécharge un fichier de log (par exemple, un fichier d'accès Apache) :

```bash
sudo wget media.sundog-soft.com/es/access_log
```
## 2. Télécharger et Installer Logstash
D'abord, on installe Java (nécessaire pour Logstash), puis on installe Logstash :

```bash
sudo apt install openjdk-8-jre-headless
sudo apt-get update && sudo apt-get install logstash
```
## 3. Modifier le Fichier de Configuration de Logstash
On édite le fichier de configuration de Logstash pour définir l'input, les filtres et l'output.

```bash
sudo nano /etc/logstash/conf.d/logstash.conf
```
Voici le contenu du fichier de configuration :

```conf
input {
    file {
        path => "/home/student/access_log"
        start_position => "beginning"
    }
}

filter {
    grok {
        match => { "message" => "%{COMBINEDAPACHELOG}" }
    }
    date {
        match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
    }
}

output {
    elasticsearch {
        hosts => ["localhost:9200"]
    }
    stdout {
        codec => rubydebug
    }
}
```
Ce fichier fait ce qui suit :

* Input : Lit le fichier de log spécifié en commençant au début.
* Filter : Utilise un filtre grok pour extraire des informations à partir du format de log Apache, puis un filtre date pour convertir le champ timestamp dans un format exploitable.
* Output : Envoie les données traitées vers Elasticsearch et affiche aussi les logs dans la console avec un codec lisible (rubydebug).


# Vidéo 6 : Running Logstash

Cette partie montre comment lancer Logstash pour traiter le fichier de log et indexer les données dans Elasticsearch.

## 1. Exécuter Logstash
On se place dans le répertoire de Logstash et on lance Logstash avec le fichier de configuration créé précédemment :

```bash
cd /usr/share/logstash/
sudo bin/logstash -f /etc/logstash/conf.d/logstash.conf
```
Les logs vont défiler dans la console pendant le traitement. Il faut attendre que le processus se termine, puis utiliser Ctrl+C pour quitter.

## 2. Vérifier l'Indexation dans Elasticsearch
Une fois Logstash terminé, on peut vérifier la création des index en listant tous les indices :

```bash
curl -XGET 127.0.0.1:9200/_cat/indices?v
```
Cette commande affiche un tableau récapitulatif de tous les indices présents dans Elasticsearch, ce qui permet de vérifier que l'index créé par Logstash (souvent nommé avec le préfixe .ds-logs-generic-default-...) a bien été créé.

Par exemple, pour rechercher les documents dans un index spécifique créé par Logstash, on peut exécuter :

```bash
curl -XGET '127.0.0.1:9200/.ds-logs-generic-default-2025.02.18-000001/_search?pretty'
```
Cette commande affiche les documents indexés dans l'index en question, permettant de vérifier que les logs ont bien été ingérés et structurés selon la configuration définie.

Ce tutoriel couvre l'installation, la configuration et l'exécution de Logstash, ainsi que la vérification de l'indexation dans Elasticsearch.

# Vidéo 7 : How to Export Data from MySQL to Elasticsearch with Logstash

Ce tutoriel explique comment exporter des données depuis MySQL vers Elasticsearch à l'aide de Logstash. L'objectif est de charger des données du dataset Movielens (ml-100k) dans MySQL, puis de les exploiter pour les transférer vers Elasticsearch via Logstash.

## 1. Installation de MySQL

Met à jour les dépôts et installe MySQL :

```bash
sudo apt-get update
sudo apt-get install mysql-server
```

## 2. Installation du Fichier de Données
Télécharge et décompresse l'archive du dataset ml-100k :

```bash
wget http://files.grouplens.org/datasets/movielens/ml-100k.zip
unzip ml-100k.zip
```
## 3. Travail avec MySQL
Lance MySQL avec l'option pour autoriser le chargement de fichiers locaux :

```bash
sudo mysql --local-infile=1 -u root -p
```
**Dans MySQL, exécute les commandes suivantes :**
* Créer la base de données :
```sql
CREATE DATABASE movielens;
```
* Créer la table movies :
```sql
CREATE TABLE movielens.movies (
    movieID INT PRIMARY KEY NOT NULL,
    title TEXT,
    releaseDate DATE
);
```
* Activer le chargement de fichiers locaux :
```sql
SET GLOBAL local_infile = true;
```
* Charger les données depuis le fichier ml-100k/u.item dans la table movies :
```sql
LOAD DATA LOCAL INFILE 'ml-100k/u.item'
INTO TABLE movielens.movies
CHARACTER SET latin1
FIELDS TERMINATED BY '|'
(movieID, title, @var3)
SET releaseDate = STR_TO_DATE(@var3, '%d-%M-%Y');
```
* Sélectionner quelques films pour vérifier l'importation :
```sql
USE movielens;
SELECT * FROM movies WHERE title LIKE 'Star%';
```
Le résultat affichera une liste de films dont le titre commence par "Star".

# Vidéo 8 : How to Connect MySQL to Elasticsearch Using Logstash
Cette section montre comment utiliser Logstash pour extraire des données depuis MySQL et les envoyer vers Elasticsearch. Logstash est un outil puissant pour collecter, transformer et charger des données depuis diverses sources vers Elasticsearch.

## 1. Télécharger le Connecteur MySQL
Télécharge le connecteur JDBC pour MySQL et décompresse-le :

```bash
wget https://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-j-9.2.0.zip
unzip mysql-connector-j-9.2.0.zip
```
## 2. Modifier le Fichier de Configuration de Logstash
Crée ou modifie le fichier de configuration Logstash :

```bash
sudo nano /etc/logstash/conf.d/mysql.conf
```
Ajoute le contenu suivant dans le fichier :

```conf
input {
    jdbc {
        jdbc_connection_string => "jdbc:mysql://localhost:3306/movielens"
        jdbc_user => "student"
        jdbc_password => "thib"
        jdbc_driver_library => "/home/student/mysql-connector-j-9.2.0/mysql-connector-j-9.2.0.jar"
        jdbc_driver_class => "com.mysql.jdbc.Driver"
        statement => "SELECT * FROM movies"
    }
}

output {
    stdout { codec => json_lines }
    elasticsearch {
        hosts => ["localhost:9200"]
        index => "movielens-sql"
    }
}
```
Ce fichier de configuration indique à Logstash :

* De se connecter à la base de données MySQL movielens en utilisant le connecteur JDBC.
* D'exécuter la requête SELECT * FROM movies pour extraire toutes les données de la table.
* D'envoyer les données extraites à Elasticsearch dans l'index movielens-sql tout en affichant les résultats dans la console (utile pour le debug).
## 3. Création du Compte Utilisateur MySQL
Connecte-toi à MySQL en tant que root pour créer un compte utilisateur qui sera utilisé par Logstash :

```bash
sudo mysql -uroot -p
```
Exécute les commandes SQL suivantes :

```sql
CREATE USER 'student'@'localhost' IDENTIFIED BY 'thib';
GRANT ALL PRIVILEGES ON *.* TO 'student'@'localhost';
FLUSH PRIVILEGES;
```
## 4. Lancer Logstash
Place-toi dans le répertoire de Logstash et lance Logstash avec le fichier de configuration créé :

```bash
cd /usr/share/logstash
sudo bin/logstash -f /etc/logstash/conf.d/mysql.conf
```
Logstash se connecte alors à MySQL, exécute la requête, et envoie les documents vers Elasticsearch. On peut voir les documents défiler dans la console, ce qui indique que le processus fonctionne correctement.

## 5. Vérifier l'Importation dans Elasticsearch
Pour vérifier que les données ont bien été exportées, interroge l'index movielens-sql :

```bash
curl -XGET 'localhost:9200/movielens-sql/_search?q=title:Star&pretty'
```
Cette commande affiche les documents dont le titre contient "Star", confirmant que les données ont été importées avec succès.

### Pourquoi Utiliser Logstash et Comment Ça Fonctionne ?
Logstash est utile car il permet de :

* Collecter des données depuis diverses sources (comme MySQL).
* Transformer ces données (par exemple, en exécutant des requêtes SQL et en les formatant en JSON).
* Charger les données dans Elasticsearch pour une recherche et une analyse efficaces.

Le fichier de configuration de Logstash (dans notre cas, mysql.conf) définit :

* L'input (la source des données, ici MySQL via JDBC).
* L'output (la destination, ici Elasticsearch et la console pour le débogage).

Cette approche offre une solution flexible et automatisée pour exporter des données depuis MySQL vers Elasticsearch, ce qui est particulièrement utile pour synchroniser et analyser des données stockées dans une base relationnelle.

# Vidéo 9 : Importing Comma Separated Values (CSV) Data with Logstash

Ce tutoriel montre comment importer un fichier CSV dans Elasticsearch à l'aide de Logstash. On va utiliser deux configurations différentes pour comparer le traitement et le format des documents indexés.

---

## 1. Importer le Fichier CSV

On crée un répertoire pour stocker les données CSV et on télécharge le fichier d'exemple.

```bash
mkdir -p /home/student/csv-data
cd /home/student/csv-data && { curl -O https://raw.githubusercontent.com/coralogix-resources/elk-course-samples/master/csv-schema-short-numerical.csv ; cd -; }
```
## 2. Importer le Fichier de Configuration (csv-read.conf)
On télécharge le fichier de configuration Logstash qui va lire le CSV.

```bash
sudo wget -P /etc/logstash/conf.d https://raw.githubusercontent.com/coralogix-resources/elk-course-samples/master/csv-read.conf
```
**Explication du Fichier de Configuration (csv-read.conf)**
Le fichier de configuration ci-dessous définit :

* **Input** :  
Lit le fichier CSV situé à /home/student/csv-data/csv-schema-short-numerical.csv.
  * **start_position** => `"beginning"` force Logstash à lire le fichier depuis le début.
  * **sincedb_path** => `"/dev/null"` empêche Logstash de sauvegarder l'état de lecture (utile pour les tests).
* **Filter** :  
Utilise le plugin csv pour parser le fichier CSV.
  * **separator** => `","` définit la virgule comme séparateur.
  * **skip_header** => `"true"` permet d'ignorer la première ligne (les en-têtes).
columns liste les noms des colonnes à attribuer aux champs du document.
* **Output** :  
Envoie les documents traités vers Elasticsearch dans l'index demo-csv et affiche également les résultats dans la console.

```conf
input {
  file {
    path => "/home/student/csv-data/csv-schema-short-numerical.csv"
    start_position => "beginning"
    sincedb_path => "/dev/null"
  }
}
filter {
  csv {
      separator => ","
      skip_header => "true"
      columns => ["id","timestamp","paymentType","name","gender","ip_address","purpose","country","age"]
  }
}
output {
   elasticsearch {
     hosts => "http://localhost:9200"
     index => "demo-csv"
  }

stdout {}
}
```
## 3. Lancer Logstash avec la Première Configuration et Vérifier l'Indexation
Lance Logstash avec le fichier de configuration téléchargé, puis quitte Logstash (Ctrl+C une fois le traitement terminé) et vérifie l'indexation dans Elasticsearch.

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/csv-read.conf
```
Après arrêt, vérifie les documents indexés :
```bash
curl -XGET 127.0.0.1:9200/demo-csv/_search?pretty
```
**Exemple de Document Indexé (Première Configuration)**
```json
{
  "_index" : "demo-csv",
  "_id" : "BACaGJUBwxJnzEVAgiVt",
  "_score" : 1.0,
  "_source" : {
    "message" : "4,2019-07-05T22:58:10Z,Mastercard,Thornie Harbor,Male,196.160.55.198,Toys,Poland,51\r",
    "timestamp" : "2019-07-05T22:58:10Z",
    "id" : "4",
    "gender" : "Male",
    "log" : {
      "file" : {
        "path" : "/home/student/csv-data/csv-schema-short-numerical.csv"
      }
    },
    "country" : "Poland",
    "purpose" : "Toys",
    "ip_address" : "196.160.55.198",
    "@version" : "1",
    "@timestamp" : "2025-02-18T10:28:53.682592423Z",
    "age" : "51",
    "paymentType" : "Mastercard",
    "event" : {
      "original" : "4,2019-07-05T22:58:10Z,Mastercard,Thornie Harbor,Male,196.160.55.198,Toys,Poland,51\r"
    },
    "name" : "Thornie Harbor",
    "host" : {
      "name" : "es8"
    }
  }
}
```
Ce document inclut de nombreux champs (par exemple, message, @timestamp, etc.) qui proviennent directement du CSV et du processus d'indexation.

## 4. Télécharger un Nouveau Fichier de Configuration (csv-read-drop.conf)
On télécharge une seconde configuration Logstash qui vise à nettoyer le document en supprimant certains champs inutiles et en convertissant le champ age en entier.

```bash
sudo wget -P /etc/logstash/conf.d https://raw.githubusercontent.com/coralogix-resources/elk-course-samples/master/csv-read-drop.conf
```
**Contenu du Fichier de Configuration (csv-read-drop.conf)**
```conf
input {
  file {
    path => "/home/student/csv-data/csv-schema-short-numerical.csv"
    start_position => "beginning"
    sincedb_path => "/dev/null"
  }
}
filter {
  csv {
      separator => ","
      skip_header => "true"
      columns => ["id","timestamp","paymentType","name","gender","ip_address","purpose","country","age"]
  }
  mutate {
      convert => {
          age => "integer"
      }
      remove_field => ["message","@timestamp","path","host","@version"]
  }
}
output {
   elasticsearch {
     hosts => "http://localhost:9200"
     index => "demo-csv-drop"
  }
  stdout {}
}
```
### Différence avec la Première Configuration
* **Conversion de Type :**  
Le plugin mutate convertit le champ age en entier, ce qui permet un traitement numérique (par exemple, pour des agrégations ou des tris).

* **Nettoyage des Champs :**  
Certains champs inutiles (message, @timestamp, path, host, @version) sont supprimés pour simplifier le document.
Cela rend le document plus propre et mieux structuré pour l'analyse.

Ces modifications permettent d'avoir un index final plus épuré et mieux adapté aux analyses futures.

## 5. Lancer Logstash avec la Nouvelle Configuration et Vérifier l'Indexation
Lance Logstash avec le nouveau fichier de configuration :

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/csv-read-drop.conf
```
Après arrêt, vérifie les documents indexés dans l'index demo-csv-drop :

```bash
curl -XGET 127.0.0.1:9200/demo-csv-drop/_search?pretty
```
**Exemple de Document Indexé (Deuxième Configuration)**
```json
{
  "_index" : "demo-csv-drop",
  "_id" : "BgCiGJUBwxJnzEVAhyWC",
  "_score" : 1.0,
  "_source" : {
    "purpose" : "Computers",
    "event" : {
      "original" : "3,2019-10-07T03:52:52Z,Amex,Michaella Gerrietz,Female,208.21.209.84,Computers,Thailand,32\r"
    },
    "gender" : "Female",
    "ip_address" : "208.21.209.84",
    "log" : {
      "file" : {
        "path" : "/home/student/csv-data/csv-schema-short-numerical.csv"
      }
    },
    "timestamp" : "2019-10-07T03:52:52Z",
    "name" : "Michaella Gerrietz",
    "id" : "3",
    "country" : "Thailand",
    "age" : 32,
    "paymentType" : "Amex"
  }
}
```
### Comparaison
Le document issu de la seconde configuration ne contient pas de champs superflus et présente le champ age converti en entier. Cette version est généralement préférable pour des analyses et des agrégations, car elle est plus propre et plus facile à manipuler.

## 6. Vérification Finale
Pour afficher la structure du mapping du champ age dans l'index demo-csv-drop :

```bash
curl -XGET 127.0.0.1:9200/demo-csv-drop/_mapping/field/age?pretty
```
Ce tutoriel montre comment importer des données CSV avec Logstash et comment utiliser deux configurations différentes :

* La première configuration indexe les données directement avec de nombreux champs.
* La deuxième configuration utilise un filtre mutate pour convertir et nettoyer le document, ce qui produit un index plus adapté à l'analyse.

--- 

Ces étapes permettent de comprendre comment Logstash peut transformer les données en cours d'importation pour répondre aux besoins d'analyse dans Elasticsearch.

# Vidéo 10 : Importing JavaScript Object Notation (JSON) Data with Logstash

Ce tutoriel montre comment importer des données JSON dans Elasticsearch à l'aide de Logstash. On va utiliser plusieurs configurations pour démontrer différentes transformations et nettoyages des données.

---

## 1. Télécharger un Fichier de Log JSON

Créer un répertoire pour les données JSON et télécharger un fichier d'exemple :

```bash
mkdir json-data
wget http://media.sundog-soft.com/es/sample-json.log
```
## 2. Créer un Fichier de Configuration Logstash pour le Fichier JSON
Se placer dans le répertoire de configuration de Logstash et créer un fichier de configuration :

```bash
cd /etc/logstash/conf.d
sudo nano json-read.conf
```
**Contenu de json-read.conf**  
```conf
input {
    file {
        start_position => "beginning"
        path => "/home/student/json-data/sample-json.log"
        sincedb_path => "/dev/null"
    }
}

filter {
    json {
        source => "message"
    }
}

output {
    elasticsearch {
        hosts => "http://localhost:9200"
        index => "demo-json"
    }
    stdout {}
}
```
### Explication :

* Input : Lit le fichier /home/student/json-data/sample-json.log dès le début et n'utilise pas de fichier sincedb (pour lire le fichier à chaque exécution).
* Filter : Utilise le plugin json pour parser le champ message et convertir la chaîne JSON en un objet.
* Output : Envoie les documents dans Elasticsearch dans l'index demo-json et affiche les documents dans la console.
## 3. Lancer Logstash et Vérifier dans Elasticsearch
Exécuter Logstash avec le fichier de configuration, puis vérifier l'importation avec Elasticsearch :

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/json-read.conf
```
Après avoir quitté Logstash (Ctrl+C), vérifier avec :

```bash
curl -XGET 127.0.0.1:9200/demo-json/_search?pretty
```
## 4. Modification du Fichier de Configuration : json-drop.conf
Télécharger une nouvelle configuration qui va, en plus de parser le JSON, supprimer certains champs et conditionnellement éliminer les documents :

```bash
sudo cp json-read.conf json-drop.conf
sudo nano json-drop.conf
```
### Contenu de json-drop.conf
```conf
input {
    file {
        start_position => "beginning"
        path => "/home/student/json-data/sample-json.log"
        sincedb_path => "/dev/null"
    }
}

filter {
    json {
        source => "message"
    }

    if [paymentType] == "Mastercard" {
        drop {}
    }
    mutate {
        remove_field => ["message", "@timestamp", "path", "host", "@version"]
    }
}

output {
    elasticsearch {
        hosts => "http://localhost:9200"
        index => "demo-json-drop"
    }
    stdout {}
}
```
### Différence par rapport à la première configuration :

* Condition de drop : Si le champ paymentType est égal à "Mastercard", le document est supprimé.
* Mutate : Supprime des champs superflus (message, @timestamp, path, host, @version) pour obtenir des documents plus épurés.

Ces changements produisent un index (demo-json-drop) avec des documents plus structurés et sans les enregistrements indésirables.

## 5. Lancer Logstash avec la Nouvelle Configuration et Vérifier
Lancer Logstash :
```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/json-drop.conf
```
Puis vérifier dans Elasticsearch :

```bash
curl -XGET 127.0.0.1:9200/demo-json-drop/_search?pretty
```
**Comparaison :**  
Le document indexé dans demo-json-drop est plus épuré (les champs inutiles sont supprimés) et certains documents (ceux avec paymentType "Mastercard") sont exclus, contrairement à la première configuration.

## 6. Nouveau Fichier de Log pour Splitter des Données
Télécharger un nouveau fichier de log JSON qui contient des champs complexes :

```bash
cd ~/json-data
wget http://media.sundog-soft.com/es/sample-json-split.log
```
## 7. Nouveau Fichier de Configuration : json-split.conf
Créer un nouveau fichier de configuration pour traiter le fichier sample-json-split.log :

```bash
cd /etc/logstash/conf.d/
sudo nano json-split.conf
```
### Contenu de json-split.conf
```conf
input {
    file {
        #type => "json"
        start_position => "beginning"
        path => "/home/student/json-data/sample-json-split.log"
        sincedb_path => "/dev/null"
    }
}

filter {
    json {
        source => "message"
    }
    split {
        field => "[pastEvents]"
    }
    mutate {
        remove_field => ["message", "@timestamp", "path", "host", "@version"]
    }
}

output {
    elasticsearch {
        hosts => "http://localhost:9200"
        index => "demo-json-split"
    }
    stdout {}
}
```
### Explication :

* Split Filter : Découpe le champ pastEvents pour créer un document par événement, facilitant ainsi l'analyse des événements passés.
* Mutate : Nettoie le document en supprimant les champs superflus.
## 8. Lancer Logstash avec json-split.conf et Vérifier
Exécuter Logstash :
```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/json-split.conf
```
Puis vérifier l'index demo-json-split :
```bash
curl -XGET 127.0.0.1:9200/demo-json-split/_search?pretty
```
## 9. Nouvelle Version Structurée : json-split-structured.conf
Pour améliorer la structuration des données, on crée une nouvelle configuration basée sur `json-split.conf` qui extrait certaines valeurs des événements splittés et les place en tant que champs de haut niveau.

```bash
sudo cp json-split.conf json-split-structured.conf
sudo nano json-split-structured.conf
```
## Contenu de json-split-structured.conf
```conf
input {
    file {
        #type => "json"
        start_position => "beginning"
        path => "/home/student/json-data/sample-json-split.log"
        sincedb_path => "/dev/null"
    }
}

filter {
    json {
        source => "message"
    }
    split {
        field => "[pastEvents]"
    }
    mutate {
        add_field => {
            "eventId" => "%{[pastEvents][eventId]}"
            "transactionId" => "%{[pastEvents][transactionId]}"
        }
        remove_field => ["message", "@timestamp", "path", "host", "@version", "pastEvents"]
    }
}

output {
    elasticsearch {
        hosts => "http://localhost:9200"
        index => "demo-json-split-structured"
    }
    stdout {}
}
```
### Différence avec json-split.conf :

* Extraction et Structuration : Le plugin mutate ajoute les champs eventId et transactionId extraits de pastEvents au niveau supérieur du document.
* Nettoyage : Supprime le champ pastEvents pour éviter la redondance et obtenir un document plus structuré.
Cette version produit des documents plus clairs et directement utilisables pour l'analyse, comme le montre l'exemple ci-dessous :

```json
"_source" : {
  "id" : 5,
  "timestamp" : "2020-02-18T12:27:35Z",
  "eventId" : "10",
  "transactionId" : "55154-3330",
  "event" : {
    "original" : "{\"id\":5,\"timestamp\":\"2020-02-18T12:27:35Z\",\"paymentType\":\"Visa\",\"name\":\"Betteanne Diament\",\"gender\":\"Female\",\"ip_address\":\"159.148.102.98\",\"purpose\":\"Computers\",\"country\":\"Brazil\",\"pastEvents\":[{\"eventId\":9,\"transactionId\":\"76436-101\"},{\"eventId\":10,\"transactionId\":\"55154-3330\"}],\"age\":41}"
  },
  "gender" : "Female",
  "country" : "Brazil",
  "log" : {
    "file" : {
      "path" : "/home/student/json-data/sample-json-split.log"
    }
  },
  "name" : "Betteanne Diament",
  "paymentType" : "Visa",
  "purpose" : "Computers",
  "age" : 41,
  "ip_address" : "159.148.102.98"
}
```
## 10. Lancer Logstash avec la Nouvelle Configuration Structurée et Vérifier
Lancer Logstash :

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/json-split-structured.conf
```
Vérifier l'index dans Elasticsearch :

```bash
curl -XGET 127.0.0.1:9200/demo-json-split-structured/_search?pretty
```
Ce tutoriel montre comment importer des données JSON avec Logstash en utilisant différentes configurations pour :

* Parser des fichiers JSON simples.
* Nettoyer et transformer les données avec des conditions (drop).
* Splitter des champs complexes pour indexer plusieurs documents.
* Structurer les données en extrayant et en remplaçant des sous-champs par des champs de haut niveau.

---

Ces étapes permettent d'adapter le format des données importées pour répondre aux besoins d'analyse dans Elasticsearch.

# Vidéo 12 : Parsing and Filtering Logstash with Grok

Ce tutoriel présente l'utilisation du plugin **grok** dans Logstash pour parser et filtrer des logs non structurés. Grok permet de transformer des chaînes de caractères en champs structurés à l'aide de motifs (patterns) prédéfinis. Pour plus d'informations et pour tester vos propres patterns, consultez :
- [Documentation Grok de Logstash](https://www.elastic.co/guide/en/logstash/current/plugins-filters-grok.html)
- [Grok Debugger](https://grokdebugger.com/)

---

## 1. Création de l'Environnement et Téléchargement de Log

On crée un répertoire pour les exemples de grok, télécharge un fichier de log d'exemple et un fichier de configuration de Logstash.

```bash
mkdir -p /home/student/03-grok-examples
cd /home/student/03-grok-examples
wget http://media.sundog-soft.com/es/sample.log
wget http://media.sundog-soft.com/es/grok-example.conf
sudo mv grok-example.conf /etc/logstash/conf.d/
```
## 2. Fichier de Configuration Initial (grok-example.conf)
Le fichier de configuration ci-dessous utilise grok pour tenter de parser chaque ligne du fichier de log en extrayant trois champs :

* **time** (basé sur un pattern TIMESTAMP_ISO8601)
* **logLevel** (niveau de log, par exemple INFO, ERROR)
* **logMessage** (le reste du message)
```conf
input {
  file {
    path => "/home/student/03-grok-examples/sample.log"
    start_position => "beginning"
    sincedb_path => "/dev/null"
  }
}
filter {
  grok {
    match => { "message" => ['%{TIMESTAMP_ISO8601:time} %{LOGLEVEL:logLevel} %{GREEDYDATA:logMessage}'] }
  }
}
output {
   elasticsearch {
     hosts => "http://localhost:9200"
     index => "demo-grok"
  }
  stdout {}
}
```
## 3. Exécution et Résultats avec la Première Configuration
Lancer Logstash avec cette configuration :

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/grok-example.conf
```
Puis, vérifier le contenu de l'index :

```bash
curl -XGET '127.0.0.1:9200/demo-grok/_search?pretty' -d '{
  "_source": [
    "logLevel",
    "time",
    "logMessage"
  ]
}'
```
Si l'on modifie le fichier `sample.log` en ajoutant par exemple la ligne :

```sql
55.12.32.134 GET /user/id/properties
```

et que l'on relance Logstash après avoir supprimé l'index :

```bash
curl -XDELETE 'http://localhost:9200/demo-grok'
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/grok-example.conf
curl -XGET '127.0.0.1:9200/demo-grok/_search?pretty' -d '{}'
```
Le document retourné peut ressembler à :

```json
{
  "_index" : "demo-grok",
  "_id" : "KgAwGZUBwxJnzEVAnyUn",
  "_score" : 1.0,
  "_source" : {
    "@timestamp" : "2025-02-18T13:12:51.428397076Z",
    "message" : "55.12.32.134 GET /user/id/properties",
    "event" : {
      "original" : "55.12.32.134 GET /user/id/properties"
    },
    "host" : {
      "name" : "es8"
    },
    "log" : {
      "file" : {
        "path" : "/home/student/03-grok-examples/sample.log"
      }
    },
    "@version" : "1",
    "tags" : [
      "_grokparsefailure"
    ]
  }
}
```
Ici, l'étiquette `_grokparsefailure` indique que le pattern défini n'a pas pu matcher la ligne du log.

## 4. Exemple 2 : Utilisation de Plusieurs Patterns
On télécharge une nouvelle configuration qui fournit plusieurs motifs pour matcher différents formats de logs :

```bash
wget http://media.sundog-soft.com/es/grok-example-02.conf
sudo mv grok-example-02.conf /etc/logstash/conf.d/
cd /etc/logstash/conf.d/
```
### Contenu de grok-example-02.conf
```conf
input {
  file {
    path => "/home/student/03-grok-examples/sample.log"
    start_position => "beginning"
    sincedb_path => "/dev/null"
  }
}
filter {
  grok {
    match => { "message" => [
              '%{TIMESTAMP_ISO8601:time} %{LOGLEVEL:logLevel} %{GREEDYDATA:logMessage}',
              '%{IP:clientIP} %{WORD:httpMethod} %{URIPATH:url}'
              ] }
  }
}
output {
   elasticsearch {
     hosts => "http://localhost:9200"
     index => "demo-grok-multiple"
  }
  stdout {}
}
```

Cette configuration :

* Utilise deux patterns dans le filtre grok. Le deuxième pattern permet d'extraire des champs comme `clientIP`, `httpMethod` et `url` lorsque le log est de type `"IP HTTP_METHOD URL"`.
* Permet ainsi de traiter correctement les logs qui ne correspondent pas au premier pattern.

## 5. Exécution et Résultats avec la Deuxième Configuration
Lancer Logstash avec la nouvelle configuration :

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/grok-example-02.conf
```
Puis, vérifier le contenu de l'index :

```bash
curl -XGET '127.0.0.1:9200/demo-grok-multiple/_search?pretty' -d '{
  "_source": {
    "excludes": [
      "@timestamp",
      "host",
      "path"
    ]
  }
}'
```
Le document retourné devrait ressembler à :

```json
{
  "_index" : "demo-grok-multiple",
  "_id" : "MwA2GZUBwxJnzEVAtiXG",
  "_score" : 1.0,
  "_source" : {
    "message" : "55.12.32.134 GET /user/id/properties",
    "event" : {
      "original" : "55.12.32.134 GET /user/id/properties"
    },
    "url" : "/user/id/properties",
    "httpMethod" : "GET",
    "@version" : "1",
    "log" : {
      "file" : {
        "path" : "/home/student/03-grok-examples/sample.log"
      }
    },
    "clientIP" : "55.12.32.134"
  }
}
```

### Différence avec le premier exemple :

* Dans la première configuration, la ligne n'était pas correctement parsée, entraînant le tag _grokparsefailure.
* Dans la deuxième configuration, grâce à l'ajout de plusieurs patterns, le log est correctement analysé et les champs clientIP, httpMethod et url sont extraits, ce qui améliore la qualité et la structure des données indexées.

---

Ce tutoriel montre comment grok peut être utilisé dans Logstash pour transformer des logs non structurés en données structurées. L'utilisation de plusieurs patterns permet d'augmenter la robustesse du parsing et d'éviter les erreurs de type _grokparsefailure.

# Vidéo 13 : Logstash Grok Examples for Common Log Formats

Ce tutoriel présente des exemples de configuration Grok pour parser des logs communs, comme les logs Nginx. On utilise un dépôt Git pour récupérer les configurations et suivre les commandes indiquées sur l'URL suivante (à conserver dans la doc) :
- [http://media.sundog-soft.com/es/grok.txt](http://media.sundog-soft.com/es/grok.txt)

---

## 1. Installation de Git et Récupération des Configurations

```bash
sudo apt update && sudo apt install git
sudo git clone https://github.com/coralogix-resources/logstash.git /etc/logstash/conf.d/logstash
```
Suivre les commandes sur l'URL indiquée pour compléter l'installation.

## 2. Utilisation du Grok Debugger
Le grok pattern suivant est utilisé pour parser un log d'accès Nginx :

```css
%{IPORHOST:remote_ip} - %{DATA:user_name} \[%{HTTPDATE:access_time}\] \"%{WORD:http_method} %{DATA:url} HTTP/%{NUMBER:http_version}\" %{NUMBER:response_code} %{NUMBER:body_sent_bytes} \"%{DATA:referrer}\" \"%{DATA:agent}\"
```
Exemple de log à tester :

```swift
73.44.199.53 - - [01/Jun/2020:15:49:10 +0000] "GET /blog/join-in-mongodb/?relatedposts=1 HTTP/1.1" 200 131 "https://www.techstuds.com/blog/join-in-mongodb/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/83.0.4103.61 Safari/537.36"
```
Et l'output attendu est :

```json
[
  {
    "remote_ip": "73.44.199.53",
    "user_name": "-",
    "access_time": "01/Jun/2020:15:49:10 +0000",
    "http_method": "GET",
    "url": "/blog/join-in-mongodb/?relatedposts=1",
    "http_version": 1.1,
    "response_code": 200,
    "body_sent_bytes": 131,
    "referrer": "https://www.techstuds.com/blog/join-in-mongodb/",
    "agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/83.0.4103.61 Safari/537.36"
  }
]
```
## 3. Lancement de Logstash avec la Configuration Nginx
Lancer Logstash avec la configuration fournie pour Nginx :

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/logstash/nginx/nginx-access-final.conf
```
## 4. Vérification dans Elasticsearch
Afficher les logs indexés en excluant les documents avec le tag _grokparsefailure :

```bash
curl -XGET "http://localhost:9200/nginx-access-logs-02/_search?pretty" -d'{
  "size": 1, 
  "track_total_hits": true,
  "query": {
    "bool": {
      "must_not": [
        {
          "term": {
            "tags.keyword": "_grokparsefailure"
          }
        }
      ]
    }
  }
}'
```
Le résultat attendu affiche des logs correctement parsés, par exemple :

```json
{
  "took" : 103,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 995,
      "relation" : "eq"
    },
    "max_score" : 0.0,
    "hits" : [
      {
        "_index" : "nginx-access-logs-02",
        "_id" : "WgBUGZUBwxJnzEVAwiV2",
        "_score" : 0.0,
        "_source" : {
          "http_method" : "GET",
          "url" : "/assets/img/company.jpg",
          "@version" : "1",
          "access_time" : "01/Jun/2020:06:35:23 +0000",
          "event" : {
            "original" : "69.5.90.115 - - [01/Jun/2020:06:35:23 +0000] \"GET /assets/img/company.jpg HTTP/1.1\" 200 67814 \"https://www.techstuds.com/\" \"Mozilla/5.0 (Linux; Android 6.0.1; Redmi Note 3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/81.0.4044.138 Mobile Safari/537.36\""
          },
          "user_name" : "-",
          "response_code" : "200",
          "http_version" : "1.1",
          "referrer" : "https://www.techstuds.com/",
          "agent" : "Mozilla/5.0 (Linux; Android 6.0.1; Redmi Note 3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/81.0.4044.138 Mobile Safari/537.36",
          "log" : {
            "file" : {
              "path" : "/etc/logstash/conf.d/logstash/nginx/access.log"
            }
          },
          "host" : {
            "name" : "es8"
          },
          "remote_ip" : "69.5.90.115",
          "@timestamp" : "2025-02-18T13:52:19.074889261Z",
          "body_sent_bytes" : "67814",
          "read_timestamp" : "2025-02-18T13:52:19.074889261Z"
        }
      }
    ]
  }
}
```
## 5. Changement de Fichier avec iis-final-working.conf
Pour parser des logs IIS, on lance Logstash avec une configuration différente :

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/logstash/iis/iis-final-working.conf
```

Puis, on vérifie l'indexation avec Elasticsearch :
```bash
curl -XGET "http://localhost:9200/iis-log/_search?pretty" -d'{
  "size": 1, 
  "track_total_hits": true,
  "query": {
    "bool": {
      "must_not": [
        {
          "term": {
            "tags.keyword": "_grokparsefailure"
          }
        }
      ]
    }
  }
}'
```
### Explication de la Différence :

* La configuration pour Nginx (voir étapes précédentes) est adaptée aux logs d'accès Nginx, avec des patterns pour extraire l'IP, la méthode HTTP, etc.
  
* La configuration `iis-final-working.conf` est adaptée aux logs IIS, avec des patterns différents pour correspondre au format spécifique des logs IIS.
  
* Le fait d'utiliser la configuration correcte pour chaque type de log permet d'éviter les erreurs `_grokparsefailure` et d'obtenir des données structurées et précises dans Elasticsearch.

--- 
Ce tutoriel montre comment utiliser grok avec Logstash pour parser divers formats de logs en adaptant les patterns grok selon le format des logs. Les configurations pour Nginx et IIS illustrent comment ajuster les règles de parsing pour obtenir des données structurées et exploitables dans Elasticsearch.

Et ainsi de suite pour :  
* IIS LOGS
* MONGODB LOGS
* USER AGENT MAPPING AND IP TO GEO LOCATION MAPPING IN LOGS
* ELASTICSEARCH LOGS
* ELASTICSEARCH SLOW LOGS
* AWS ELASTIC LOAD BALANCER
* AWS APPLICATION LOAD BALANCER
* AWS CLOUDFRONT

# Vidéo 14 : Logstash Input Plug-Ins - Part 1 : Heartbeat

Ce tutoriel montre l'utilisation du plug-in **heartbeat** dans Logstash. Heartbeat est un input qui envoie régulièrement un message (par exemple, "ok") à intervalle fixe, ce qui permet de surveiller la disponibilité d'un système ou simplement de tester la chaîne de traitement des événements dans Logstash.

---

## 1. Installation du Plug-In Heartbeat

On clone le dépôt contenant les plug-ins d'input Logstash :

```bash
sudo git clone https://github.com/coralogix-resources/logstash-input-plugins.git /etc/logstash/conf.d/logstash-input-plugins
```
## 2. Configuration du Fichier de Logstash (heartbeat.conf)
Dans le fichier de configuration, le plug-in heartbeat est utilisé pour générer un message "ok" toutes les 5 secondes, avec le type "heartbeat". La sortie est dirigée vers Elasticsearch dans l'index "heartbeat", et également affichée sur la console.

```conf
input {
  heartbeat {
    message => "ok"
    interval => 5
    type => "heartbeat"
  }
}

output {
  if [type] == "heartbeat" {
    elasticsearch {
      hosts => "http://localhost:9200"
      index => "heartbeat"
    }
  }
  stdout {
    codec => "rubydebug"
  }
}
```
### Explication :

* Input :
Le plug-in heartbeat envoie un message "ok" toutes les 5 secondes et définit le champ type à "heartbeat".
* Output :
Si le type est "heartbeat", le message est envoyé vers Elasticsearch dans l'index "heartbeat". Il est aussi affiché dans la console grâce au codec rubydebug.
## 3. Exécution et Vérification
Pour lancer Logstash avec cette configuration et vérifier l'importation dans Elasticsearch, exécutez :

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/logstash-input-plugins/heartbeat/heartbeat.conf
```
Ensuite, vérifiez les documents dans Elasticsearch avec :

```bash
curl -XGET 127.0.0.1:9200/heartbeat/_search?pretty -d '{"size": 1}'
```
Le retour attendu ressemble à :

```json
{
  "took" : 28,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 10,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "heartbeat",
        "_id" : "qwBzGZUBwxJnzEVANSkI",
        "_score" : 1.0,
        "_source" : {
          "message" : "ok",
          "@version" : "1",
          "@timestamp" : "2025-02-18T14:25:35.180531288Z",
          "host" : {
            "name" : "es8"
          },
          "type" : "heartbeat"
        }
      }
    ]
  }
}
```
--- 
Ce résultat montre que le message "ok" est bien généré et indexé, confirmant que le plug-in Heartbeat fonctionne correctement.

# Vidéo 15 : Logstash Input Plug-Ins - Parts 2: Generator Input and Dead Letter Queue

Ce tutoriel présente deux concepts importants dans Logstash :
- **Generator Input Plugin**
- **Dead Letter Queue (DLQ)**

Ces outils sont très utiles pour tester et assurer la fiabilité du pipeline de traitement.

---

## Generator Input Plugin

Le **generator** est un plug-in d'entrée qui permet de générer des événements synthétiques de manière répétitive.  
On l'utilise notamment pour :
- Simuler des flux de données en continu pour tester et déboguer le pipeline.
- Vérifier le fonctionnement des filtres et des sorties sans dépendre d'une source de données externe.

Exécution de Logstash avec le plug-in generator :

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/logstash-input-plugins/generator/generator.conf
curl -XGET 127.0.0.1:9200/generator/_search?pretty -d '{"size": 1}'
```
Exemple de retour :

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
    "total" : {
      "value" : 7126,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "generator",
        "_id" : "kQB6GZUBwxJnzEVA4C_5",
        "_score" : 1.0,
        "_source" : {
          "@timestamp" : "2025-02-18T14:33:56.869460925Z",
          "host" : {
            "name" : "es8"
          },
          "last_name" : "Tarn",
          "gender" : "Male",
          "email" : "ftarn0@go.com",
          "@version" : "1",
          "id" : 1,
          "event" : {
            "original" : "{\"id\": 1,\"first_name\": \"Ford\",\"last_name\": \"Tarn\",\"email\": \"ftarn0@go.com\",\"gender\": \"Male\",\"ip_address\": \"112.29.200.6\"}",
            "sequence" : 750
          },
          "first_name" : "Ford",
          "ip_address" : "112.29.200.6"
        }
      }
    ]
  }
}
```
### Dead Letter Queue (DLQ)
Le **Dead Letter Queue** est une fonctionnalité de Logstash qui capture les événements qui échouent lors du traitement (par exemple, à cause d'erreurs de parsing ou de transformation).
Elle est utile pour :
* Diagnostiquer les problèmes dans le pipeline.
* Retenter le traitement des événements problématiques ou les analyser séparément.

Pour activer et configurer le DLQ, on procède ainsi :

**1. Créer un répertoire pour stocker les messages de la DLQ et ajuster les permissions :**
```bash
mkdir /home/student/dlq
sudo chown -R logstash:logstash /home/student/dlq
```
2. **Modifier le fichier de configuration Logstash (/etc/logstash/logstash.yml) pour activer le DLQ :** 
```yml
dead_letter_queue.enable : true
path.dead_letter_queue: /home/student/dlq
```
3. Exécuter Logstash avec un fichier de configuration destiné à l'ingestion via DLQ :
```bash
sudo /usr/share/logstash/bin/logstash --path.settings /etc/logstash -f /etc/logstash/conf.d/logstash-input-plugins/dead-letter-queue/dlq-data-01-ingest.conf
```
Puis, vérifier le nombre d’événements dans l’index DLQ :

```bash
curl -XGET 127.0.0.1:9200/dlq-sample-data/_search?pretty=true -d '{"track_total_hits": true, "size": 0}'
```
Exemple de retour :

```json
{
  "took" : 46,
  "timed_out" : false,
  "terminated_early" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 10,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [ ]
  }
}
```
4. Ensuite, lancer Logstash avec une configuration qui utilise le DLQ :
```bash
sudo /usr/share/logstash/bin/logstash --path.settings /etc/logstash -f /etc/logstash/conf.d/logstash-input-plugins/dead-letter-queue/dlq.conf
curl -XGET 127.0.0.1:9200/dlq-01/_search?pretty=true -d '{"size": 1}'
```
Exemple de retour :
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
    "total" : {
      "value" : 10,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "dlq-01",
        "_id" : "ogCQGZUBwxJnzEVAnkXO",
        "_score" : 1.0,
        "_source" : {
          "full_name" : "Gayle Terrell",
          "log" : {
            "file" : {
              "path" : "/etc/logstash/conf.d/logstash-input-plugins/dead-letter-queue/sample-data-dlq.json"
            }
          },
          "host" : {
            "name" : "es8"
          },
          "message" : "{\"age\":true,\"full_name\":\"Gayle Terrell\",\"gender\":\"Female\"}",
          "@timestamp" : "2025-02-18T14:51:13.966799615Z",
          "gender" : "Female",
          "@version" : "1",
          "age" : true,
          "event" : {
            "original" : "{\"age\":true,\"full_name\":\"Gayle Terrell\",\"gender\":\"Female\"}"
          }
        }
      }
    ]
  }
}
```
### Récapitulatif
* **Generator Input Plugin :**  
Permet de générer des événements synthétiques pour tester et déboguer le pipeline Logstash.

* **Dead Letter Queue (DLQ) :**
Capture les événements qui échouent lors du traitement pour faciliter le diagnostic et le traitement ultérieur.
L'activation du DLQ se fait via la configuration de Logstash (`logstash.yml`) et l'utilisation de fichiers de configuration spécifiques pour ingérer et traiter ces messages.
--- 
Ces deux fonctionnalités renforcent la robustesse et la flexibilité des pipelines Logstash, permettant à la fois de simuler des données et de gérer efficacement les erreurs de traitement.

# Vidéo 16 : HTTP Poller

Le plug-in **http_poller** de Logstash permet d'interroger périodiquement un ou plusieurs endpoints HTTP afin de récupérer des données, souvent au format JSON, pour les traiter dans Logstash et les envoyer vers Elasticsearch ou d'autres destinations. Ce mécanisme est très utile pour surveiller des API, récupérer des métriques ou synchroniser des données externes à intervalles réguliers.

## Principes de Fonctionnement

- **Polling Régulier :**  
  Le plug-in interroge les URLs configurées à des intervalles définis (par exemple, via une syntaxe cron) et récupère la réponse HTTP.
  
- **Format et Codec :**  
  Les données récupérées sont généralement au format JSON. Le codec "json" peut être utilisé pour parser automatiquement la réponse.

- **Métadonnées :**  
  Le plugin peut ajouter des métadonnées sur la requête (temps de réponse, statut HTTP, etc.) pour un meilleur suivi dans le pipeline.

## Exemple de Configuration

Voici un exemple de configuration Logstash utilisant le plug-in http_poller pour interroger un endpoint toutes les minutes :

```conf
input {
  http_poller {
    urls => {
      example => "http://example.com/api/data"
    }
    request_timeout => 60
    schedule => { cron => "* * * * * UTC" }
    codec => "json"
    metadata_target => "http_poller_metadata"
  }
}

output {
  elasticsearch {
    hosts => ["http://localhost:9200"]
    index => "http-poller-index"
  }
  stdout {
    codec => rubydebug
  }
}
```
### Explications :

* **urls** : Spécifie les endpoints à interroger. Ici, une clé "example" est associée à l'URL cible.
* **request_timeout** : Définit le temps maximum d'attente pour la réponse.
* **schedule** : Utilise une expression cron pour définir la fréquence d'interrogation (ici, toutes les minutes en UTC).
* **codec** : Le codec "json" permet de parser la réponse directement en objet JSON.
* **metadata_target** : Indique où stocker les métadonnées de la requête dans l'événement.
### Utilité du HTTP Poller
* **Surveillance des API** : Permet de suivre la disponibilité ou les performances d'un service web.
* **Récupération de Données Externes** : Idéal pour synchroniser des données provenant d'une API REST.
* **Flexibilité** : Peut être intégré dans des pipelines complexes avec d'autres filtres et outputs.

--- 
Ce tutoriel montre comment configurer et utiliser le plug-in http_poller pour automatiser l'interrogation d'API HTTP et intégrer les données récupérées dans un pipeline Logstash vers Elasticsearch.



# Vidéo 18 : Syslog with Logstash Deep Dive

Ce tutoriel détaille comment configurer Logstash pour ingérer et traiter des logs syslog. L'objectif est de rediriger les logs système via rsyslog vers Logstash, de les parser avec grok et de les envoyer vers Elasticsearch pour surveillance et analyse.

---

## 1. Modification de la Configuration Rsyslog

On modifie le fichier de configuration rsyslog pour rediriger tous les logs vers l'IP locale sur le port 10514.

Ouvre le fichier `/etc/rsyslog.d/50-default.conf` :

```bash
sudo nano /etc/rsyslog.d/50-default.conf
```
Ajoute ou modifie la ligne suivante pour envoyer tous les logs via TCP (avec le double @) :

```graphql
*.*                             @@127.0.0.1:10514
```
Ce changement permet à rsyslog d'envoyer tous les messages de log à Logstash, qui écoutera sur le port 10514.

## 2. Redémarrage de Rsyslog et Récupération des Configurations Logstash
Redémarre le service rsyslog pour appliquer les changements :

```bash
sudo systemctl restart rsyslog.service
```
Ensuite, télécharge les configurations Logstash pour syslog depuis GitHub :

```bash
sudo git clone https://github.com/coralogix-resources/logstash-syslog.git /etc/logstash/conf.d/logstash-syslog
```
L'URL suivante est à conserver pour référence et pour compléter la configuration si besoin :  
http://media.sundog-soft.com/es/grok.txt

## 3. Création d'un Grok Pattern pour Syslog
Pour créer un pattern adapté, on peut commencer par examiner les logs système. Par exemple, pour vérifier des logs système contenant "systemd" :

```bash
sudo grep "systemd" /var/log/syslog
```
Copie une ligne pertinente du log et élabore un grok pattern pour extraire les champs (comme l'horodatage, le niveau, le message, etc.).

## 4. Configuration du Fichier Logstash pour Syslog
Ouvre le fichier de configuration pour syslog TCP et ajoute le grok pattern élaboré :

```bash
sudo nano /etc/logstash/conf.d/logstash-syslog/syslog-tcp-forward.conf
```
Le fichier de configuration typique inclut une section d'input (écoute sur le port 10514), une section filter utilisant grok pour parser le message, et une section output pour envoyer les logs vers Elasticsearch.

Ensuite, lance Logstash avec cette configuration :

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/logstash-syslog/syslog-tcp-forward.conf
```
## 5. Visualisation en Temps Réel
Les logs devraient défiler en temps réel dans la console (ou être stockés dans des fichiers si configuré). On peut aussi observer les logs dans le répertoire courant pour vérifier l'activité.

```bash
sudo ls
```
## 6. Surveillance des Logs dans Elasticsearch
Pour vérifier l'indexation dans Elasticsearch, lance Logstash avec une configuration de monitoring syslog (par exemple, syslog-monitoring-syslog.conf) :

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/logstash-syslog/syslog-monitoring-syslog.conf
```
Puis, effectue une requête GET pour visualiser les logs indexés :

```bash
curl -XGET 127.0.0.1:9200/syslog-monitor/_search?pretty -d '{"size": 1}'
```
Le retour devrait afficher un document structuré contenant des champs extraits (comme l'horodatage, le message, etc.), confirmant que Logstash a correctement parsé et envoyé les logs syslog vers Elasticsearch.

--- 

Ce tutoriel montre donc comment :

* Rediriger les logs système via rsyslog vers un port spécifique.
* Utiliser Logstash pour écouter et parser ces logs à l'aide de grok.
* Indexer les logs dans Elasticsearch pour une analyse approfondie.

La configuration de grok et l'utilisation de Logstash permettent d'obtenir des données structurées à partir de logs bruts, facilitant ainsi leur surveillance et leur analyse.

# Vidéo 19 : Elasticsearch and Kafka - Part 1

Kafka est une plateforme de streaming d'événements distribuée, utilisée pour construire des pipelines de données en temps réel et des applications de streaming. L'utilisation de Kafka avec Elasticsearch permet de collecter, traiter et indexer en continu de grandes quantités de données, comme des logs ou des métriques, pour une analyse rapide et scalable.

## 1. Télécharger le Package Kafka

Télécharger et extraire le package Kafka :

```bash
wget https://dlcdn.apache.org/kafka/3.9.0/kafka_2.13-3.9.0.tgz
tar -xvf kafka_2.13-3.9.0.tgz
```
## 2. Lancer Zookeeper
Kafka dépend de Zookeeper pour la coordination de son cluster. Zookeeper gère l'état du cluster et la synchronisation entre les brokers Kafka. Pour démarrer Zookeeper :

```bash
cd kafka_2.13-3.9.0/
sudo bin/zookeeper-server-start.sh config/zookeeper.properties
```
## 3. Lancer le Serveur Kafka
Dans un autre terminal, lance le serveur Kafka pour qu'il puisse recevoir et traiter les messages :

```bash
cd kafka_2.13-3.9.0/
sudo bin/kafka-server-start.sh config/server.properties
```
## 4. Créer un Topic Kafka
Créer un topic, par exemple "kafka--logs", qui servira à recevoir des messages (comme des logs) :

```bash
sudo bin/kafka-topics.sh --create --bootstrap-server localhost:9092 --replication-factor 1 --partitions 1 --topic kafka--logs
```

# Vidéo 20 : Elasticsearch and Kafka - Part 2
Cette vidéo présente l'intégration entre Kafka et Elasticsearch via Logstash. L'objectif est de consommer des messages depuis un topic Kafka et de les indexer dans Elasticsearch pour une analyse en temps réel.

## Intégration avec Logstash
On utilise le plug-in **kafka** de Logstash pour consommer les messages. Voici un exemple de configuration d'input dans Logstash :

```conf
input {
    kafka {
        bootstrap_servers => "localhost:9092"
        topics => ["kafka-logs"]
    }
}
```
## Explications :

* **bootstrap_servers** : Spécifie l'adresse et le port du broker Kafka.
* **topics** : Liste les topics à consommer. Ici, "kafka-logs" correspond au topic contenant les messages.
### Création du Topic via Zookeeper (Alternative)
Une autre méthode de création de topic utilise Zookeeper :

```bash
sudo bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic kafka--logs
```
Cette méthode s'appuie sur Zookeeper pour gérer la configuration du cluster et garantir la création correcte du topic.

--- 

Ces deux vidéos démontrent :

* **Vidéo 19** : Comment installer Kafka, démarrer Zookeeper et le serveur Kafka, et créer un topic.
* **Vidéo 20** : Comment intégrer Kafka avec Logstash pour consommer des messages et les envoyer vers Elasticsearch.

Cette intégration permet d'établir un pipeline de données en temps réel, de la génération et collecte via Kafka jusqu'à l'analyse dans Elasticsearch.


# Vidéo 21 : Elasticsearch and Apache Spark - Part 1

## Qu'est-ce qu'Apache Spark

Apache Spark est un moteur de traitement de données à grande échelle, rapide et généraliste. Il s'impose comme une alternative plus performante à MapReduce pour le traitement de gros volumes de données. Spark permet de développer des applications en Java, Scala, Python ou R et offre des bibliothèques pour :

- Le traitement SQL
- Le streaming en temps réel
- Le machine learning
- Le traitement de graphes

Par ailleurs, des outils comme Flink gagnent du terrain et peuvent également s'intégrer avec Elasticsearch pour des scénarios de traitement en temps réel.

---

## 1. Télécharger Apache Spark

Télécharger et extraire Apache Spark :

```bash
wget https://dlcdn.apache.org/spark/spark-3.5.4/spark-3.5.4-bin-hadoop3.tgz
tar -xvf spark-3.5.4-bin-hadoop3.tgz
```
## 2. Télécharger un Fichier CSV
Télécharger un fichier CSV d'exemple (ici, fakefriends.csv) :

```bash
wget http://media.sundog-soft.com/es/fakefriends.csv
```
## 3. Entrer dans Spark
Lancer Spark Shell avec le package Elasticsearch pour Spark afin de faciliter l'intégration entre Spark et Elasticsearch :

```bash
./spark-3.5.4-bin-hadoop3/bin/spark-shell --packages org.elasticsearch:elasticsearch-spark-30_2.12:8.2.1
```
--- 

Ce tutoriel prépare le terrain pour utiliser Apache Spark en conjonction avec Elasticsearch, permettant ainsi de traiter et d'analyser des données à grande échelle tout en tirant parti des capacités de recherche et d'indexation d'Elasticsearch.

# Vidéo 22 : Elasticsearch and Apache Spark - Part 2 : Importation et Sauvegarde de Données

Ce tutoriel montre comment utiliser Apache Spark pour lire un fichier CSV, transformer ses lignes en objets Scala, et sauvegarder le résultat dans Elasticsearch grâce au package Elasticsearch pour Spark.

---

## 1. Importer les Packages et Définir le Modèle

On commence par importer le package pour intégrer Spark à Elasticsearch. Ensuite, on définit une case class `Person` qui représente notre modèle de données et une fonction `mapper` qui convertit chaque ligne du CSV en un objet `Person`.

```scala
import org.elasticsearch.spark.sql._
case class Person(ID: Int, name: String, age: Int, numFriends: Int)

def mapper(line: String): Person = {
    val fields = line.split(',')
    val person: Person = Person(fields(0).toInt, fields(1), fields(2).toInt, fields(3).toInt)
    return person
}
```
## 2. Lecture du Fichier CSV et Transformation en DataFrame
Ensuite, on importe les implicits de Spark pour faciliter la conversion en DataFrame. On lit le fichier CSV, on applique la fonction mapper à chaque ligne pour créer un RDD de Person, et on convertit ce RDD en DataFrame. Enfin, on sauvegarde le DataFrame dans Elasticsearch dans l'index "spark-friends".

```scala
import spark.implicits._
val lines = spark.sparkContext.textFile("fakefriends.csv")

val people = lines.map(mapper).toDF()

people.saveToEs("spark-friends")
```
## 3. Vérification dans Elasticsearch
Pour vérifier que les données ont bien été indexées, on exécute la commande suivante :

```bash
curl -XGET 127.0.0.1:9200/spark-friends/_search?pretty
```
--- 
Ce tutoriel démontre comment Apache Spark peut être utilisé pour importer, transformer et sauvegarder des données dans Elasticsearch, facilitant ainsi l'analyse de grandes quantités de données.


# Vidéo 23 : (Exercise) Importing Data with Spark

Ce tutoriel pratique montre comment utiliser Apache Spark pour importer des données depuis un fichier CSV et les indexer dans Elasticsearch. L'exemple porte sur le fichier `ratings.csv` du dataset Movielens et utilise le package Elasticsearch pour Spark.

---

## Étapes du Processus

### 1. Lancer Spark Shell avec le Package Elasticsearch

On démarre le shell Spark en incluant le package `elasticsearch-spark-30` pour permettre l'intégration avec Elasticsearch.

```bash
./spark-3.5.4-bin-hadoop3/bin/spark-shell --packages org.elasticsearch:elasticsearch-spark-30_2.12:8.2.1
```
## 2. Définir le Modèle de Données et la Fonction de Mapping
On importe le package nécessaire pour l'intégration avec Elasticsearch et on définit une case class Rating qui représente la structure de chaque enregistrement. La fonction mapper convertit chaque ligne du fichier CSV en un objet Rating.

```scala
import org.elasticsearch.spark.sql._

case class Rating(userID: Int, movieID: Int, rating: Float, timestamp: Int)

def mapper(line: String): Rating = {
    val fields = line.split(',')
    val rating: Rating = Rating(fields(0).toInt, fields(1).toInt, fields(2).toFloat, fields(3).toInt)
    return rating
}
```
## 3. Lecture du Fichier CSV, Transformation et Indexation dans Elasticsearch
On importe les implicits de Spark pour faciliter la conversion en DataFrame. On lit le fichier `ratings.csv`, on filtre la première ligne qui est l'en-tête, puis on transforme chaque ligne en objet Rating via la fonction mapper. Enfin, on convertit le résultat en DataFrame et on sauvegarde ce DataFrame dans Elasticsearch sous l'index "ratings".

```scala
import spark.implicits._
val lines = spark.sparkContext.textFile("ml-latest-small/ratings.csv")
val header = lines.first()
val data = lines.filter(row => row != header)
val ratings = data.map(mapper).toDF()

ratings.saveToEs("ratings")
```
## 4. Vérification dans Elasticsearch
Pour vérifier que les données ont bien été importées et indexées, on utilise la commande suivante pour interroger l'index "ratings" :

```bash
curl -XGET 127.0.0.1:9200/ratings/_search?pretty
```
---
Ce tutoriel démontre comment Apache Spark peut être utilisé pour transformer des données CSV en objets structurés et les indexer dans Elasticsearch, facilitant ainsi l'analyse de grandes quantités de données.

# 2.2. Learn Data Integration and Visualization with Elasticsearch

# Vidéo 1 : Aggregations, Buckets, and Metrics

Les agrégations dans Elasticsearch permettent de résumer et d'analyser des données en temps réel, souvent en remplacement de solutions lourdes comme Hadoop ou Spark. Elles retournent des buckets (groupements) et des métriques (somme, moyenne, etc.) directement sur la recherche, sans renvoyer les documents individuels.

---

## Exemple 1 : Agrégation sur le Champ "rating"

La commande suivante ne retourne aucun document (size=0) et réalise une agrégation en bucket sur le champ `rating`. Chaque bucket contient la valeur du rating et le nombre de documents correspondants.

```bash
curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{
    "aggs": {
        "ratings": {
            "terms": {
                "field": "rating"
            }
        }
    }
}'
```
### Retour Exemple :
```json
{
  "took" : 27,
  "timed_out" : false,
  "_shards" : { "total" : 1, "successful" : 1, "skipped" : 0, "failed" : 0 },
  "hits" : { "total" : { "value" : 10000, "relation" : "gte" }, "max_score" : null, "hits" : [ ] },
  "aggregations" : {
    "ratings" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 0,
      "buckets" : [
        { "key" : 4.0, "doc_count" : 53636 },
        { "key" : 3.0, "doc_count" : 40094 },
        { "key" : 5.0, "doc_count" : 26422 },
        { "key" : 3.5, "doc_count" : 26272 },
        { "key" : 4.5, "doc_count" : 17102 },
        { "key" : 2.0, "doc_count" : 15102 },
        { "key" : 2.5, "doc_count" : 11100 },
        { "key" : 1.0, "doc_count" : 5622 },
        { "key" : 1.5, "doc_count" : 3582 },
        { "key" : 0.5, "doc_count" : 2740 }
      ]
    }
  }
}
```
### Explication :
On voit que l'agrégation a regroupé les documents par valeur de rating et compté le nombre de documents pour chaque bucket. Cela permet de connaître la distribution des ratings dans le dataset.

## Exemple 2 : Filtrage et Agrégation
La commande suivante inclut une requête qui filtre les documents où le champ rating correspond à 5.0. L'agrégation est ensuite appliquée, ce qui ne renvoie qu'un seul bucket pour le rating 5.0.

```bash
curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{
    "query": {
        "match": {
            "rating": 5.0
        }
    },
    "aggs": {
        "ratings": {
            "terms": {
                "field": "rating"
            }
        }
    }
}'
```
### Retour Exemple :
```json
{
  "took" : 33,
  "timed_out" : false,
  "_shards" : { "total" : 1, "successful" : 1, "skipped" : 0, "failed" : 0 },
  "hits" : { "total" : { "value" : 10000, "relation" : "gte" }, "max_score" : null, "hits" : [ ] },
  "aggregations" : {
    "ratings" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 0,
      "buckets" : [
        { "key" : 5.0, "doc_count" : 26422 }
      ]
    }
  }
}
```
### Explication :
La requête match sur le champ rating filtre les documents pour ne conserver que ceux ayant une valeur de 5.0. L'agrégation par terme ne renvoie donc qu'un seul bucket pour 5.0 avec son nombre de documents.

## Exemple 3 : Agrégation de Métriques avec un Filtre
La commande suivante utilise une requête match_phrase pour filtrer les documents dont le titre correspond à "Star Wars Episode IV". Elle réalise ensuite une agrégation de métrique pour calculer la moyenne des ratings des documents filtrés.

```bash
curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{
    "query": {
        "match_phrase": {
            "title": "Star Wars Episode IV"
        }
    },
    "aggs": {
        "avg_ratings": {
            "avg": {
                "field": "rating"
            }
        }
    }
}'
```
### Retour Exemple :
```json
{
  "took" : 67,
  "timed_out" : false,
  "_shards" : { "total" : 1, "successful" : 1, "skipped" : 0, "failed" : 0 },
  "hits" : { "total" : { "value" : 251, "relation" : "eq" }, "max_score" : null, "hits" : [ ] },
  "aggregations" : {
    "avg_ratings" : {
      "value" : 4.231075697211155
    }
  }
}
```
### Explication :

* La requête `match_phrase` filtre les documents pour ne retenir que ceux dont le titre correspond précisément à "Star Wars Episode IV" (ici, 251 documents).
* L'agrégation `avg_ratings` calcule ensuite la moyenne du champ rating sur ces documents, donnant une valeur moyenne de 4.23.

--- 
## Conclusion
Ces exemples démontrent comment utiliser les agrégations dans Elasticsearch pour obtenir des résumés statistiques des données sans retourner les documents individuels. Les commandes illustrent :

* L'agrégation par termes pour regrouper et compter les valeurs (Exemples 1 et 2).
* L'agrégation de métriques pour calculer des valeurs telles que la moyenne (Exemple 3).

Cela permet de réaliser des analyses rapides et puissantes directement dans Elasticsearch.

# Vidéo 2 : Histograms

Les agrégations de type histogram permettent de regrouper des valeurs numériques dans des intervalles définis. Cela est utile pour visualiser la distribution des données (par exemple, la répartition des ratings ou des années de sortie).

## Exemple sur le Champ "rating"

La commande suivante regroupe les documents de l'index "ratings" par intervalles de 1.0 sur le champ "rating". Ainsi, on peut voir combien de documents se situent dans chaque bucket de rating (par exemple, entre 0 et 1, 1 et 2, etc.) :

```bash
curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{
    "aggs": {
        "whole_ratings": {
            "histogram": {
                "field": "rating",
                "interval": 1.0
            }
        }
    }
}'
```
## Exemple sur le Champ "Year"
De même, la commande suivante regroupe les documents de l'index "movies" par intervalles de 10 années sur le champ "Year". Cela permet d’analyser la distribution des films par décennie :

```bash
curl -XGET '127.0.0.1:9200/movies/_search?size=0&pretty' -d '
{
    "aggs": {
        "Release": {
            "histogram": {
                "field": "Year",
                "interval": 10
            }
        }
    }
}'
```
# Vidéo 3 : Time Series
Les agrégations de type date_histogram permettent de regrouper des données chronologiques en fonction d'intervalles de temps (par exemple, par heure, jour ou mois). Cela est particulièrement utile pour analyser l’évolution d’un indicateur au fil du temps.

## Exemple sur Kafka Logs
La commande suivante regroupe les documents de l'index "kafka-logs" par heure, en se basant sur le champ `@timestamp` :

```bash
curl -XGET '127.0.0.1:9200/kafka-logs/_search?size=0&pretty' -d '
{
    "aggs": {
        "timestamp": {
            "date_histogram": {
                "field": "@timestamp",
                "calendar_interval": "hour"
            }
        }
    }
}'
```
Cela permet de visualiser le nombre de logs par heure, utile pour identifier des tendances ou des pics d’activité.

# Vidéo 4 (Exercise) : Generating Histogram Data
**Exercice** : Déterminer quand le site a rencontré une panne le 5 mai 2017, en se basant sur des logs avec des codes de réponse HTTP 500 dans l'index "kafka-logs".

La commande suivante filtre les documents dont le code de réponse est 500, puis regroupe ces logs par heure :
```bash
curl -XGET '127.0.0.1:9200/kafka-logs/_search?size=0&pretty' -d '
{
    "query": {
        "match": {
            "http.response.status_code": 500
        }
    },
    "aggs": {
        "timestamp": {
            "date_histogram": {
                "field": "@timestamp",
                "calendar_interval": "hour"
            }
        }
    }
}'
```
### Explication :

* La clause `query` avec match filtre les logs ayant un code de réponse 500 (indiquant une erreur serveur).
* L'agrégation `date_histogram` regroupe ces logs par heure. Pour une granularité par minute, il suffirait de modifier `calendar_interval` à "minute".

--- 

Ces exemples montrent comment utiliser les agrégations `histogram` et `date_histogram` dans Elasticsearch pour analyser des distributions numériques et temporelles. Cela permet d’obtenir rapidement des insights sur la répartition des données et d’identifier des périodes critiques, comme des pannes.

# Vidéo 5 & 6 : Nested Aggregations - Part 1 & 2

Les agrégations imbriquées permettent de réaliser des analyses plus complexes en combinant plusieurs niveaux d'agrégation. Par exemple, il est possible de calculer la moyenne des ratings pour chaque film de la saga "Star Wars". L'exercice ci-dessous illustre ce concept et montre quelques pièges à éviter.

---

## Exemple Initial et Erreur

La commande suivante tente de filtrer les documents dont le titre contient "Star Wars" et d'agréger ensuite par titre pour calculer la moyenne des ratings :

```bash
curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{
    "query": {
        "match_phrase": {
            "title": "Star Wars"
        }
    },
    "aggs": {
        "titles": {
            "terms": {"field": "title"},
            "aggs": {
                "avg_rating": {
                    "avg": {
                        "field": "rating"
                    }
                }
            }
        }
    }
}'
```
### Erreur obtenue :
L'erreur indique que _Fielddata is disabled on [title]_. Cela signifie que le champ `title`, de type texte (analyzé), n'est pas optimisé pour des opérations d'agrégation. Pour remédier à cela, deux approches sont possibles :

* Activer temporairement le fielddata (ce qui peut consommer beaucoup de mémoire).
* Utiliser un champ non analysé (de type keyword) pour les agrégations.
## Activation du Fielddata (Solution Temporaire)
La commande suivante active le fielddata sur le champ title :

```bash
curl -XPUT '127.0.0.1:9200/ratings/_mapping?pretty' -d '
{
    "properties": {
        "title": {
            "type": "text",
            "fielddata": "true"
        }
    }
}'
```
### Résultat :
L'erreur disparaît, mais le regroupement par `title` se fait sur les tokens générés par l'analyseur (par exemple, le titre est découpé en mots individuels). Ainsi, au lieu d'avoir des buckets par film complet, on obtient des buckets pour chaque terme (ex. "star", "wars", "episode", etc.), ce qui n'est pas le résultat souhaité.

### Utilisation d'un Champ "raw" de Type Keyword
La solution recommandée est d'utiliser un sous-champ non analysé, par exemple `title.raw`. Pour cela, on recrée l'index avec un mapping adapté :

**1. Supprimer et recréer l'index "ratings" avec un sous-champ "raw":**  
```bash
curl -XDELETE 127.0.0.1:9200/ratings

curl -XPUT '127.0.0.1:9200/ratings' -d '
{
    "mappings": {
        "properties": {
            "title": {
                "type": "text",
                "fielddata": "true",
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
**2. Réindexer les données (par exemple, en commentant la suppression dans le script d'importation et en le relançant)** 

  **3. Re-exécuter l'agrégation en utilisant le champ "title.raw":**

```bash
curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{
    "query": {
        "match_phrase": {
            "title": "Star Wars"
        }
    },
    "aggs": {
        "titles": {
            "terms": {
                "field": "title.raw"
            },
            "aggs": {
                "avg_rating": {
                    "avg": {
                        "field": "rating"
                    }
                }
            }
        }
    }
}'
```
### Résultat final :
Les buckets renvoyés contiennent désormais le titre complet de chaque film (par exemple, "Star Wars: Episode IV - A New Hope (1977)") avec la moyenne des ratings correspondante, ce qui correspond à l'objectif initial.

---
### Conclusion
* **Problème initial** : L'agrégation sur le champ `title` échouait car ce champ était analysé et ne supportait pas les agrégations.
* **Solution temporaire** : Activer le `fielddata` permet d'éliminer l'erreur, mais entraîne un regroupement par termes individuels.
* **Solution recommandée** : Utiliser un sous-champ de type keyword (par exemple, `title.raw`) pour agréger sur la valeur complète du titre, obtenant ainsi des buckets pertinents et précis.

Ces techniques permettent d'effectuer des analyses imbriquées puissantes, telles que calculer la moyenne des ratings pour chaque film de "Star Wars".

# 2.3. Learn Data Integration and Visualization with Elasticsearch 

# Vidéo 1 : Installing Kibana

Ce tutoriel montre comment installer Kibana, modifier sa configuration et démarrer le service. Kibana est l'interface utilisateur qui permet d'explorer et d'analyser les données dans Elasticsearch.

**1. Installer Kibana :**
   ```bash
   sudo apt-get install kibana
   ```
**2. Modifier la configuration :**  
   Ouvrir le fichier de configuration de Kibana et changer `server.host` à `0.0.0.0` pour permettre l'accès depuis toutes les interfaces.
   ```bash
   sudo nano /etc/kibana/kibana.yml
   ```
**3. Recharger et démarrer le service :**
```bash
sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable kibana.service
sudo /bin/systemctl start kibana.service
```
Kibana est désormais accessible sur le port 5601 : http://127.0.0.1:5601/app/home#/

# Vidéo 2 : Playing with Kibana
Ce tutoriel explique comment créer une Data View dans Kibana, explorer les données et utiliser les outils de développement.

1. Créer une Data View :
   * Aller dans **Stack Management > Data Views > Create Data View** (sur la page d'accueil, au milieu en bas).
   * Créer une data view avec les paramètres suivants :
     * **Nom** : shakespeare
     * **Index** : shakespeare*
2. Explorer les données avec Discover :
   * Dans le menu déroulant, sélectionner **Analytics > Discover**.
   * Utiliser la barre de recherche pour interroger vos données selon vos besoins.
3. Personnalisation de l'affichage :
   * Dans la section **Advanced Settings**, désactiver l'affichage de "other" pour avoir un affichage plus clair des données.
4. Utiliser Dev Tools :
Dans **Management > Dev Tools**, accéder au terminal de requête (Console), qui remplace l'invite de commandes classique pour interroger Elasticsearch.


Ces étapes permettent de se familiariser avec l'interface de Kibana, de créer des vues adaptées aux indices et d'explorer et tester directement des requêtes dans l'environnement Elasticsearch.


# Vidéo 3 : (Exercise) Exploring Data with Kibana

## Énoncé de l'exercice

Trouver les pièces de Shakespeare les plus longues en créant un graphique à barres verticales qui agrège le nombre de documents par nom de pièce, dans l'ordre décroissant.

---

## Étapes à Suivre

1. **Créer la Visualisation :**  
   - Aller dans **Analytics > Visualize Library**.
   - Cliquer sur **Create Visualization**.
   - Sélectionner **Legacy** > **Aggregation-based** > **Vertical bar**.
   - Choisir l'index (ou la data view) nommée **shakespeare**.

2. **Configurer l'Axe X (Buckets) :**  
   - Dans le panneau à droite, sous **Buckets**, configurer l'axe X avec :
     - **Aggregation :** Terms.
     - **Field :** `play_name.keyword`.
   - Assurer que le tri est configuré en ordre décroissant pour afficher les pièces les plus longues en premier.

3. **Finaliser la Visualisation :**  
   - Ajuster les autres options (titres, légendes, etc.) selon vos besoins.
   - Sauvegarder et explorer le graphique pour analyser le résultat.

---

Ces étapes permettent de créer un graphique à barres verticales dans Kibana qui agrège et affiche le nombre de documents par nom de pièce, facilitant ainsi l'analyse des pièces de Shakespeare les plus longues.

# Vidéo 4 : Kibana Lens

Ce tutoriel montre comment installer Metricbeat et l'outil stress pour générer une charge sur le système, et observer ensuite ces métriques dans Kibana Lens.

---

## Installation des Outils

Installe Metricbeat (pour collecter des métriques système) et l'outil stress (pour simuler une charge sur le système) :

```bash
sudo apt-get install metricbeat
sudo systemctl start metricbeat
sudo apt install stress
```
## Simulation de Charge CPU
La commande suivante génère une charge CPU :

```bash
stress --cpu 1 --timeout 120
```
### Explication :

* --cpu 1 : Lance 1 worker qui effectue des opérations de calcul intensif pour occuper le CPU.
* --timeout 120 : La charge est appliquée pendant 120 secondes (2 minutes).

Cette commande est utilisée pour simuler une charge CPU afin de visualiser les effets sur les métriques collectées par Metricbeat et affichées dans Kibana Lens.

## Simulation de Charge Mémoire
La commande suivante simule une charge sur la mémoire :

```bash
stress --vm 5 --timeout 180
```
### Explication :

* --vm 5 : Lance 5 workers qui allouent et manipulent de la mémoire (Virtual Memory stress).
* --timeout 180 : La charge est appliquée pendant 180 secondes (3 minutes).

Cette commande permet de simuler une forte utilisation de la mémoire, ce qui peut être visualisé dans Kibana Lens via Metricbeat pour surveiller la performance du système sous charge.

--- 
Ces commandes permettent de générer des charges sur le système, facilitant ainsi l'analyse des performances dans Kibana Lens en observant les métriques système en temps réel.

# Vidéo 7 : Using the Kibana Canvas

Ce tutoriel montre comment préparer et indexer des logs JSON dans Elasticsearch afin de pouvoir les exploiter dans Kibana Canvas.

---

## 1. Télécharger le Fichier de Log

Télécharge le fichier de log d'exemple depuis le dépôt Elastic :

```bash
wget https://raw.githubusercontent.com/elastic/examples/master/Common%20Data%20Formats/nginx_json_logs/nginx_json_logs
```
Ce fichier contient des logs JSON générés par Nginx.

## 2. Préparer le Fichier pour l'Indexation en Bulk
La commande suivante utilise awk pour préparer le fichier de log au format requis par l'API Bulk d'Elasticsearch. Elle ajoute une ligne d'en-tête pour chaque document afin d'indiquer l'action d'indexation.

```bash
awk '{print "{\"index\":{}}\n" $0}' nginx_json_logs > nginx_json_logs_bulk
```
## 3. Créer l'Index avec des Paramètres et Mappings dans Elasticsearch
Cette commande crée l'index nginx avec une configuration spécifique : un seul shard, aucune réplique, et un mapping pour les champs time et response.

```bash
curl --request PUT "http://localhost:9200/nginx" -d '{
   "settings": {
       "number_of_shards": 1,
       "number_of_replicas": 0
   },
   "mappings": {
       "properties": {
           "time": {
               "type": "date",
               "format": "dd/MMM/yyyy:HH:mm:ss Z"
           },
           "response": {
               "type": "keyword"
           }
       }
   }
}'
```
Ce mapping permet de traiter correctement les dates et de trier ou filtrer sur le champ response.

## 4. Indexer les Données en Bulk dans Elasticsearch
On utilise la commande suivante pour envoyer le fichier préparé à Elasticsearch via l'API Bulk. La commande vérifie ensuite que l'opération s'est effectuée sans erreurs (le retour false indique qu'il n'y a pas eu d'erreur).

```bash
/usr/bin/curl --silent --request POST 'http://localhost:9200/nginx/_bulk' \
--header 'Content-Type: application/x-ndjson' \
--data-binary '@nginx_json_logs_bulk' | jq '.errors'
```
Le retour attendu est false, ce qui signifie que tous les documents ont été indexés avec succès.

## 5. Explorer les Données dans Kibana
Ouvre Kibana et accède à Dev Tools à l'adresse http://127.0.0.1:5601/app/home#/. Tu pourras alors interroger et visualiser les données indexées pour créer des visualisations dans Kibana Canvas.

# Vidéo 8 : Elasticsearch And Apache Hadoop

## Qu'est-ce que Apache Hadoop ?

Apache Hadoop est une plateforme open source qui permet de traiter et stocker de très grandes quantités de données en répartissant la charge sur un cluster de machines. Ses avantages principaux sont :
- **Traitement Distribué :** Plusieurs ordinateurs forment un cluster pour traiter les données en parallèle.
- **Scalabilité :** Facile d'ajuster la puissance de calcul et la capacité de stockage en ajoutant de nouveaux nœuds.
- **Fiabilité :** Réplication automatique des morceaux de données sur plusieurs machines pour assurer la tolérance aux pannes.

Ces caractéristiques en font une solution puissante pour traiter des volumes massifs de données, et son intégration avec Elasticsearch permet d'analyser rapidement les résultats de traitements distribués.

---

## 1. Vérifier si Java est Installé

Assure-toi que Java est installé :

```bash
java --version
```
## 2. Ajouter un Utilisateur Hadoop
Créer un utilisateur dédié pour Hadoop et lui ajouter les privilèges sudo :

```bash
sudo adduser hadoop
sudo usermod -aG sudo hadoop
```
Pour changer d'utilisateur :
```bash
su - hadoop
```
## 3. Télécharger et Installer Hadoop
Télécharger Hadoop, extraire l'archive, déplacer le dossier dans `/usr/local/hadoop` et attribuer les droits à l'utilisateur Hadoop :

```bash
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.3.4/hadoop-3.3.4.tar.gz
tar -xvzf hadoop-3.3.4.tar.gz
sudo mv hadoop-3.3.4 /usr/local/hadoop
sudo chown -R hadoop:hadoop /usr/local/hadoop
```
## 4. Mettre à Jour le Fichier .bashrc
Modifier le fichier `~/.bashrc` pour ajouter les variables d'environnement Hadoop :
```bash
nano ~/.bashrc
```

Ajouter à la fin du fichier :
```bash
export HADOOP_HOME=/usr/local/hadoop
export HADOOP_INSTALL=$HADOOP_HOME
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
export HADOOP_OPTS="-Djava.library.path=$HADOOP_HOME/lib/native"
```
Appliquer les changements :
```bash
source ~/.bashrc
```
## 5. Installer le JDK et Configurer JAVA_HOME
Installer le JDK :
```bash
sudo apt install default-jdk
```
Vérifier l'emplacement de javac :
```bash
which javac   # Exemple: /usr/bin/javac
readlink -f $(which javac)  # Exemple: /usr/lib/jvm/java-21-openjdk-amd64/bin/javac
```
Copier le chemin jusqu'à "amd64" et modifier le fichier `hadoop-env.sh` :

```bash
sudo nano $HADOOP_HOME/etc/hadoop/hadoop-env.sh
```
Ajouter ou modifier la ligne :

```bash
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64/
```
## 6. Créer le Mapping pour Elasticsearch
Créer un index dans Elasticsearch pour stocker les logs (exemple de mapping) :

```bash
curl -X PUT 127.0.0.1:9200/logs?pretty -H 'Content-type: application/json' -d '
{
  "mappings": {
    "properties": {
      "ip": {"type": "keyword"},
      "dateTime": {"type": "date", "format": "dd/MMM/yyyy:HH:mm:ss||epoch_millis"},
      "httpStatus": {"type": "keyword"},
      "url": {"type": "keyword"},
      "responseCode": {"type": "keyword"},
      "size": {"type": "integer"}
    }
  }
}'
```
## 7. Installer Git et Cloner un Projet d'Exemple
Installer Git, cloner un projet d'exemple pour l'intégration d'Elasticsearch avec Hadoop MapReduce, et installer Maven :

```bash
git clone https://github.com/coralogix-resources/elasticsearch-with-hadoop-mr-lesson.git
sudo apt install maven
```
Compiler le projet :
```bash
mvn clean package
```
Télécharger un fichier de log d'exemple :
```bash
wget https://raw.githubusercontent.com/linuxacademy/content-elastic-log-samples/master/access.log
```
Copier le fichier JAR généré dans le répertoire courant :
```bash
cp target/eswithmr-1.0-SNAPSHOT.jar .
```
Exécuter le job Hadoop :

```bash
hadoop jar eswithmr-1.0-SNAPSHOT.jar access.log
```
_Si une erreur survient, mettre à jour la dépendance elasticsearch-hadoop dans le fichier pom.xml avec la dernière version (par exemple, 8.9.0), puis refaire :_

```bash
mvn clean package
hadoop jar target/eswithmr-1.0-SNAPSHOT.jar access.log
```
## 8. Vérifier les Indices dans Elasticsearch
Pour voir les indices créés :

```bash
curl 127.0.0.1:9200/_cat/indices?v
```
## 9. Visualiser les Résultats dans Kibana
Ouvre Kibana à l'adresse http://127.0.0.1:5601 pour créer une Data View et visualiser les logs.

* Créer une Data View dans **Management > Kibana > Data Views** :
  * **Name** : log
  * **Index Pattern** : log*
  * **Timestamp field** : dateTime
* Aller dans **Analytics > Discover** et sélectionner la date souhaitée (par exemple, le `16 May 2015`).
* Ajouter des colonnes (`httpStatus`, `size`, `url`) et appliquer un filtre (par exemple, `size >= 5000000`).
* Sélectionner un intervalle de temps (par exemple, par heure) pour visualiser la distribution des logs.

--- 

Ce tutoriel montre comment installer et configurer Apache Hadoop pour traiter de grandes quantités de données de manière distribuée, et comment intégrer Hadoop avec Elasticsearch pour analyser les logs.  
L'utilisation de Hadoop permet d'exploiter efficacement des clusters de machines pour le traitement parallèle, tandis qu'Elasticsearch offre des capacités d'indexation et de recherche instantanées.

# 2.4. Quizz Final Learn Data Integration and Visualization with Elasticsearch

# Quiz Complet : Logstash, Elasticsearch, Kibana, Spark, Hadoop

**1. Quel est l'avantage d'utiliser la centralisation des logs avec Logstash et Elasticsearch ?**  
Réponse : Cela permet de gérer et d'analyser efficacement des logs provenant de multiples sources en un seul endroit  

**2. Quel est le rôle principal du plugin HTTP Poller de Logstash ?**  
Réponse : Extraire périodiquement des données depuis des endpoints HTTP et stocker la réponse dans Elasticsearch  

**3. Quelles configurations peuvent être appliquées via Logstash ?**  
Réponse :  
- Mapper les agents utilisateurs et adresses IP à la géolocalisation  
- Importer des données CSV dans Elasticsearch  
- Surveiller des fichiers de logs pour détecter des changements  

**4. Quelles sources de données Logstash peut-il lire ?**  
Réponse : Apache Kafka, base de données MySQL, Amazon S3  

**5. Quel plugin d'entrée configureriez-vous dans Logstash pour collecter des tweets ?**  
Réponse : Plugin d'entrée Twitter  

**6. Quel plugin Logstash utiliseriez-vous pour extraire périodiquement des données depuis des endpoints HTTP et stocker la réponse dans Elasticsearch ?**  
Réponse : Plugin HTTP Poller  

**7. Quelles étapes sont nécessaires pour configurer Logstash afin de collecter des messages Syslog via une connexion TCP ou la surveillance de fichiers ?**  
Réponse :  
- Configurer un plugin d'entrée TCP  
- Utiliser le plugin d'entrée Syslog  
- Implémenter un plugin de sortie Elasticsearch  
- Utiliser le plugin d'entrée File pour surveiller les fichiers  

**8. Quelles tâches Logstash peut-il effectuer lorsqu'il est intégré avec Apache Spark ?**  
Réponse :  
- Traiter et injecter de grands ensembles de données dans Elasticsearch  
- Charger et parser des données dans Elasticsearch  

**9. Quel filtre Logstash est couramment utilisé pour extraire des motifs à partir de logs non structurés ?**  
Réponse : Filtre Grok  

**10. Quelle configuration est nécessaire pour exporter des données de MySQL vers Elasticsearch via Logstash ?**  
Réponse : Plugin d'entrée JDBC  

**11. Quelles fonctionnalités d'Elasticsearch sont utiles pour identifier l'heure d'une panne de site ?**  
Réponse : Histogrammes de dates  

**12. Quel est l'avantage principal des agrégations imbriquées dans Elasticsearch ?**  
Réponse : Permet de décomposer les données selon plusieurs dimensions  

**13. Quel rôle joue Kibana dans la stack Elastic ?**  
Réponse : Visualisation et exploration des données  

**14. Quelles fonctionnalités propose Kibana dans la stack Elastic ?**  
Réponse :  
- Visualisation via des tableaux de bord  
- Exploration interactive des données  
- Gestion des clusters Elasticsearch  
- Analyse avancée des données avec machine learning  

**15. Quel type d'histogramme utiliseriez-vous pour regrouper des événements en fonction du temps afin d'identifier l'heure d'une panne de site ?**  
Réponse : Histogramme de dates  

**16. Quelles visualisations peut-on inclure dans un dashboard Kibana Lens ?**  
Réponse : Graphique en nuage de points, Diagramme à barres verticales, Zone de texte, Diagramme circulaire, Graphique linéaire  

**17. Quelles visualisations peut-on combiner dans un dashboard Kibana Lens ?**  
Réponse : Diagrammes à barres, Nuages de tags, Diagrammes circulaires  

**18. Quelles étapes sont impliquées dans l'utilisation de SQL avec un index Elasticsearch ?**  
Réponse :  
- Configurer les rôles et permissions pour SQL  
- Utiliser l'API REST SQL pour exécuter des requêtes  
- Rédiger des requêtes SQL dans Kibana Dev Tools  
- Créer des visualisations directement à partir des requêtes SQL  

**19. Comment garantir la compatibilité entre Kibana et Elasticsearch ?**  
Réponse :  
- Utiliser le même numéro de version pour Kibana et Elasticsearch  
- Vérifier la matrice de compatibilité dans la documentation officielle  

**20. Quelle fonctionnalité de Kibana permet de créer des visualisations flexibles basées sur les métriques collectées par Metric Beat ?**  
Réponse : Kibana Visual Builder  

**21. Quelles sont les capacités d'Apache Spark lorsqu'il est intégré à Elasticsearch pour gérer de grands ensembles de données ?**  
Réponse : Streaming de données en temps réel, Transformation efficace des données, Traitement des données en mémoire, Traitement parallèle des données  

**22. Quelles étapes sont impliquées dans le réindexage des données dans Elasticsearch ?**  
Réponse : Création d'un nouvel index, Utilisation de l'API _reindex, Suppression de l'ancien index avant réindexage  

**23. Quelles fonctionnalités sont supportées par les agrégations dans Elasticsearch ?**  
Réponse : Calcul de métriques, Réalisation d'analyses complexes, Regroupement des données  

**24. Quel est l'avantage principal d'Elasticsearch par rapport aux outils traditionnels de traitement de Big Data comme Hadoop ou Spark ?**  
Réponse : Traitement et récupération des données en temps réel  

**25. Quelles opérations peuvent être réalisées grâce aux agrégations imbriquées dans Elasticsearch ?**  
Réponse :  
- Génération d'un histogramme de dates pour des données de ventes  
- Calcul de la note moyenne de chaque film Star Wars  
- Calcul de métriques comme la somme et la moyenne  

**26. Quelle caractéristique de Hadoop permet un traitement parallèle par rapport à Elasticsearch ?**  
Réponse : Le framework MapReduce de Hadoop permet un calcul distribué  

**27. Quelles fonctionnalités peuvent être utilisées pour créer des visualisations dans Kibana ?**  
Réponse : Agrégation Nuage de tags, Workpad Canvas, Kibana Lens  

**28. Quelle fonctionnalité de Kibana permet de créer un workpad pour visualiser des données importées d'un index NGINX ?**  
Réponse : Kibana Canvas  

**29. Quel est le but principal d'utiliser Kibana Canvas ?**  
Réponse : Créer des visualisations personnalisables et des workpads pour présenter les données  

**30. Quel est le rôle principal de Filebeat dans un cluster Elasticsearch ?**  
Réponse : Diffuser en continu des logs dans Elasticsearch à grande échelle

# 3.1. Advanced Elasticsearch Operations and Cloud Deployment

# Vidéo 1 : Data Frame Transforms

Les transformations de Data Frame dans Elasticsearch permettent de réorganiser, agréger et transformer les données d’un index source vers un index de destination avec une structure adaptée à des dashboards complexes ou des analyses spécifiques.  
Ces transformations aident à contourner certaines limitations d’agrégations (comme le nombre maximum de buckets ou les contraintes d’ordonnancement) en réduisant la dimensionnalité des données.

On divise le processus en deux étapes principales :

### Step ONE: Define
- **Identifier** : Définir la transformation à appliquer.
- **Source** : L’index source contenant les données.
- **Pivot** : La définition des agrégations et groupements (group_by et aggregations).
- **Destination** : L’index dans lequel seront écrites les données transformées.

### Step TWO: Run
- **Destination Index** : Créer l’index de destination pour stocker les résultats.
- **Assurance et Validations** : Vérifier que la transformation s’est effectuée correctement.
- **Checkpoint** : Marquer les transformations effectuées pour des exécutions futures.

## The Transformation Definition

- **pivot.group_by** : Permet d’agréger les données en se basant sur des champs spécifiques (ex. terms, histogram, date histogram).
- **pivot.aggregations** : Calcule des métriques (moyenne, maximum, minimum, somme, compte de valeurs, ou métriques personnalisées).

---

### 1. Créer l’Index Source

On commence par créer l’index `nginx` dans Elasticsearch en spécifiant le nombre de shards et de replicas.  
Les **shards** sont des subdivisions d’un index permettant la distribution et le parallélisme des recherches.  
Les **replicas** sont des copies de chaque shard pour assurer la redondance et la haute disponibilité.

```bash
curl --request PUT "http://localhost:9200/nginx" -d '
{
   "settings": {
       "number_of_shards": 1,
       "number_of_replicas": 0
   },
   "mappings": {
       "properties": {
           "time": {"type":"date","format":"dd/MMM/yyyy:HH:mm:ss Z"},
           "remote_ip": {"type":"ip"},
           "remote_user": {"type":"keyword"},
           "request": {"type":"keyword"},
           "response": {"type":"keyword"},
           "bytes": {"type":"long"},
           "referrer": {"type":"keyword"},
           "agent": {"type":"keyword"}
       }
   }
}'
```
### Explication :

* number_of_shards: Le nombre de fragments dans l’index (ici 1, pour simplifier les tests).
* number_of_replicas: Le nombre de copies de chaque shard (ici 0, pour réduire la charge lors des tests).
## 2. Préparation des Données Bulk
On prépare les données à indexer en utilisant awk pour formater le fichier de log JSON en mode bulk. Ce processus ajoute pour chaque ligne une commande d’indexation.

```bash
awk '{print "{\"index\":{}}\n" $0}' nginx_json_logs > nginx_json_logs_bulk

head -n 2 nginx_json_logs_bulk
```

## 3. Indexation Bulk
Envoyer les données préparées à Elasticsearch via l’API Bulk.

```bash
curl --location --request POST 'http://localhost:9200/nginx/_bulk' \
--data-binary '@nginx_json_logs_bulk'
```

## 4. Prévisualisation de la Transformation (Preview Transform)
Cette commande permet de prévisualiser le résultat d’une transformation (transform) sur l’index `nginx` en effectuant un pivot des données.
Elle regroupe les documents par `remote_ip` et calcule plusieurs métriques :
* `bytes.avg` : Moyenne des bytes.
* `bytes.sum` : Somme des bytes.
* `requests.total` : Nombre total de requêtes (compte basé sur l’ID du document).
* `requests.last` : Dernier timestamp de requête, calculé via un `scripted_metric`.
* `requests.first` : Premier timestamp de requête, également calculé via un `scripted_metric`.
```bash
curl --location --request POST 'http://localhost:9200/_transform/_preview' \
--data-raw '{
   "source": {
       "index": "nginx"
   },
   "pivot": {
       "group_by": {
           "ip": {
               "terms": {
                   "field": "remote_ip"
               }
           }
       },
       "aggregations": {
           "bytes.avg": {
               "avg": {
                   "field": "bytes"
               }
           },
           "bytes.sum": {
               "sum": {
                   "field": "bytes"
               }
           },
           "requests.total": {
               "value_count": {
                   "field": "_id"
               }
           },
           "requests.last": {
               "scripted_metric": {
                   "init_script": "state.timestamp = 0L; state.date = \"\"",
                   "map_script": "def doc_date = doc['time'].getValue().toInstant().toEpochMilli(); if (doc_date > state.timestamp) { state.timestamp = doc_date; state.date = doc['time'].getValue(); }",
                   "combine_script": "return state",
                   "reduce_script": "def date = \"\"; def timestamp = 0L; for (s in states) { if (s.timestamp > timestamp) { timestamp = s.timestamp; date = s.date; } } return date"
               }
           },
           "requests.first": {
               "scripted_metric": {
                   "init_script": "state.timestamp = 1609455599000L; state.date = \"\"",
                   "map_script": "def doc_date = doc['time'].getValue().toInstant().toEpochMilli(); if (doc_date < state.timestamp) { state.timestamp = doc_date; state.date = doc['time'].getValue(); }",
                   "combine_script": "return state",
                   "reduce_script": "def date = \"\"; def timestamp = 0L; for (s in states) { if (s.timestamp < timestamp) { timestamp = s.timestamp; date = s.date; } } return date"
               }
           }
       }
   }
}'
```

## 5. Création de la Transformation Définitive
On crée une transformation nommée `nginx_transform` qui lit les données depuis l’index source nginx, effectue le pivot (group_by sur remote_ip et agrégations) et écrit le résultat dans l’index de destination nginx_transformed.

```bash
curl --location --request PUT 'http://localhost:9200/_transform/nginx_transform' \
--data-raw '{
	"source": {
       "index": "nginx"
   },
   "pivot": {
       "group_by": {
           "ip": {
               "terms": {
                   "field": "remote_ip"
               }
           }
       },
       "aggregations": {
           "bytes.avg": {
               "avg": {
                   "field": "bytes"
               }
           },
           "bytes.sum": {
               "sum": {
                   "field": "bytes"
               }
           },
           "requests.total": {
               "value_count": {
                   "field": "_id"
               }
           },
           "requests.last": {
               "scripted_metric": {
                   "init_script": "state.timestamp = 0L; state.date = \"\"",
                   "map_script": "def doc_date = doc['time'].getValue().toInstant().toEpochMilli(); if (doc_date > state.timestamp) { state.timestamp = doc_date; state.date = doc['time'].getValue(); }",
                   "combine_script": "return state",
                   "reduce_script": "def date = \"\"; def timestamp = 0L; for (s in states) { if (s.timestamp > timestamp) { timestamp = s.timestamp; date = s.date; } } return date"
               }
           },
           "requests.first": {
               "scripted_metric": {
                   "init_script": "state.timestamp = 1609455599000L; state.date = \"\"",
                   "map_script": "def doc_date = doc['time'].getValue().toInstant().toEpochMilli(); if (doc_date < state.timestamp) { state.timestamp = doc_date; state.date = doc['time'].getValue(); }",
                   "combine_script": "return state",
                   "reduce_script": "def date = \"\"; def timestamp = 0L; for (s in states) { if (s.timestamp < timestamp) { timestamp = s.timestamp; date = s.date; } } return date"
               }
           }
       }
   },
   "description": "Transferend bytes and request dates overview for remote_ip",
   "dest": {
       "index": "nginx_transformed"
   }
}'
```

## 6. Visualisation dans Kibana
Une fois la transformation créée, il est possible de la visualiser et de la gérer dans Kibana, via **Management > Transforms**. On peut ainsi voir les transformations existantes et en créer de nouvelles selon les besoins d'analyse.

---
Ce processus complet montre comment transformer des données brutes en un format agrégé et structuré, facilitant ainsi la création de dashboards et l'analyse des données dans Elasticsearch.


# Vidéo 2 : FileBeat and the Elastic Stack Architecture

Cette vidéo présente l'architecture de l'Elastic Stack et explique comment Filebeat et Logstash collaborent pour collecter, traiter et envoyer des données vers Elasticsearch. L'architecture ci-dessous illustre les différents composants et leur interaction.

![image](https://github.com/user-attachments/assets/c820877b-b2f8-42a6-bf9d-9aecfceabdd1)

**Explication de l'Architecture :**  
- **Filebeat** est un agent léger installé sur les serveurs. Il est chargé de collecter les logs et de les envoyer directement à Logstash ou Elasticsearch.  
- **Logstash** reçoit ces logs, les transforme, les enrichit et les achemine vers Elasticsearch.  
- **Elasticsearch** stocke et indexe les données, ce qui permet ensuite de les visualiser et de les analyser dans Kibana.  
- **Kibana** fournit une interface utilisateur pour explorer et visualiser les données.

---

### Pourquoi utiliser Filebeat et Logstash et non l'un ou l'autre ?

![image](https://github.com/user-attachments/assets/9beb5971-6303-457e-8cea-1304c8384f49)

![image](https://github.com/user-attachments/assets/00b071da-f7e5-4c3f-962c-5fc974dd709d)

**Raisons principales :**  
- **Équilibrage de la charge sur le pipeline :**  
  Filebeat permet de collecter les logs de manière légère sans surcharger le pipeline. Il transmet les données à Logstash qui se charge des traitements complexes.  
- **Flexibilité et scalabilité :**  
  L'utilisation combinée de Filebeat et Logstash offre plus de flexibilité. Filebeat peut être déployé sur de nombreux serveurs pour collecter les données, tandis que Logstash, grâce à ses capacités d'enrichissement et de transformation, peut être mis à l'échelle indépendamment pour répondre à la demande de traitement.

En résumé, Filebeat et Logstash travaillent de concert pour garantir une collecte efficace des logs et un traitement avancé, tout en permettant d’adapter l’architecture aux besoins en termes de performances et de scalabilité.

## Vidéo 3 : X‑Pack Security

### Concepts de Sécurité
- **Contrôle d'accès (Access Control) :**
  - Limiter l'accès aux données en fonction des rôles.
  - Utilisation de mécanismes d'authentification et d'autorisation pour protéger les indices.
  
- **Intégrité des données (Data Integrity) :**
  - S'assurer que les données ne sont pas altérées sans autorisation.
  
- **Audit Trails (Traçabilité) :**
  - Enregistrer les accès et les modifications pour répondre aux exigences de conformité.

### Gestion des Utilisateurs, Groupes et Rôles
- **Contrôle d'accès basé sur les rôles (RBAC) :**
  - Définir des rôles avec des privilèges spécifiques (accès aux indices, alias, documents, champs, etc.).
  - Associer ces rôles aux utilisateurs ou groupes.
  - Possibilité d'utiliser des services externes (Active Directory, LDAP) via des DN (Distinguished Names).

*Les images ci-dessous illustrent la hiérarchie et la définition des rôles :*

![Diagramme X‑Pack Security](https://github.com/user-attachments/assets/e8004837-be41-473f-81fe-6724c3611795)
![Définition des Rôles](https://github.com/user-attachments/assets/80557d71-e3be-4c06-8d75-adba22b92489)

---

## Vidéo 4 : Installing FileBeat

### Qu'est-ce que FileBeat ?
- **FileBeat** est un agent léger qui collecte les fichiers de logs sur vos serveurs et les transmet à Logstash ou directement à Elasticsearch.
- Il est conçu pour avoir une faible empreinte système, permettant ainsi la collecte de logs sur de nombreux serveurs sans surcharger les ressources.

### Étapes d'Installation et de Configuration

1. **Installation et Téléchargement d'un Fichier de Log :**
   ```bash
   curl 127.0.0.1:9200
   sudo apt-get install filebeat=8.17.2
   wget http://media.sundog-soft.com/es/access_log
   ```
2. **Configuration de FileBeat :**
   - Se rendre dans le répertoire des modules :
     ```bash
     cd /etc/filebeat/modules.d
     sudo mv apache.yml.disabled apache.yml
     sudo nano apache.yml
     ```
   - Modifier la configuration pour définir les chemins des logs (par exemple) :
     ```yaml
     paths:
       - "/home/student/logs/access*"
       - "/home/student/logs/error*"
     ```
3. **Démarrage de FileBeat et Vérification :**
   ```bash
   sudo /bin/systemctl start filebeat.service
   curl -XGET localhost:9200/_cat/indices?
   ```
   *Vérifiez qu’un index FileBeat (par exemple, `filebeat-*`) a bien été créé dans Elasticsearch.*

---

## Vidéo 5 : Analyzing Logs With Kibana

### Concepts et Outils Kibana
- **Kibana** est l'interface graphique qui permet d'explorer, visualiser et analyser les données indexées dans Elasticsearch.
- **Data Views :**  
  - Permettent de définir un pattern pour les indices à explorer (par exemple, `filebeat-*`).
- **Discover :**  
  - Outil pour rechercher et filtrer les documents en temps réel.
- **Dashboards :**  
  - Visualisations préconfigurées ou créées par l'utilisateur pour suivre l'activité et les tendances (par exemple, accès et erreurs Apache).

### Mise en Pratique
1. **Configuration des Dashboards :**
   - Dans le terminal, lancer la commande suivante depuis le répertoire FileBeat pour importer les dashboards préconfigurés :
     ```bash
     cd /usr/share/filebeat
     sudo filebeat setup --dashboards
     ```
2. **Création d'une Data View dans Kibana :**
   - Ouvrir Kibana (généralement à [http://127.0.0.1:5601](http://127.0.0.1:5601)).
   - Aller dans **Management > Stack Management > Data Views**.
   - Créer une Data View avec le pattern `filebeat-*`.
3. **Utilisation de Discover pour Analyser les Logs :**
   - Dans Kibana, aller dans **Analytics > Discover** et sélectionner la Data View `filebeat-*`.
   - Ajuster l'intervalle de temps (par exemple, du 29 Avril 2017 au 6 Mai 2017).
   - Appliquer des filtres pour visualiser des champs spécifiques, par exemple :
     - Rechercher les documents avec un certain code HTTP.
     - Modifier un filtre pour n'afficher que les logs avec un code `500` (cliquez sur le filtre, éditez-le, choisissez "is", et entrez "500").
   - Cela permet de voir l'heure précise d'une erreur.

4. **Utilisation des Dashboards :**
   - Kibana importe des dashboards par défaut via FileBeat.
   - Par exemple, le dashboard "Filebeat Apache" affiche les logs d'accès et d'erreur.
   - Vous pouvez interagir avec les filtres de ces dashboards pour affiner les résultats.

# 3.2. Advanced Elasticsearch Operations and Cloud Deployment

## Vidéo 1 : Choosing the Right Number of Shards

### Théorie
- **Index et Shards :**
  - Un index est divisé en plusieurs shards, qui sont des sous-index basés sur un hachage des documents.
  - Chaque shard est un index Lucene autonome et peut être distribué sur différents nœuds.
- **Primary et Replica Shards :**
  - Les shards primaires contiennent les données originales.
  - Les shards de réplique fournissent redondance et tolérance aux pannes.
- **Choisir le bon nombre de shards :**
  - Le nombre optimal dépend des données et des charges de travail.
  - Il est recommandé de commencer avec un seul shard sur un serveur identique à la production, tester avec des documents réels, puis augmenter le nombre de shards (ou ajouter des réplicas) en fonction des besoins.

### Points Clés
- Vous pouvez surallouer des shards dans un premier temps, mais attention à ne pas en faire trop.
- Les réplicas peuvent être ajoutés ultérieurement pour améliorer la lecture si vous disposez de matériel supplémentaire.

---

## Vidéo 2 : Adding Indices as a Scaling Strategy

### Théorie
- **Stratégie d’évolutivité avec plusieurs indices :**
  - Créer de nouveaux indices pour accueillir les nouvelles données tout en permettant de rechercher sur plusieurs indices.
  - Utiliser des alias d’indices pour simplifier les requêtes sur des ensembles d’indices.
  
### Commandes Pratiques
- **Afficher le nombre de réplicas pour un index :**
  ```bash
  GET shakespeare/_settings
  ```
- **Créer un nouvel index avec un nombre défini de shards et réplicas :**
  ```bash
  PUT testindex
  {
    "settings": {
      "number_of_shards": 3,
      "number_of_replicas": 1
    }
  }
  ```

---

## Vidéo 3 : Index Alias Rotation

### Théorie
- **Alias d'Index :**
  - Les alias permettent de faire référence à plusieurs indices ou de rediriger les requêtes vers un nouvel index sans modifier les applications.
  - Très utile pour les données basées sur le temps (logs) où vous souhaitez garder l'historique tout en travaillant sur les données actuelles.

### Exemple Pratique – Rotation d'Aliases
```bash
POST /_aliases
{
  "actions": [
    {"add":     {"index": "logs_2017_06", "alias": "logs_current"}},
    {"remove":  {"index": "logs_2017_05", "alias": "logs_current"}},
    {"add":     {"index": "logs_2017_06", "alias": "logs_last_3_months"}},
    {"remove":  {"index": "logs_2017_03", "alias": "logs_last_3_months"}}
  ]
}
```
*Explication :* On associe le nouvel index aux alias utilisés pour rechercher les données actuelles et les données des derniers mois, tout en retirant les alias des anciens indices.

---

## Vidéo 4 : Index Lifecycle Management (ILM)

### Théorie
- **Phases d'ILM :**
  - **Hot:** Données récentes pour l’indexation rapide.
  - **Warm:** Données moins utilisées, stockage moins coûteux.
  - **Cold:** Stockage à bas coût pour des données rarement consultées.
  - **Frozen:** Archivage des données pour conformité.
  - **Delete:** Suppression des données obsolètes.
- **Utilité :**  
  Automatiser la gestion du cycle de vie des indices pour optimiser les performances et la gestion du stockage.

### Exemple Pratique – Définir une Politique ILM
```bash
PUT _ilm/policy/datastream_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_size": "50gb",
            "max_age": "30d"
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

### Exemple Pratique – Template d'Index avec ILM
```bash
PUT _template/datastream_template
{
  "index_patterns": ["datastream-*"],
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1,
    "index.lifecycle.name" : "datastream_policy",
    "index.lifecycle.rollover_alias" : "datastream"
  }
}
```

---

## Vidéo 5 : Choosing Your Cluster's Hardware

### Théorie
- **RAM :**  
  - La mémoire est souvent le facteur limitant (bouteille d'étranglement).
  - Idéalement, 64GB par machine : environ 32GB pour Elasticsearch et 32GB pour le système (OS et cache Lucene).
- **Stockage :**
  - Utiliser RAID0 pour profiter de la redondance offerte par le cluster.
  - Éviter d’utiliser un NAS pour de meilleures performances.
- **CPU et Réseau :**
  - Le CPU est moins critique que la RAM.
  - Un réseau rapide est essentiel pour des performances optimales.

---

## Vidéo 6 : Heap Sizing

### Théorie
- **Heap Size :**
  - La taille par défaut (1GB) est souvent insuffisante.
  - Il est conseillé d’allouer environ la moitié de la mémoire physique à Elasticsearch, le reste servant à Lucene pour le caching.
  - Attention : ne pas dépasser 32GB pour éviter des problèmes de gestion de la mémoire (pointeurs).

### Exemple Pratique
```bash
export ES_HEAP_SIZE=10g
# ou
ES_JAVA_OPTS="-Xms10g -Xmx10g" ./bin/elasticsearch
```

---

## Vidéo 7 : Monitoring

### Théorie
- **X-Pack :**
  - Ancienne extension de l’Elastic Stack, maintenant intégrée par défaut.
  - Fournit des fonctionnalités de sécurité, monitoring, alerting, reporting, graph et machine learning.
- **Accès :**
  - Dans Kibana, via **Management > Stack Monitoring**.

---

## Vidéo 8 : Troubleshooting Common Issues

### Contexte
Dans cette section, nous abordons les problèmes courants pouvant survenir dans un cluster Elasticsearch et proposons des solutions pour les résoudre. Parmi ces problèmes, on retrouve notamment des erreurs liées aux snapshots, à la configuration du chemin des backups, et à des problèmes d'allocation des shards.

---

### Modification de la Configuration pour les Snapshots

Pour créer des snapshots, il faut définir un chemin de repository dans le fichier de configuration `elasticsearch.yml` :

1. **Modifier la configuration :**
   ```yaml
   path.repo: ["/var/backups/elasticsearch"]
   ```
2. **Créer le dossier de backups et ajuster les droits :**
```bash
sudo mkdir -p /var/backups/elasticsearch
sudo chown -R elasticsearch:elasticsearch /var/backups/elasticsearch
sudo chmod -R 750 /var/backups/elasticsearch
```
3. **Redémarrer Elasticsearch pour appliquer les modifications :**
```bash
sudo systemctl restart elasticsearch.service
```
## Création et Gestion des Snapshots
### Exemple de commandes pour gérer les snapshots :

* **Créer le repository de snapshots :**
```bash
curl --request PUT "localhost:9200/_snapshot/backup-repo" --data-raw '{
  "type": "fs",
  "settings": {
    "location": "/var/backups/elasticsearch/backup-repo"
  }
}'
```
* **Créer un snapshot :**
```bash
curl --request PUT localhost:9200/_snapshot/backup-repo/snapshot-1
```
* **Obtenir des informations sur le snapshot :**
```bash
curl --request GET localhost:9200/_snapshot/backup-repo/snapshot-1?pretty
```
* **Monitorer l'avancement du snapshot :**
```bash
curl --request GET localhost:9200/_snapshot/backup-repo/snapshot-1/_status
```
* **Restaurer un snapshot :**
```bash
curl --request POST /_all/_close
curl --request POST _snapshot/backup-repo/snapshot-1/_restore
```
## Explication d'une Erreur Courante : "Compressor detection can only be called on some xcontent bytes or compressed xcontent bytes"
**Erreur :**

```arduino
"Compressor detection can only be called on some xcontent bytes or compressed xcontent bytes"
```
### Pourquoi cette erreur se produit-elle ?


* Cette erreur se produit généralement lorsque le contenu envoyé à Elasticsearch n'est pas correctement formaté ou encodé.
* Elle peut apparaître lors d'une opération POST (par exemple, lors d'une tentative d'indexation ou de reroute) si le corps de la requête n'est pas un JSON valide ou contient des caractères inattendus.
### Que faire ?

* **Vérifier la syntaxe de la requête** : Assurez-vous que le JSON envoyé est bien formatté.
* **Contrôler l'encodage des données** : Confirmez que le contenu est correctement encodé et qu'il ne contient pas de données corrompues.
* **Exemple d'une opération de reroute** :
Si vous forcez l'allocation d'un shard primaire vide, utilisez une commande correctement formattée :

```bash
curl --request POST "localhost:9200/_cluster/reroute?pretty" --data-raw '{
  "commands": [
    { "allocate_empty_primary": {
        "index": "test",
        "shard": 1,
        "node": "node-1",
        "accept_data_loss": "true"
      }
    }
  ]
}'
```
_Explication :_  
Cette commande force l'allocation d'un shard primaire vide pour l'indice "test" sur le nœud "node-1". L'option `"accept_data_loss"`: "true" est nécessaire, car cette opération entraîne la perte de toutes les données du shard concerné.
## Autres Astuces de Dépannage
* **Afficher les logs pour diagnostiquer les erreurs :**

```bash
sudo tail -n 500 /var/log/elasticsearch/elasticsearch.log | grep ERROR
```
_Utilité_ : Permet de repérer rapidement les erreurs et de comprendre leur origine.

* **Bootstrap Memory Locking :**

Dans `/etc/elasticsearch/elasticsearch.yml`, décommentez la ligne suivante pour empêcher l'échange de la mémoire :
```yaml
bootstrap.memory_lock: true
```
Si des erreurs surviennent, modifiez le fichier d'unité systemd pour augmenter `LimitMEMLOCK` :
```ini
[Service]
LimitMEMLOCK=infinity
```
* **onfiguration de la JVM** : Pour ajuster la taille du heap, modifiez le fichier `jvm.options` :

```bash
sudo nano /etc/elasticsearch/jvm.options
```
Ajoutez ou modifiez les lignes suivantes :

```diff
-Xms1g
-Xmx1g
```
Puis redémarrez Elasticsearch :

```bash
sudo systemctl restart elasticsearch.service
```
* **Vérifier l'allocation des shards :**

```bash
curl localhost:9200/_cat/shards?v
curl localhost:9200/_cluster/allocation/explain?pretty
```
_Utilité_ : Pour s'assurer que tous les shards (primaires et réplicas) sont correctement alloués dans le cluster.


## Vidéo 9 : Failover in Action - Part 1

### Théorie
- **Failover :**
  - Procédure pour redémarrer ou remplacer des nœuds sans interrompre le service.
  - L’objectif est de maintenir le cluster opérationnel en cas de défaillance.
  - L'état "green" indique que tous les shards (primaires et réplicas) sont assignés. L'état "yellow" signifie que seules les primaires sont assignées.

### Procédure de Rolling Restart
1. Arrêter l’indexation de nouvelles données.
2. Désactiver l'allocation des shards :
   ```bash
   PUT _cluster/settings
   {
     "persistent": { "cluster.routing.allocation.enable": "primaries" }
   }
   ```
3. Arrêter un nœud, effectuer la maintenance, puis redémarrer le nœud.
4. Réactiver l'allocation des shards :
   ```bash
   PUT _cluster/settings
   {
     "persistent": { "cluster.routing.allocation.enable": null }
   }
   ```
5. Vérifier la santé du cluster :
   ```bash
   curl localhost:9200/_cluster/health?pretty
   ```

---

## Vidéo 10 : Index Design Changes

### Théorie
- **Paramètres Dynamiques vs Statiques :**
  - **Dynamiques :** Modifiables après création de l'index (ex. `number_of_replicas`, `refresh_interval`).
  - **Statiques :** Fixes après création (ex. `number_of_shards`, codec).
- **Réindexation et Shard Management :**
  - Pour réduire le nombre de shards, on utilise l’opération "shrink".
  - Pour augmenter le nombre de shards, on utilise l’opération "split".

### Commandes Pratiques
- **Shrink (Réduire les shards) :**
  ```bash
  POST /{source-index}/_shrink/{target-index-name}
  ```
- **Split (Augmenter les shards) :**
  ```bash
  POST /{source-index}/_split/{target-index-name}
  ```

---

## Vidéo 11 : Snapshots

### Théorie
- **Snapshots :**
  - Permettent de sauvegarder l’état d’un index et de restaurer les données en cas de besoin.
  - Essentiels pour la continuité de service et la récupération après sinistre.

### Commandes Clés
- **Créer un Snapshot :**
  ```bash
  PUT _snapshot/backup-repo/snapshot-1
  ```
- **Obtenir des Informations sur un Snapshot :**
  ```bash
  GET _snapshot/backup-repo/snapshot-1
  ```
- **Monitorer le Snapshot :**
  ```bash
  GET _snapshot/backup-repo/snapshot-1/_status
  ```
- **Restaurer un Snapshot :**
  ```bash
  POST /_all/_close
  POST _snapshot/backup-repo/snapshot-1/_restore
  ```

---

## Vidéo 12 : Snapshots Lifecycle Management

### Théorie
- **SLM (Snapshot Lifecycle Management) :**
  - Automatise la création, la rétention et la suppression des snapshots.
  - Permet de définir une politique (schedule, repository, config.indices, retention).

### Exemple Pratique
1. **Configurer le dossier et le path dans `elasticsearch.yml` :**
   ```bash
   sudo mkdir -p /mnt/shared/es
   sudo chown -R elasticsearch:elasticsearch /mnt/shared/es
   sudo chmod 750 /mnt/shared/es
   sudo -su elasticsearch
   echo 'path.repo: ["/mnt/shared/es"]' >> /etc/elasticsearch/elasticsearch.yml
   ```
2. **Définir un Repository de Snapshots :**
   ```bash
   curl --location --request PUT 127.0.0.1:9200/_snapshot/backup_repository --data-raw '{
     "type": "fs",
     "settings": { "location": "/mnt/shared/es/backup_repository" }
   }'
   ```
3. **Créer une Politique SLM :**
   ```bash
   curl --location --request PUT '127.0.0.1:9200/_slm/policy/backup_policy_daily' --data-raw '{
     "schedule": "0 03 3 * * ?",
     "name": "<backup-{now/d}>",
     "repository": "backup_repository",
     "config": { "indices": ["*"] },
     "retention": { "expire_after": "60d" }
   }'
   ```
4. **Afficher la Politique SLM :**
   ```bash
   curl 127.0.0.1:9200/_slm/policy/backup_policy_daily?pretty
   ```
5. **Exécuter la Politique pour Créer un Snapshot :**
   ```bash
   curl --location --request POST 127.0.0.1:9200/_slm/policy/backup_policy_daily/_execute
   ```

---

## Vidéo 13 : Rolling Restarts

### Théorie
- **Rolling Restarts :**
  - Procédure pour redémarrer les nœuds du cluster un par un afin de minimiser l'impact sur la disponibilité.
  - Objectif : Assurer que le cluster redevient "green" (tous les shards primaires et réplicas assignés).

### Procédure et Commandes
1. **Désactiver l'Allocation des Shards :**
   ```bash
   PUT _cluster/settings
   {
     "persistent": { "cluster.routing.allocation.enable": "primaries" }
   }
   ```
2. **Arrêter un Nœud, Effectuer la Maintenance et Redémarrer :**
   ```bash
   sudo systemctl stop elasticsearch-node2.service
   sudo systemctl start elasticsearch-node2.service
   ```
3. **Réactiver l'Allocation des Shards :**
   ```bash
   PUT _cluster/settings
   {
     "persistent": { "cluster.routing.allocation.enable": null }
   }
   ```
4. **Vérifier la Santé du Cluster :**
   ```bash
   curl localhost:9200/_cluster/health?pretty
   ```

---

## Vidéo 14 : Uptime Monitoring with Heartbeat

### Théorie
- **Heartbeat :**
  - Agent de monitoring qui vérifie périodiquement la disponibilité des services (ex. Elasticsearch, Kibana).
  - Permet de surveiller l’état des composants de l’Elastic Stack.

### Exemple Pratique
1. **Installer et Activer Heartbeat :**
   ```bash
   sudo apt-get install heartbeat-elastic
   sudo systemctl enable heartbeat-elastic
   sudo systemctl start heartbeat-elastic
   ```
2. **Configurer Heartbeat :**
   - Modifier `/etc/heartbeat/heartbeat.yml` pour activer le reload automatique et ajuster les paramètres de monitoring.
3. **Redémarrer et Vérifier le Service :**
   ```bash
   sudo systemctl start heartbeat-elastic.service
   sudo journalctl -u heartbeat-elastic.service -f
   ```
4. **Configurer des Moniteurs TCP et HTTP :**
   Dans le fichier `lecture-monitors.yml` (situé dans `/etc/heartbeat/monitors.d/`), configurer des tests sur des ports (ex. 9200, 5601) et sur l'état du cluster.

5. **Vérifier les Logs de Heartbeat :**
   ```bash
   curl localhost:9200/_cat/indices/*heartbeat*?v
   ```

6. **Afficher le status de ce qu'on a précisé dans `lecture-monitors.yml`**
   ```bash
   curl -g --silent localhost:9200/*heartbeat*/_search?q=@timestamp:["now-30s"+TO+"now"] | jq -c '.hits.hits[]._source | [ .url.full, .monitor.status ]'
   ```

7. **Arrêt du service et suppression de l'index**
   ```bash
   sudo systemctl stop heartbeat-elastic.service
   curl --request DELETE 'http://localhost:9200/*heartbeat*'
   ```

# 3.3. Advanced Elasticsearch Operations and Cloud Deployment

# Vidéo 1 : Amazon OpenSearch Service (anciennement Amazon Elasticsearch Service) Part 1 

## 1. Contexte et Historique

- **Contexte juridique et évolution :**
  - À la fin de 2021, un litige sur la licence d'Elasticsearch a conduit Amazon à forker la version open source.
  - Le service est désormais commercialisé sous le nom d'Amazon OpenSearch Service.
  - Kibana a été renommé en "OpenSearch Dashboards".

- **Pourquoi OpenSearch ?**
  - Offre une solution rapide et pratique pour louer et configurer un cluster Elasticsearch sur AWS.
  - Bénéficie d'une intégration étroite avec d'autres services Amazon (Kinesis, Kinesis Firehose, S3, etc.).
  - Permet d'utiliser un cluster compatible avec les API Elasticsearch tout en profitant de fonctionnalités et d'optimisations spécifiques à AWS.

---

## 2. Déploiement et Configuration du Cluster OpenSearch

- **Création d'un Domaine :**
  - Sur AWS, un « domaine » correspond à un cluster OpenSearch.
  - Lors de la création, il faut choisir un nom de domaine (par exemple, `franks-es`).
  - L'interface AWS crée automatiquement un endpoint (adresse serveur et port) pour connecter le cluster.
  
- **Environnement de Déploiement :**
  - **Production, développement ou test :**  
    - Vous pouvez choisir des configurations moins puissantes pour un environnement de test afin de réduire les coûts.
  - **Nombre de zones de disponibilité (AZ) :**
    - Pour une haute disponibilité en production, sélectionnez plusieurs AZ.
    - Pour un usage de test, une seule AZ suffit.

- **Configuration des Instances et des Nœuds :**
  - Choix du type d’instance (par défaut ou personnalisé).
  - Nombre de nœuds :  
    - Un seul nœud pour des tests (ce qui est moins coûteux).
    - Pour un cluster redondant, il est recommandé d’en avoir au moins trois.
  - Possibilité d’utiliser un nœud dédié pour le master, particulièrement en production, afin d’optimiser l’allocation des ressources et la résilience.

- **Stockage :**
  - Le stockage est assuré par EBS. Les paramètres par défaut conviennent pour une mise en service rapide, mais en production, il est préférable de configurer des volumes adaptés aux besoins.

---

## 3. Sécurité et Accès

- **Gestion de la sécurité avec IAM et autres mécanismes AWS :**
  - OpenSearch intègre des fonctionnalités de sécurité basées sur IAM pour gérer les accès.
  - Vous pouvez configurer des politiques d'accès au niveau du domaine pour limiter l'accès par adresse IP.
  - **Exemple :**  
    - Pour rendre le domaine accessible depuis votre adresse IP, vous devez configurer une politique d'accès dans la console AWS.

- **Sécurité fine-grainée :**
  - OpenSearch prend en charge la sécurité fine-grainée, permettant de contrôler l'accès aux index, documents et champs.
  - Possibilité d'intégrer Active Directory, LDAP, ou Amazon Cognito pour la gestion des utilisateurs.
  - Par défaut, si vous n'activez pas la sécurité fine-grainée, le cluster peut être accessible en mode public (mais avec un filtrage IP pour limiter l'accès).

- **Chiffrement :**
  - Vous pouvez choisir d'activer ou non le chiffrement des données en transit (HTTPS) et au repos.
  - Pour simplifier la configuration et éviter de gérer des certificats, il est possible de désactiver le chiffrement (ceci n'est recommandé que pour des tests ou des environnements non sensibles).

---

## 4. Intégration avec les Services AWS

- **Intégration étroite avec d'autres services AWS :**
  - **Kinesis / Kinesis Firehose :**
    - Permettent de transférer facilement des flux de données (logs, métriques) depuis divers services AWS vers OpenSearch.
  - **S3 :**
    - Peut être utilisé pour stocker des données ou des snapshots, facilitant leur importation dans OpenSearch.
  - **EC2 :**
    - Les instances EC2 peuvent être configurées pour envoyer des logs et des métriques directement vers OpenSearch.
  
- **Avantage économique et opérationnel :**
  - La gestion et la mise à l'échelle sont automatisées par AWS, ce qui permet de déployer rapidement un cluster sans avoir à se soucier de l'infrastructure sous-jacente.
  - En choisissant des configurations de test (par exemple, une seule AZ et un seul nœud), vous pouvez réduire les coûts lors de la phase d'expérimentation.

---

## 5. Mise en Place Pratique

### Étapes de Création du Cluster
1. **Connexion à AWS Console :**
   - Connectez-vous à votre compte AWS.
   - Recherchez "Opensearch Service" dans la barre de recherche.

2. **Création d'un Domaine :**
   - Cliquez sur "Create a new domain".
   - Donnez un nom à votre domaine (ex. `franks-es`).
   - Sélectionnez l'environnement (développement/test pour économiser de l'argent).
   - Configurez le nombre de zones de disponibilité (une seule AZ pour le test).
   - Choisissez le type d’instance et le nombre de nœuds (commencez avec un seul nœud).

3. **Configuration Réseau :**
   - Pour tester depuis votre propre machine, configurez l'accès public.
   - Limitez l'accès via une politique d'IP pour autoriser uniquement votre adresse.

4. **Paramètres de Sécurité :**
   - Désactivez la sécurité fine-grainée si vous ne souhaitez pas gérer le chiffrement et les certificats (pour simplifier le test).
   - Notez que, en production, il est recommandé d'activer ces fonctionnalités pour protéger vos données.

5. **Finalisation et Déploiement :**
   - Validez la configuration et créez le domaine.
   - Attendez quelques minutes que le cluster soit déployé.
   - Une fois créé, l'endpoint sera affiché, que vous pourrez utiliser avec des outils comme curl ou via OpenSearch Dashboards.

# Vidéo 2 : Amazon OpenSearch Service (anciennement Amazon Elasticsearch Service) Part 2

## 1. Démarrage et Vérification du Cluster

- **Déploiement du Cluster :**
  - Une fois la configuration soumise dans la console AWS, le cluster est créé (cela peut prendre 10 à 15 minutes).
  - Pour des raisons économiques, l'exemple utilise un cluster à un seul nœud.
  - AWS fournit un endpoint public qui sert à communiquer avec le cluster.

- **Test de l’Endpoint :**
  - Dans la console AWS, copiez l’endpoint fourni.
  - Depuis votre terminal, utilisez une commande curl pour vérifier l’accès :
    ```bash
    curl -XGET "https://<votre-endpoint-opensearch>"
    ```
  - La réponse par défaut confirme que le cluster est actif et répond aux requêtes.

---

## 2. Importation de Données

- **Téléchargement du Dataset :**
  - Le dataset utilisé (movies.json) est au format bulk pour faciliter l'importation de quelques films.
  - Téléchargez-le avec :
    ```bash
    wget http://media.sundog-soft.com/es/movies.json
    ```

- **Importation dans le Cluster :**
  - Utilisez la Bulk API pour importer les données dans votre cluster OpenSearch :
    ```bash
    curl -XPUT "https://<votre-endpoint-opensearch>/_bulk?pretty" --data-binary @movies.json
    ```
  - Cette commande charge les documents depuis le fichier movies.json dans le cluster.

- **Vérification de l’Importation :**
  - Pour vérifier que les données ont bien été indexées, effectuez une recherche simple :
    ```bash
    curl -XGET "https://<votre-endpoint-opensearch>/_search?pretty"
    ```
  - La réponse devrait afficher les documents importés (par exemple, les films "Interstellar", "Plan 9 from Outer Space", etc.).

---

## 3. Exploration avec OpenSearch Dashboards

- **Accès aux Dashboards :**
  - OpenSearch Dashboards (l'interface web similaire à Kibana) est accessible via une URL fournie par AWS.
  - Cliquez sur l’URL pour ouvrir l’interface.

- **Création d’un Index Pattern :**
  - Dans OpenSearch Dashboards, accédez à la section de gestion (souvent nommée "Stack Management" ou "Manage").
  - Créez un index pattern pour l'index utilisé (par exemple, "movies").
  
- **Utilisation de Discover :**
  - Allez dans l'onglet Discover pour explorer les données.
  - Vous pouvez filtrer et rechercher des documents (par exemple, rechercher "Interstellar").
  
- **Visualisation :**
  - Même si l’interface ressemble un peu à Kibana ES7, les fonctionnalités sont globalement identiques.
  - Vous pouvez créer et personnaliser des visualisations à partir de vos données importées.

---

## 4. Points de Sécurité et Considérations Financières

- **Sécurité :**
  - Le cluster est configuré pour être accessible depuis l'extérieur, mais l'accès est restreint par une politique d'IP (votre adresse IP).
  - En production, il est recommandé de renforcer la sécurité en utilisant un VPC et en activant la sécurité fine-grainée.

- **Coûts :**
  - Notez que l’utilisation d’Amazon OpenSearch Service engendre des frais.
  - Veillez à arrêter ou supprimer le domaine une fois les tests terminés pour éviter des coûts inutiles.


# Vidéo 3 : The Elastic Cloud

## 1. Contexte et Historique

- **Contexte de l'Offre :**
  - Elastic Cloud est l'offre hébergée officielle d'Elasticsearch par elastic.co.
  - Contrairement à Amazon OpenSearch Service, qui est un fork d’Elasticsearch, Elastic Cloud est fourni et maintenu par les créateurs d’Elasticsearch.
  
- **Choix du Cloud :**
  - Par défaut, Elastic Cloud est déployé sur Google Cloud, mais il est également possible de le faire sur AWS ou Microsoft Azure.
  - L'infrastructure est totalement abstraite pour l'utilisateur, qui n'a pas besoin de gérer les détails sous-jacents.

- **Fonctionnalités Avancées :**
  - Intégration complète des fonctionnalités X-Pack (sécurité, monitoring, alerting, etc.) directement incluses dans l'offre.
  - Elastic Cloud propose la dernière version d'Elasticsearch (par exemple, 8.2.2), contrairement à Opensearch qui est resté sur une version antérieure (7.x).

---

## 2. Déploiement et Configuration du Cluster Elastic Cloud

- **Création d'un Déploiement :**
  - Connectez-vous à elastic.co et cliquez sur "Try Free" pour créer un compte de test gratuit.
  - Créez un nouveau déploiement en donnant un nom à votre domaine (par exemple, `franks-es`).
  - Sélectionnez l'environnement de déploiement (choisissez « développement/test » pour limiter les coûts) et choisissez le fournisseur de cloud (Google Cloud par défaut, ou AWS/Azure si désiré).

- **Configuration du Cluster :**
  - **Nombre de Zones de Disponibilité :**
    - Pour un déploiement de test, une seule zone suffit.
    - En production, plusieurs zones garantissent une haute disponibilité.
  - **Nombre de Nœuds et Type d'Instance :**
    - Pour économiser, vous pouvez commencer avec un seul nœud.
    - Elastic Cloud gère la mise à l'échelle automatiquement en fonction de la charge.
  - **Stockage :**
    - Le stockage est géré automatiquement (basé sur EBS ou autre), avec des paramètres optimisés par défaut.

- **Endpoints et Accès :**
  - Une fois le déploiement terminé (environ 5 minutes), Elastic Cloud fournit un endpoint public pour accéder à votre cluster.
  - L'interface inclut également OpenSearch Dashboards, l'équivalent de Kibana.

---

## 3. Sécurité et Authentification

- **Gestion de la Sécurité :**
  - La sécurité est simplifiée par rapport à Opensearch sur AWS.
  - Elastic Cloud utilise l'authentification HTTP de base avec un nom d'utilisateur (souvent `elastic`) et un mot de passe fourni lors de la création du déploiement.
  
- **Accès Contrôlé :**
  - Même si le déploiement est public pour permettre l'accès externe, vous devez utiliser les identifiants HTTP pour authentifier vos requêtes.
  - Exemple avec curl pour tester l'accès (en incluant l'authentification) :
    ```bash
    curl -XGET "https://<votre-endpoint-elastic-cloud>/_search?pretty" --user elastic:<votre-mot-de-passe>
    ```

- **Simplification :**
  - Aucune configuration complexe d'IAM ou de VPC n'est nécessaire, ce qui simplifie la mise en route, notamment pour des tests ou des environnements de développement.

---

## 4. Importation et Exploration des Données

- **Importation de Données :**
  - Vous pouvez importer des données via la Bulk API.
  - Exemple d'importation d'un dataset de films (movies.json) :
    ```bash
    wget http://media.sundog-soft.com/es/movies.json
    curl -XPUT "https://<votre-endpoint-elastic-cloud>/_bulk?pretty" --user elastic:<votre-mot-de-passe> --data-binary @movies.json
    ```
- **Vérification de l'Importation :**
  - Utilisez une commande curl pour rechercher les documents importés :
    ```bash
    curl -XGET "https://<votre-endpoint-elastic-cloud>/_search?pretty" --user elastic:<votre-mot-de-passe>
    ```
- **Exploration via OpenSearch Dashboards :**
  - Connectez-vous à l'interface OpenSearch Dashboards via l'URL fournie.
  - Créez un index pattern (par exemple, pour l'index `movies`) dans la section "Manage" (ou "Stack Management").
  - Utilisez l'onglet Discover pour visualiser et interroger les données importées.
  - Vous pouvez aussi créer des visualisations et des dashboards pour analyser les données (par exemple, visualiser la distribution des ratings).

---

## 5. Intégration et Avantages Additionnels

- **Intégration avec d'Autres Services AWS :**
  - Même si Elastic Cloud peut être déployé sur Google Cloud par défaut, il est possible de l'utiliser avec AWS ou Azure selon vos besoins.
  - Il s'intègre étroitement avec d'autres services Elastic comme APM, Fleet et Enterprise Search, qui ne sont pas disponibles dans l'offre Opensearch d'Amazon.

- **Simplicité et Automatisation :**
  - Elastic Cloud offre une approche presque "serverless" où la gestion de l'infrastructure, la mise à l'échelle et l'optimisation des performances sont automatisées.
  - La configuration est minimale : la plateforme se charge de tout, du déploiement du cluster à l'application des dernières mises à jour d'Elasticsearch.

---

## Conclusion

Elastic Cloud est une solution hébergée par elastic.co qui permet de déployer rapidement un cluster Elasticsearch (maintenant appelé OpenSearch par certains fournisseurs) sans se soucier des détails d'infrastructure.  
- **Avantages :**
  - Déploiement rapide et simplifié sur différents fournisseurs de cloud (Google, AWS, Azure).
  - Intégration native des fonctionnalités avancées (X-Pack, sécurité fine-grainée, etc.).
  - Une solution quasi serverless qui gère la scalabilité et les performances automatiquement.
- **Utilisation :**
  - Idéal pour les environnements de développement, de test ou même pour des déploiements en production nécessitant la dernière version d'Elasticsearch et des fonctionnalités avancées.

# 3.4. Advanced Elasticsearch Operations and Cloud Deployment

# Vidéo 1 : Wrapping Up

## Qu'est-ce que j'ai appris :
* Installing elasticsearh
* Mapping and indexing data
* Searching data
* Importing data
* Aggregating data
* Using kibana
* Using logstash, beats, and the elastic stack
* Elasticsearch operations and deployment
* Using hosted elasticsearch clusters

# 3.5. Quizz Final Advanced Elasticsearch Operations and Cloud Deployment

# Quiz Complet : Système et Sécurité

## **1. Quelle est la première fonction évoquée dans le système ?**  
Réponse : Collecte et envoi des données de journalisation

## **2. Quelles mesures de sécurité sont évoquées ?**  
Réponse : Détection d'intrusion, Contrôle d'accès basé sur les rôles (RBAC), Chiffrement des données

## **3. Quels problèmes peuvent survenir ?**  
Réponse : Mauvaise configuration du serveur, Ressources supprimées ou déplacées, Saisie incorrecte d'URL par les utilisateurs

## **4. Quel avantage offre la modélisation des données ?**  
Réponse : Modélisation de données flexible et analyses en temps réel

## **5. Quelles fonctionnalités de sécurité supplémentaires sont proposées ?**  
Réponse : Contrôle d'accès basé sur les rôles, Journalisation d'audit, Chiffrement des données

## **6. Quelle amélioration de performance est mentionnée ?**  
Réponse : Performances améliorées et options d'analyse

## **7. Quels critères sont pris en compte pour la scalabilité du système ?**  
Réponse : Tolérance aux pannes, Nombre de nœuds de données, Capacité de lecture et d'écriture

## **8. Quel est le but du réglage concernant la localisation des shards ?**  
Réponse : Pour empêcher le déplacement des shards et maintenir la stabilité du cluster

## **9. Quel mécanisme assure la redondance des données ?**  
Réponse : Déclenche la réplication des shards pour garantir la redondance et la disponibilité des données

## **10. Comment le système gère-t-il de grands ensembles de données ?**  
Réponse : Divise un index en morceaux plus petits et gérables pour une meilleure scalabilité et résilience

## **11. Quelles actions sont nécessaires pour la gestion de la rétention des données ?**  
Réponse : Définir les paramètres de rétention, Configurer les dépôts

## **12. Quel objectif vise l’optimisation des requêtes ?**  
Réponse : Pour améliorer la performance des requêtes et augmenter la tolérance aux pannes du cluster

## **13. Quels types de moniteurs sont disponibles ?**  
Réponse : Moniteurs ICMP, Moniteurs TCP, Moniteurs HTTP

## **14. Quels facteurs déterminent la capacité du système ?**  
Réponse : Débit de lecture et d'écriture, Nombre de nœuds de cluster, Type d'applications clientes, Taille d'index anticipée

## **15. Quelle fonctionnalité offre la gestion des alias ?**  
Réponse : Permet de gérer et organiser plusieurs index sous un seul alias

## **16. Quel équilibre est recherché dans la configuration du système ?**  
Réponse : Équilibrer la capacité de lecture et d'écriture avec la tolérance aux pannes et la scalabilité

## **17. Quels avantages apportent les mises à jour gérées ?**  
Réponse : Mises à jour et correctifs gérés, Optimisation des performances, Sauvegardes automatisées

## **18. Pourquoi certaines précautions juridiques sont-elles prises ?**  
Réponse : Pour éviter les litiges liés aux marques déposées

## **19. Quelle méthode d’authentification est utilisée ?**  
Réponse : Authentification IAM intégrée

## **20. Quelle est la première étape pour utiliser le système ?**  
Réponse : Créer un compte sur le site d'Elasticsearch





