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

# Vidéo 4 : Introducing Logstash









