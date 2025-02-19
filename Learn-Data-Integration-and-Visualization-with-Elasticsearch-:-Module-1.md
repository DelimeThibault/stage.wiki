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


1. Télécharger un fichier de log pour l'exemple

```bash
sudo wget media.sundog-soft.com/es/access_log
```

2. Télécharger logstash

```bash
sudo apt install openjdk-8-jre-headless
sudo apt-get update && sudo apt-get install logstash
```

3. Changer le fichier de configuration 

```bash
sudo nano /etc/logstash/conf.d/logstash.conf
```

```bash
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

# Vidéo 6 : Running Logstash

```bash
cd /usr/share/logstash/
sudo bin/logstash -f /etc/logstash/conf.d/logstash.conf
```
Les logs vont défiler. Il faut attendre que ça se finisse. Ctrl+C pour quitter et nous pouvons voir avec une requête elasticsearch "CHATGPT reformule pour dire concrêtement ce que fait cette commande"

```bash
curl -XGET 127.0.0.1:9200/_cat/indices?v
```
Nous pouvons voir ici "CHAPTGPT ??"

```bash
curl -XGET '127.0.0.1:9200/.ds-logs-generic-default-2025.02.18-000001/_search?pretty'
```

Vidéo 7 : How to Export Data from MySQL to Elasticsearch with Logstash

1. Installation de MySQL  
```bash
sudo apt-get update
sudo apt-get install mysql-server
```

2. Installer le fichier data
```bash
wget http://files.grouplens.org/datasets/movielens/ml-100k.zip
unzip ml-100k.zip
```

3. Commencer à travailler avec MySQL

```bash
sudo mysql --local-infile=1 -u root -p
```

```sql
CREATE DATABASE movielens;
Query OK, 1 row affected (0,01 sec)

mysql> CREATE TABLE movielens.movies (
    -> movieID INT PRIMARY KEY NOT NULL,
    -> title TEXT,
    -> releaseDate DATE
    -> );
Query OK, 0 rows affected (0,03 sec)

mysql> set global local_infile=true;
Query OK, 0 rows affected (0,00 sec)

mysql> LOAD DATA LOCAL INFILE 'ml-100k/u.item' INTO TABLE movielens.movies CHARACTER SET latin1 FIELDS TERMINATED BY '|'
    -> (movieID, title, @var3)
    -> set releaseDate = STR_TO_DATE(@var3, '%d-%M-%Y');
USE movielens;
 SELECT * FROM movies WHERE title LIKE 'Star%';
