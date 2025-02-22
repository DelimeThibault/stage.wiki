# Cheatsheet : Elastic Stack & Outils Associés

Cette cheatsheet résume les commandes clés et concepts abordés dans la série de vidéos sur Elasticsearch, Kibana, Logstash, Spark, Hadoop, et autres outils de l'Elastic Stack.

---

## Elasticsearch

### 1. Aggregations, Buckets, and Metrics

### Exemple de Commande -XGET pour Trouver un Film**

* **Recherche par Match sur le Titre**  
   Cette commande recherche tous les documents où le champ `title` correspond à "Interstellar".
   ```bash
   curl -XGET '127.0.0.1:9200/movies/_search?pretty' -d '
   {
     "query": {
       "match": {
         "title": "Interstellar"
       }
     }
   }'
   ```
* **Recherche Exacte avec un Champ Keyword**  
  Si le mapping de l'index possède un sous-champ `title.raw` de type keyword pour le tri ou les agrégations, cette commande permet une recherche exacte sur le titre.

   ```bash
   curl -XGET '127.0.0.1:9200/movies/_search?pretty' -d '
   {
     "query": {
       "term": {
         "title.raw": "Interstellar"
       }   
     }
   }'
   ```
- **Aggregation par termes sur "rating" :**
  ```bash
  curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
  {
      "aggs": {
          "ratings": {
              "terms": { "field": "rating" }
          }
      }
  }'
   ```
_Retour_ : Affiche des buckets pour chaque valeur de rating et leur nombre de documents.

* **Filtrage + Agrégation (rating = 5.0) :**

   ```bash
   curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
   {
       "query": { "match": { "rating": 5.0 } },
       "aggs": {
           "ratings": { "terms": { "field": "rating" } }
       }
   }'
   ```
   _Retour_ : Un seul bucket pour 5.0.

* **Aggregation de métriques (avg rating pour "Star Wars Episode IV") :**

   ```bash
   curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
   {
       "query": { "match_phrase": { "title": "Star Wars Episode IV" } },
       "aggs": {
           "avg_ratings": { "avg": { "field": "rating" } }
       }
   }'
   ```
   _Retour_ : La moyenne des ratings pour les documents filtrés.

### Histograms & Time Series
* **Histogram sur le champ "rating" (intervalle 1.0) :**

   ```bash
   curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
   {
       "aggs": {
           "whole_ratings": {
               "histogram": { "field": "rating", "interval": 1.0 }
           }
       }
   }'
   ```
* **Histogram sur "Year" (intervalle 10 ans) :**

   ```bash
   curl -XGET '127.0.0.1:9200/movies/_search?size=0&pretty' -d '
   {
       "aggs": {
           "Release": {
               "histogram": { "field": "Year", "interval": 10 }
           }
       }
   }'
   ```
* **Date Histogram (logs par heure) :**

   ```bash
   curl -XGET '127.0.0.1:9200/kafka-logs/_search?size=0&pretty' -d '
   {
       "aggs": {
           "timestamp": {
               "date_histogram": { "field": "@timestamp", "calendar_interval": "hour" }
           }
       }
   }'
   ```
* **Exercice : Trouver les pannes (500) par heure :**

   ```bash
   curl -XGET '127.0.0.1:9200/kafka-logs/_search?size=0&pretty' -d '
   {
       "query": { "match": { "http.response.status_code": 500 } },
       "aggs": {
       "timestamp": {
               "date_histogram": { "field": "@timestamp", "calendar_interval": "hour" }
           }
       }
   }'
   ```
## Nested Aggregations (Transforms)
* **Erreur initiale d’agrégation sur "title" analysé :**
  * Message d’erreur : _Fielddata is disabled on [title]_.
  * **Solution temporaire** : Activer fielddata (mais regroupe par tokens).
  * **Solution recommandée** : Utiliser un sous-champ `title.raw` de type keyword.
* **Création d’un mapping avec sous-champ "raw" :**

   ```bash
   curl -XDELETE 127.0.0.1:9200/ratings
   curl -XPUT '127.0.0.1:9200/ratings' -d '
   {
       "mappings": {
           "properties": {
               "title": {
                   "type": "text",
                   "fielddata": "true",
                   "fields": { "raw": { "type": "keyword" } }
               }
           }
       }
   }'
   ```
* **Agrégation sur "title.raw" pour obtenir des buckets par film complet :**

   ```bash
   curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
   {
       "query": { "match_phrase": { "title": "Star Wars" } },
       "aggs": {
           "titles": {
               "terms": { "field": "title.raw" },
               "aggs": { "avg_rating": { "avg": { "field": "rating" } } }
           }
       }
   }'
   ```
