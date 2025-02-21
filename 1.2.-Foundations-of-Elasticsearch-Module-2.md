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
Copier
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