+---------+------------------------------------------------+-------------+
| movieID | title                                          | releaseDate |
+---------+------------------------------------------------+-------------+
|      50 | Star Wars (1977)                               | 1977-01-01  |
|      62 | Stargate (1994)                                | 1994-01-01  |
|     222 | Star Trek: First Contact (1996)                | 1996-11-22  |
|     227 | Star Trek VI: The Undiscovered Country (1991)  | 1991-01-01  |
|     228 | Star Trek: The Wrath of Khan (1982)            | 1982-01-01  |
|     229 | Star Trek III: The Search for Spock (1984)     | 1984-01-01  |
|     230 | Star Trek IV: The Voyage Home (1986)           | 1986-01-01  |
|     271 | Starship Troopers (1997)                       | 1997-01-01  |
|     380 | Star Trek: Generations (1994)                  | 1994-01-01  |
|     449 | Star Trek: The Motion Picture (1979)           | 1979-01-01  |
|     450 | Star Trek V: The Final Frontier (1989)         | 1989-01-01  |
|    1068 | Star Maker, The (Uomo delle stelle, L') (1995) | 1996-03-01  |
|    1265 | Star Maps (1997)                               | 1997-01-01  |
|    1293 | Star Kid (1997)                                | 1998-01-16  |
|    1464 | Stars Fell on Henrietta, The (1995)            | 1995-01-01  |
+---------+------------------------------------------------+-------------+
```

# Vidéo 8 : How to Connect MySQL to Elasticsearch Using Logstash

1. Télécharger le "CHAPTGPT complète" et l'unzip
```bash
wget https://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-j-9.2.0.zip
unzip mysql-connector-j-9.2.0.zip
```

2. Modifier le fichier de conf
```bash 
sudo nano /etc/logstash/conf.d/mysql.conf
```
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

3. Connexion SQL et création du compte student

```bash
sudo mysql -uroot -p
```

```sql
CREATE USER 'student'@'localhost' IDENTIFIED BY 'thib';
GRANT ALL PRIVILEGES ON *.* TO 'student'@'localhost';
FLUSH PRIVILEGES;
```

4. Lancement de logstash 

```bash
cd /usr/share/logstash
sudo bin/logstash -f /etc/logstash/conf.d/mysql.conf
```
"CHATGPT Explique en quoi est-ce utile d'utiliser logstash. De comment est-ce qu'il fonctionne (fichier de conf) un peu tout. Fait un résumé complet pour un débutant qui apprant à l'utiliser et qui ne sait pas trop comment ça marche et comment pourquoi est-ce bien de l'utiliser"
Nous pouvons voir les films défiler si ça fonctionne correctement

5. Afficher les données dans elasticsearch

```bash
curl -XGET 'localhost:9200/movielens-sql/_search?q=title:Star&pretty'
```

# Vidéo 9 : Importing Comma Separated Values (CSV) Data with Logstash
## Exercice

1. Importer le fichier CSV
```bash
mkdir -p /home/student/csv-data
cd /home/student/csv-data && { curl -O https://raw.githubusercontent.com/coralogix-resources/elk-course-samples/master/csv-schema-short-numerical.csv ; cd -; }
```

2. Importer le fichier conf
```bash
sudo wget -P /etc/logstash/conf.d https://raw.githubusercontent.com/coralogix-resources/elk-course-samples/master/csv-read.conf
```

Voici à quoi ressemble le fichier de conf "CHATGPT Garde le fichier de conf dans la doc et explique le !" 

```bash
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
```

3. Lancer "ChatGPT Complète" et afficher avec elasticsearch

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/csv-read.conf
CTRL+C pour quitter Logstash
curl -XGET 127.0.0.1:9200/demo-csv/_search?pretty
```

Voici à quoi ressemble le document :  "CHATGTP Garde le dans la doc pour comparer avec après"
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
```

4. Télécharger un fichier de conf pour un autre exemple
```bash
sudo wget -P /etc/logstash/conf.d https://raw.githubusercontent.com/coralogix-resources/elk-course-samples/master/csv-read-drop.conf
```
Et voici le fichier de conf "CHATGPT Garde le dans la doc également et explique la différence entre celui-la et le précédent et explique pourquoi est-ce mieux."
```bash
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

5. Relancer logstash avec le nouveau fichier de configuration et l'afficher avec elasticsearch

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/csv-read-drop.conf
curl -XGET 127.0.0.1:9200/demo-csv-drop/_search?pretty
```

Voici à quoi ressemble le document : "CHATGPT Compare ce qu'il y avait avec avant. Poruqoi est-ce que c'est mieux mtn ?"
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
```

```bash
curl -XGET 127.0.0.1:9200/demo-csv-drop/_mapping/field/age?pretty
```

# Vidéo 10 : Importing JavaScript Object Notation (JSON) Data with Logstash

1. Télécharger un fichier de log
```bash
mkdir json-data
wget http://media.sundog-soft.com/es/sample-json.log
```

2. Créer un fichier de conf pour ce fichier de log
```bash
cd /etc/logstash/conf.d
sudo nano json-read.conf
```

3. Ajouter la config 
```bash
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

4. Lancer logstash et l'afficher avec elasticsearch
```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/json-read.conf
curl -XGET 127.0.0.1:9200/demo-json/_search?pretty
```

5. Modification du fichier json-drop.conf
```bash
sudo cp json-read.conf json-drop.conf
sudo nano json-drop.conf
```
"CHATGPT explique la différence"
```bash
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
6. Relancer logstash avec le nouveau fichier de configuration et l'afficher avec elasticsearch
"CHATGPT Qu'est-ce qu'il ya de différent : explique"

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/json-drop.conf
curl -XGET 127.0.0.1:9200/demo-json-drop/_search?pretty
```

7. Nouvel exemple => Nouveau fichier de log

```bash
cd ~
cd json-data
wget http://media.sundog-soft.com/es/sample-json-split.log
```

8. Nouveau fichier de configuration

```bash
cd /etc/logstash/conf.d/
sudo nano json-split.conf
```

```bash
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
6. Relancer logstash avec le nouveau fichier de configuration et l'afficher avec elasticsearch

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/json-split.conf
curl -XGET 127.0.0.1:9200/demo-json-split/_search?pretty
```

7. nouvelle version

```bash
sudo cp json-split.conf json-split-structured.conf
sudo nano json-split-structured.conf
```

Le fichier config avec la nouvelle structuration "CHATGPT Explique la différence"
```bash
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

8. Relancer logstash avec le nouveau fichier de configuration et l'afficher avec elasticsearch

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/json-split-structured.conf
curl -XGET 127.0.0.1:9200/demo-json-split-structured/_search?pretty
```
Voici le retour 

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

# Vidéo 12 : Parsing and Filtering Logstash with Grok

"CHATGPT garde cette URL je veux y avoir accès"
https://www.elastic.co/guide/en/logstash/current/plugins-filters-grok.html
https://grokdebugger.com/

"CHATGPT Explique à quoi sert grok avec les mêmes consignes qu'avant"

1. Création de l'environnement et téléchargement de log

```bash
mkdir -p /home/student/03-grok-examples
cd /home/student/03-grok-examples
wget http://media.sundog-soft.com/es/sample.log
wget http://media.sundog-soft.com/es/grok-example.conf
sudo mv grok-example.conf /etc/logstash/conf.d/
```

Voici le fichier de conf avec la partie grok :  
```bash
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
2. Exécution avec logstash
```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/grok-example.conf
curl -XGET '127.0.0.1:9200/demo-grok/_search?pretty' -d '{
"_source": [
"logLevel",
"time",
"logMessage"
]
}'
```

3. Modification du fichier sample.log 
```bash
55.12.32.134 GET /user/id/properties
curl -XDELETE 'http://localhost:9200/demo-grok'
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/grok-example.conf
curl -XGET '127.0.0.1:9200/demo-grok/_search?pretty' -d '{}'
```

"CHATGPT garde le retour et explique la différence avec celui d'arpès et pourquoi est-ce qu'il n'y a plus le message d'erreur _grokparsefailure"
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
      },
```


## Exemple 2

4. Téléchargement d'un nouveau fichier de conf
```bash
wget http://media.sundog-soft.com/es/grok-example-02.conf
sudo mv grok-example-02.conf /etc/logstash/conf.d/
cd /etc/logstash/conf.d/
```

```bash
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

5. Lancement avec logstash

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/grok-example-02.conf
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
      },
