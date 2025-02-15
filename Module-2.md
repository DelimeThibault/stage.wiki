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

### En savoir plus sur les analyseurs

- Filtres de caractères  
Suppriment l'encodage HTML, convertissent & en et.

- Tokeniseur  
Divise les chaînes de caractères en fonction des espaces, de la ponctuation ou des caractères non alphabétiques.

- Filtre de jetons  
Applique des transformations comme la mise en minuscules, la racinisation (stemming), la gestion des synonymes et la suppression des mots vides (stopwords). 


### Choix des analyseurs

- Standard  
Sépare aux limites des mots, supprime la ponctuation, met en minuscules. Bon choix si la langue est inconnue.

- Simple  
Sépare sur tout ce qui n'est pas une lettre et met en minuscules.

- Whitespace  
Sépare uniquement sur les espaces, mais ne met pas en minuscules.

- Langue (ex : anglais)  
Prend en compte les mots vides spécifiques à la langue et applique la racinisation (stemming).  
(La racinisation est une méthode rapide pour réduire un mot à sa racine en supprimant les suffixes et préfixes. ex : étudiant : racine : étudi).

# Vidéo 4 : Import a single Movie through JavaScript Object 

A partir de la connexion SSH, créer un dossier bin dans `/home/student` et créer/modifier le fichier `curl`.

```
mkdir bin
cd bin
nano curl
```  

Dans le fichier curl (qui est un script) on ajoute l'en-tête pour ne pas devoir l'ajouter à chaque fois.:  

```
#!/bin/bash
/usr/bin/curl -H "Content-Type: application/json" "$@"
```

Donner les permissions : `chmod a+x curl`  
Aller dans la racine : `cd ~`  
Mettre à jour le profile : `source .profile`  
Vérifier : `which curl`

Pour mapper une table de film par exemple :  
```
curl -XPUT 127.0.0.1:9200/movies -d ' 
{
    "mappings" : {
        "properties": {
            "year": {
                "type": "date"
            }
        }
    }
}'
```  

Et on a comme retour :  
`{"acknowledged":true,"shards_acknowledged":true,"index":"movies"}`

Pour afficher le mapping :  
```
curl -XGET 127.0.0.1:9200/movies/_mapping

{"movies":{"mappings":{"properties":{"year":{"type":"date"}}}}}
```
Pour mettre un film dans le ??
```
curl -XPUT 127.0.0.1:9200/movies/_doc/109487?pretty -d ' 
{
    "genre" :
        ["IMAX", "Sci-Fi"],
        "title" : "Interstellar",
        "year" : 2014
}'
```
```
{
  "_index" : "movies",
  "_id" : "109487",
  "_version" : 1,
  "result" : "created",
  "_shards" : {
    "total" : 2,
    "successful" : 1,
    "failed" : 0
  },
  "_seq_no" : 0,
  "_primary_term" : 1
}
```  
Pour avoir les films qui sont dans la database : 

```
curl -XGET 127.0.0.1:9200/movies/_search?pretty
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
      "value" : 1,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "movies",
        "_id" : "109487",
        "_score" : 1.0,
        "_source" : {
          "genre" : [
            "IMAX",
            "Sci-Fi"
          ],
          "title" : "Interstellar",
          "year" : 2014
        }
      }
    ]
  }
}
```

# Vidéo 5 :  Inserting Many Movies

Télécharger le fichier avec les documents (ici des films) :

`wget http://media.sundog-soft.com/es8/movies.json`  

L'ajouter à notre index :  

`curl -XPUT 127.0.0.1:9200/_bulk?pretty --data-binary @movies.json`  

On peut voir les différents films dans l'index à présent :  

`curl -XGET 127.0.0.1:9200/movies/_search?pretty`

# Vidéo 6 : Updating Data

Pour modifier un document dans l'index, il faut rajouter un document en entier et il sera modifier avec ces nouvelles valeurs. (=> avec un `-XPUT`)  
On pourra voir que la version du document sera incrémenté.  

On peut également **modifier** un document à proprement dit.  

```
curl -XPOST 127.0.0.1:9200/movies/_update/109487 -d '
{
    "doc": {
        "title": "Interstellar"
    }
}'
```

Et on peut voir avec `curl -XGET 127.0.0.1:9200/movies/_doc/109487?pretty`  

# Vidéo 7 : Deleting data

Pour voir un document avec un mot clé que l'on souhaite (ici "Dark"), `curl -XGET '127.0.0.1:9200/movies/_search?q=Dark&pretty'`  
_(avec '' pour mettre le mot clé + le pretty)._  
Prendre l'ID et supprimer le document : `curl -XDELETE 127.0.0.1:9200/movies/_doc/58559?pretty`



