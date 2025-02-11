  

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