```

Et voici le retour
"CHATGPT explique la différence entre les 2"

# Vidéo 13 : Logstash Grok Examples for Common Log Formats

1. Installation de Git
```bash
sudo apt update && sudo apt install git
sudo git clone https://github.com/coralogix-resources/logstash.git /etc/logstash/conf.d/logstash
```

Suivre les commandes sur cette URL 

"Note CHATGPT : Garde cette URL Dans la doc ne la supprime pas"

http://media.sundog-soft.com/es/grok.txt

2. Dans le grok debugger

Le grok pattern :  
```
%{IPORHOST:remote_ip} - %{DATA:user_name} \[%{HTTPDATE:access_time}\] \"%{WORD:http_method} %{DATA:url} HTTP/%{NUMBER:http_version}\" %{NUMBER:response_code} %{NUMBER:body_sent_bytes} \"%{DATA:referrer}\" \"%{DATA:agent}\"
```
Le sample :  
```
73.44.199.53 - - [01/Jun/2020:15:49:10 +0000] "GET /blog/join-in-mongodb/?relatedposts=1 HTTP/1.1" 200 131 "https://www.techstuds.com/blog/join-in-mongodb/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/83.0.4103.61 Safari/537.36"
```

Et nous avons l'output :  
```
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

3. Lancer logstash

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/logstash/nginx/nginx-access-final.conf
```

4. Afficher avec elasticsearch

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
"CHATGPT Explique"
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

5. Changement de fichier avec `iis-final-working.conf`

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/logstash/iis/iis-final-working.conf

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

Et ainsi de suite pour :  
* IIS LOGS
* MONGODB LOGS
* USER AGENT MAPPING AND IP TO GEO LOCATION MAPPING IN LOGS
* ELASTICSEARCH LOGS
* ELASTICSEARCH SLOW LOGS
* AWS ELASTIC LOAD BALANCER
* AWS APPLICATION LOAD BALANCER
* AWS CLOUDFRONT


# Vidéo 14 : Logstasth Input Plug-Ins-Part 1 : Heartbeat
"ChatGPT Explique brièevement comme d'habitude ce qu'est Heartbeat"
```bash
sudo git clone https://github.com/coralogix-resources/logstash-input-plugins.git /etc/logstash/conf.d/logstash-input-plugins
```

Dans le fichier conf : 
```bash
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
```

Exécuter avec logstash et l'afficher avec elasticsearch

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/logstash-input-plugins/heartbeat/heartbeat.conf
curl -XGET 127.0.0.1:9200/heartbeat/_search?pretty -d '{"size": 1}'
```

