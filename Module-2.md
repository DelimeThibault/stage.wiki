# Vidéo 1 : Connecting to your Cluster

##  Connexion SSH 

1) Dans le fichier `C:\ProgramData\VMware\vmnetnat.conf`  

Il faut ajouter les règles en dessous de `[incomingtcp]`  

```
22 = 192.168.227.128:22
9200 = 192.168.227.128:9200
5601 = 192.168.227.128:5601
```

`127.0.0.1` devrait marcher mais j'ai du mettre l'IP réel de ma VM.

2) Redémarrer le service NAT

```
net stop
net start
``` 

3) Installer et activer ssh sur la VM

Installer : `sudo apt-get install openssh-server`  
Activer : `sudo systemctl enable ssh`

4) Pour se connecter en SSH sur mac 

`ssh student@127.0.0.1 -p 22`

# Vidéo 3 : Analysers

Un mapping est une définition de schéma. En voici un exemple :

```
curl -XPUT 127.0.0.1:9200/movies -d ' {
    "mappings" : {
        "properties" : { 
            "year" : {" type" : "date"}
        }
    }
}'
```

Common Mappings : 

```
# Field types
# String, byte, shrt, int, ...

"properties": {
    "user_id" : {
        "type" :
            "long"
    }
}

# Field index 
# Do you want this field indexed for full-text search ?
# Analyzed / Not_analyzed / no

"properties": {
    "genre" : {
        "index" :
            "not_analyzed"
    }
}

# Field Analyzer
# Define your tokenizer and token filter.
# Standard / Whitespace / simple / english etc.

"properties": {
    "description" : {
        "analyzer" :
            "english"
    }
}
```



