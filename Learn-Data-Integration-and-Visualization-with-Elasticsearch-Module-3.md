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
"GPT explique ce qu'est Hadoop brièvement"