Le retour :  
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

# Vidéo 15 : Logstash Input Plug-Ins-Parts 2: Generator Input and Dead Letter Queue
"CHATGPT Explique ce qu'est-ce generator. Pourquoi l'utliser. également le principe de dead letter queue"
```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/logstash-input-plugins/generator/generator.conf
curl -XGET 127.0.0.1:9200/generator/_search?pretty -d '{"size": 1}'
```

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

```bash
mkdir /home/student/dlq
sudo chown -R logstash:logstash /home/student/dlq
sudo nano /etc/logstash/logstash.yml
```

Mettre de false à true le dead_letter_queue.enable et mettre le chemin : 

```yml
dead_letter_queue.enable : true
path.dead_letter_queue: /home/student/dlq
```

```bash
sudo /usr/share/logstash/bin/logstash --path.settings /etc/logstash -f /etc/logstash/conf.d/logstash-input-plugins/dead-letter-queue/dlq-data-01-ingest.conf
```

```bash
curl -XGET 127.0.0.1:9200/dlq-sample-data/_search?pretty=true -d '{"track_total_hits": true, "size": 0}'
```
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

```bash
sudo /usr/share/logstash/bin/logstash --path.settings /etc/logstash -f /etc/logstash/conf.d/logstash-input-plugins/dead-letter-queue/dlq.conf
curl -XGET 127.0.0.1:9200/dlq-01/_search?pretty=true -d '{"size": 1}'
```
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

# Vidéo 16 : Logstash Input Plug-Ins-Part 3 : HTTP Poller

# Vidéo 18 : Syslog with Logstash Deep Dive

1. Modification du fichier 50-default.conf et ajouter l'adresse IP local avec le port 10514
```bash
sudo nano /etc/rsyslog.d/50-default.conf

#  Default rules for rsyslog.
#
#                       For more information see rsyslog.conf(5) and /etc/rsyslog.conf

#
*.*                             @@127.0.0.1:10514
# First some standard log files.  Log by facility.
#
auth,authpriv.*                 /var/log/auth.log
*.*;auth,authpriv.none          -/var/log/syslog
#cron.*                         /var/log/cron.log
#daemon.*                       -/var/log/daemon.log
kern.*                          -/var/log/kern.log
#lpr.*                          -/var/log/lpr.log
mail.*                          -/var/log/mail.log
#user.*                         -/var/log/user.log

#
# Logging for the mail system.  Split it up so that
# it is easy to write scripts to parse these files.
#
#mail.info                      -/var/log/mail.info
#mail.warn                      -/var/log/mail.warn
mail.err                        /var/log/mail.err

#
# Some "catch-all" log files.
#
#*.=debug;\
#       auth,authpriv.none;\
#       news.none;mail.none     -/var/log/debug
#*.=info;*.=notice;*.=warn;\
#       auth,authpriv.none;\
#       cron,daemon.none;\
#       mail,news.none          -/var/log/messages

#
# Emergencies are sent to everybody logged in.
#
*.emerg                         :omusrmsg:*

#
# I like to have messages displayed on the console, but only on a virtual
# console I usually leave idle.
#
#daemon,mail.*;\
#       news.=crit;news.=err;news.=notice;\
#       *.=debug;*.=info;\
#       *.=notice;*.=warn       /dev/tty8

```

2. Redémarrer le système de log `rsyslog` et télécharger un nouveau fichier de log à partir de github
```bash
sudo systemctl restart rsyslog.service
sudo git clone https://github.com/coralogix-resources/logstash-syslog.git /etc/logstash/conf.d/logstash-syslog
```

3. Créer un grok pattern
```bash
sudo grep "systemd" /var/log/syslog
```

Copier une ligne et en faire un grok pattern.

4. Configurer le fichier conf
```bash
sudo nano /etc/logstash/conf.d/logstash-syslog/syslog-tcp-forward.conf
et ajout du bon grok pattern.
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/logstash-syslog/syslog-tcp-forward.conf
```

5. On peut voir en temps réel les logs
```bash
sudo ls
```

On peut voir en temps réel les logs défiler.

6. Pour l'avoir avec elasticsearch 

```bash
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/logstash-syslog/syslog-monitoring-syslog.conf
curl -XGET 127.0.0.1:9200/syslog-monitor/_search?pretty -d '{"size: 1"}'
```

