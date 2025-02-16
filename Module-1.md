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


# Vidéo Quiz 

1) Le schéma pour les documents sont définis par : L'index

2) What purpose do inverted indices serve ? 

They quickly map search terms to documents

3) An index configured for 5 primary shards and 3 replicas would have how many shards in total ?

20

4) Elasticsearch is built only for full-text search of documents

False

