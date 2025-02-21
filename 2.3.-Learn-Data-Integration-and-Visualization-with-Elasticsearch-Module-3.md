# Vidéo 1 : Installing Kibana

```bash
sudo apt-get install kibana
sudo nano /etc/kibana/kibana.yml
    change server.host to 0.0.0.0

sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable kibana.service
sudo /bin/systemctl start kibana.service
```

kibana is now available on port 5601 : http://127.0.0.1:5601/app/home#/

# Vidéo 2 : Playing with Kibana

1. Dans Stack Management > Data Views > Create Data View
(Dans la page d'accueil au milieu en bas)

Créer une data view avec comme :  
nom : `shakespeare`
index : `shakespeare*`

2. Dans le menu déroulant, Analytics > Discover

Rechercher dans la barre de recherche ce que l'on veut

3. Ne plus afficher other dans advanced

4. Dans le Management > Dev Tools on a le terminal qui remplace l'invite de cmd


# Vidéo 3 : (Exercise) Exploring Data with Kibana

## énoncé : Find the longest shakespeare plays - create a vertical bar chart that aggregates the count of documents by play name in descending order.

1. Analytics > Visualize Library > Create Visualization > Legacy > Aggregation-based > Vertical bar > shakespeare 

2. A droite dans buckets :  
X-axis  
Aggregation : Terms  
Field : play_name.keyword

# Vidéo 4 : Kibana Lens

```bash
sudo apt-get install metricbeat
sudo systemctl start metricbeat
sudo apt install stress

stress --cpu 1 --timeout 120
```
"CHATGPT Explique la commande stress --cpu 1.."

```bash
stress --vm 5 --timeout 180
```
"CHATGPT explique aussi"

# Vidéo 7 : Using the Kibana Canvas

1. Télécharger le fichier log
```bash
wget https://raw.githubusercontent.com/elastic/examples/master/Common%20Data%20Formats/nginx_json_logs/nginx_json_logs

```

2. "ChatGPT ??"
```bash
awk '{print "{\"index\":{}}\n" $0}' nginx_json_logs > nginx_json_logs_bulk
```
3. Mettre des settings dans elasticsearch "GPT reformule et corrige comme d'habitude"
```bash
curl --request PUT "http://localhost:9200/nginx" \
-d '{
   "settings": {
       "number_of_shards": 1,
       "number_of_replicas": 0
   },
   "mappings": {
       "properties": {
           "time": {"type":"date","format":"dd/MMM/yyyy:HH:mm:ss Z"},
           "response": {"type":"keyword"}
       }
   }
}'
```

4. "ChatGPT ??"
```bash
/usr/bin/curl --silent --request POST 'http://localhost:9200/nginx/_bulk' \
--header 'Content-Type: application/x-ndjson' \
--data-binary '@nginx_json_logs_bulk' | jq '.errors'
```

Le retour doit être false "GPT explique pourquoi brièvement comme d'habitude"

5. Aller dans kibana > Dev Tools (127.0.0.1:5601)


# Vidéo 8 : Elasticsearch And Apache Hadoop
"GPT explique ce qu'est Hadoop brièvement (traduit ci-dessous et garde dans la doc si trouve intéressant)
Et en quoi est-ce utilise d'utiliser apache Hadoop. Par rapport à la vidéo et aux exercices que j'ai fait cidessous"

* Multiple computers at once to form a cluster
* Easy to adjust the computing power when needed
* Easily and felxibly expand storage capacity
* Replicas chunks of data and distributes them on separate hardware


1. Vérifier si java est bien installé
```bash
java --version
```

2. Ajouter un utiliser hadoop
```bash
sudo adduser hadoop
sudo usermod -aG sudo hadoop

3. Pour changer d'utilisateur
```bash
su - hadoop
```

4. Télécharger hadoop et le déplacer dans le répertoire local et mettre les droits
```bash
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.3.4/hadoop-3.3.4.tar.gz
tar -xvzf hadoop-3.3.4.tar.gz
sudo mv hadoop-3.3.4 /usr/local/hadoop
sudo chown -R hadoop:hadoop /usr/local/hadoop
```

5. Changer le `.bashrc`
```bash
nano ~/.bashrc
```

Et ajouter tout à la fin :  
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

Appliquer les changements
```bash
source ~/.bashrc

6. Installer javac et "GPT complète"
```bash
sudo apt install default-jdk
which javac # /usr/bin/javac
readlink -f $(which javac) # /usr/lib/jvm/java-21-openjdk-amd64/bin/javac
# Copier le résultat jusque "amd64" pour le mettre dans le fichier de l'étape d'après
```

7. Modifier le fichier `hadoop-env.sh`
```bash
sudo nano $HADOOP_HOME/etc/hadoop/hadoop-env.sh
# Ajouter à la ligne export JAVA_HOME=
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64/
```

8. Créer le mapping "GPT reformule/ajoute"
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

9. Installer git et clone un fichier "GPT complète"
```bash
git clone https://github.com/coralogix-resources/elasticsearch-with-hadoop-mr-lesson.git
sudo apt install maven
mvn clean package
wget https://raw.githubusercontent.com/linuxacademy/content-elastic-log-samples/master/access.log
cp target/eswithmr-1.0-SNAPSHOT.jar .
hadoop jar eswithmr-1.0-SNAPSHOT.jar access.log
```

9.1 Mettre à jour Es-Hadoop dans le fichier `pom.xml` en cas d'erreur 
Mettre la dernière version (voir [site Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/hadoop/current/install.html))
```bash
Modifier 
        <dependency>
            <groupId>org.elasticsearch</groupId>
            <artifactId>elasticsearch-hadoop</artifactId>
            <version>8.9.0</version>
        </dependency>
```

9.2 Refaire un `mvn clean package`

9.3 Et `hadoop jar target/eswithmr-1.0-SNAPSHOT.jar access.log` devrait fonctionner


10. Afficher "GPT ??"
```bash
curl 127.0.0.1:9200/_cat/indices?v
```

## Afficher les résultats sur Kibana
http://127.0.0.1:5601

11. Créer une data view

Management > Kibana > Data Views > Create data view
Name : log  
Index Pattern : log*  
Timestamp field :  dateTime  

12. Visualiser 

## Analytics > Discover

Et mettre choisir en haut à droite dans le calendrier la date que l'on veut (ici 16 May 2015)

On peut ajouter à gauche ce que l'on souhaite. Ici :  
* httpStatus
* size
* url

## On peut mettre un filtre

Dans le champ de recherche ajouter size >= 5000000
Et on peut sélectionner l'intervalle (en haut à gauche) ici : par heure  