* **Transform Preview et Création d'une Transformation Définitive :**   
(Voir les exemples détaillés pour la commande `_transform/_preview` et la création du transform avec l'index de destination.)
--- 
## Kibana
### Installation & Configuration
* **Installer Kibana et démarrer le service :**
   ```bash
   sudo apt-get install kibana
   sudo nano /etc/kibana/kibana.yml   # Modifier server.host à 0.0.0.0
   sudo systemctl daemon-reload
   sudo systemctl enable kibana.service
   sudo systemctl start kibana.service
   ```
   _Accès_ : http://127.0.0.1:5601/app/home#/  

### Exploration et Visualisation
* **Création d'une Data View :**
Dans **Stack Management > Data Views > Create Data View**, par exemple avec nom shakespeare et index shakespeare*.
* **Utilisation de Discover, Visualize Library, Kibana Lens, Canvas :**  
Explorer les données, créer des visualisations (bar charts, etc.) et construire des dashboards.
---
## Logstash
### Général
* **Installation et Configuration de Logstash :**
  * Modifier le fichier de configuration pour ingérer des données depuis divers inputs (fichiers, Kafka, etc.) et appliquer des filtres (grok, csv, json).
### Grok
* **Exemple de configuration pour Nginx logs avec grok :**
   ```conf
   input {
     file { path => "/home/student/03-grok-examples/sample.log" start_position =>    "beginning" sincedb_path => "/dev/null" }
   }
   filter {
     grok { match => { "message" => ["%{TIMESTAMP_ISO8601:time} %{LOGLEVEL:logLevel} %{GREEDYDATA:logMessage}"] } }
   }
   output {
     elasticsearch { hosts => "http://localhost:9200" index => "demo-grok" }
     stdout {}
   }
   ```
* Utilisation de plusieurs patterns pour améliorer le parsing (exemple IIS, Nginx, etc.).
### Input Plugins
* **Heartbeat, Generator, Dead Letter Queue (DLQ) :**  
Permettent de générer des événements de test et de gérer les erreurs dans le pipeline.

* _Heartbeat_ : Génère un message "ok" à intervalles réguliers.
* _Generator_ : Génère des événements synthétiques.
* _DLQ_ : Capture les événements qui échouent lors du traitement pour un diagnostic ultérieur.
--- 
## Apache Spark & Hadoop
### Spark
* **Importer des données CSV et indexer dans Elasticsearch :**  
Utilisation des packages `elasticsearch-spark` pour transformer et sauvegarder des DataFrames.

Exemple pour le fichier `ratings.csv` :
   ```scala
   import org.elasticsearch.spark.sql._
   case class Rating(userID: Int, movieID: Int, rating: Float, timestamp: Int)
   def mapper(line: String): Rating = {
       val fields = line.split(',')
       Rating(fields(0).toInt, fields(1).toInt, fields(2).toFloat, fields(3).toInt)
   }
   import spark.implicits._
   val lines = spark.sparkContext.textFile("ml-latest-small/ratings.csv")
   val header = lines.first()
   val data = lines.filter(row => row != header)
   val ratings = data.map(mapper).toDF()
   ratings.saveToEs("ratings")
   ```

---

### Hadoop
* **Installation et Configuration de Hadoop :**  
Installer **Hadoop**, configurer les variables d'environnement, et utiliser un job MapReduce pour traiter les logs avant de les indexer dans Elasticsearch.  
Exemples de commandes pour installer Hadoop, modifier `.bashrc`, et configurer `hadoop-env.sh.`

---
### Filebeat & Elastic Stack Architecture
* **Filebeat :**  
Agent léger qui collecte des logs sur les serveurs et les envoie à Logstash ou Elasticsearch.  
* **Avantages combinés :**  
Évite de surcharger le pipeline et offre une flexibilité pour scaler l'infrastructure.

--- 
### Apache Kafka
* **Installation et Démarrage de Kafka :**  
Télécharger Kafka, démarrer Zookeeper et le serveur Kafka, puis créer un topic.

   ```bash
   wget https://dlcdn.apache.org/kafka/3.9.0/kafka_2.13-3.9.0.tgz
   tar -xvf kafka_2.13-3.9.0.tgz
   cd kafka_2.13-3.9.0/
   sudo bin/zookeeper-server-start.sh config/zookeeper.properties
   sudo bin/kafka-server-start.sh config/server.properties
   sudo bin/kafka-topics.sh --create --bootstrap-server localhost:9092 --replication-factor 1 --partitions 1 --topic kafka--logs
   ```
* **Intégration avec Logstash :**  
Configurer Logstash pour consommer les messages d'un topic Kafka et les indexer dans Elasticsearch.


---
### Kibana Canvas
* **Utilisation de Kibana Canvas :**  
Permet de créer des visualisations personnalisées et interactives en utilisant des données indexées dans Elasticsearch.  
  * Prépare les données (convertir en bulk, etc.).
  * Crée une Data View dans Kibana.
  * Explore et crée des visualisations via Canvas.

--- 
### Transforms
**Data Frame Transforms** :  
Permet de réorganiser et d'agréger des données d'un index source vers un index de destination, afin de créer des dashboards complexes ou contourner des limitations d'agrégations.

---
### Récapitulatif
Utilise cette cheatsheet pour retrouver rapidement :

* Les commandes d’indexation et d’agrégation dans Elasticsearch.
* Les configurations de Logstash pour ingérer et transformer des données.
* Les étapes d’installation et de configuration de Kibana, Spark, Hadoop, Kafka, Filebeat et autres outils.
* Les concepts clés : agrégations, histogrammes, transforms, nested aggregations, et l’architecture globale de l’Elastic Stack.

Cette synthèse couvre les principales commandes et concepts abordés dans les vidéos et permet d’avoir une vue d’ensemble rapide pour se repérer dans l’écosystème Elastic.