# Vidéo 19 : Elasticsearch and Kafta - Part 1

"CHATGPT explique rapidement (comme d'habitude qu'est-ce Kafta et pq l'utiliser avec elasticsearch)"

1. Télécharger le package Kafta
```
wget https://dlcdn.apache.org/kafka/3.9.0/kafka_2.13-3.9.0.tgz
tar -xvf kafka_2.13-3.9.0.tgz
```

2. "CHATGPT : Qu'est-ce que j'ai fait. J'ai lancer zookeper, qu'est-ce que c'est explique"
Lancement du service
```bash
cd kafka_2.13-3.9.0/
sudo bin/zookeeper-server-start.sh config/zookeeper.properties
```

3. "CHATGPT : ??"

Dans un autre terminal : lancement d'un autre service 
```bash
cd kafka_2.13-3.9.0/
sudo bin/kafka-server-start.sh config/server.properties
```

4. "CHATGPT idem, créer le titre et explique"
```bash
sudo bin/kafka-topics.sh --create --bootstrap-server localhost:9092 --replication-factor 1 --partitions 1 --topic kafka--logs
```

# Vidéo 20 : Elasticsearch and Kafka - Part 2
"ChatGTP Explique brièvement la vidéo ne rentre pas dans les détails. et ne l'exercice n'est pas complet du tout
## Intégration : 
```
input {
    kafka {
        bootstrap_servers => "localhost:9092"
        topics => ["kafka-logs"]    
    }
}
```

```bash
sudo apt-get install zookeeperd
tar -xvf kafka_2.13-3.9.0.tgz.1
cd kafka_2.13-3.9.0.tgz
sudo bin/kafka-server-start.sh config/server.properties
```

4. "CHATGPT idem, créer le titre et explique"
```bash
sudo bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic kafka--logs
```

# Vidéo 21 : Elasticsearch and Apache Spark - Part 1

## Qu'est-ce que Apache Spark

* "A fast and general engine for a large-scale data processing"
* A faster alternative to mapreduce
* Spark applications are written in jave, scala, python, or r
* supports sql, streaming, machine learking and graph processing

Flink is nipping at spark's heels, and can also integrate with elasticsearch


1. Télécharger Apache Spark
```bash
wget https://dlcdn.apache.org/spark/spark-3.5.4/spark-3.5.4-bin-hadoop3.tgz
tar -xvf spark-3.5.4-bin-hadoop3.tgz
```

2. Télécharger un fichier csv
```bash
wget http://media.sundog-soft.com/es/fakefriends.csv
```

3. Entrer dans Spark
```bash
./spark-3.5.4-bin-hadoop3/bin/spark-shell --packages org.elasticsearch:elasticsearch-spark-30_2.12:8.2.1
```

# Vidéo 22 : Elasticsearch and Apache Spark - Part 2

1. Importer un package et "CHATgpt complète le titre"
```bash
import org.elasticsearch.spark.sql._
case class Person(ID:Int, name:String, age:Int, numFriends:Int)

def mapper(line:String): Person = {
    val fields = line.split(',')
    val person:Person = Person(fields(0).toInt, fields(1), fields(2).toInt, fields(3).toInt)
    return person
    }
```

2. Importer un packet "ChatGPT complète"
```bash
import spark.implicits._
val lines = spark.sparkContext.textFile("fakefriends.csv")

val people = lines.map(mapper).toDF()

people.saveToEs("spark-friends")
```

3. L'afficher sur elasticsearch

```bash
curl -XGET 127.0.0.1:9200/spark-friends/_search?pretty
```

# Vidéo 23 : (Exercise) Importing Data with Spark

```bash
./spark-3.5.4-bin-hadoop3/bin/spark-shell --packages org.elasticsearch:elasticsearch-spark-30_2.12:8.2.1

import org.elasticsearch.spark.sql._

case class Rating(userID:Int, movieID:Int, rating:Float, timestamp:Int)

def mapper(line:String): Rating = {
    val fields = line.split(',')
    val rating:Rating = Rating(fields(0).toInt, fields(1).toInt, fields(2).toFloat, fields(3).toInt)    
    return rating
}

import spark.implicits._
val lines = spark.sparkContext.textFile("ml-latest-small/ratings.csv")
val header = lines.first()
val data = lines.filter(row => row != header)
val ratings= data.map(mapper).toDF()

ratings.saveToEs("ratings")
```

```bash
curl -XGET 127.0.0.1:9200/ratings/_search?pretty
```








