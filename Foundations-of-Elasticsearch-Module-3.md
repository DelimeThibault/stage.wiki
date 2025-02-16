# Vidéo 1 : Query Lite Interface
Elasticsearch permet d'exécuter des requêtes simples directement dans l'URL grâce à la syntaxe de Query String. Voici quelques exemples :

## Recherche Basique par Titre
Pour afficher les films dont le titre contient "star" :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?q=title:star&pretty"
```
## Recherche avec Conditions Multiples
Pour afficher les films sortis après 2010 et dont le titre contient "trek" :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?q=+year>2010+title:trek&pretty"
```
La même commande peut être écrite en encodant certains caractères spéciaux dans l'URL :

```bash
curl -XGET "127.0.0.1:9200/movies/_search?q=%2Byear%3A%3E2010+%2Btitle%3Atrek&pretty"
```
>Explication :  
La différence entre ces deux versions réside uniquement dans la syntaxe d'encodage de l'URL.
>* Dans la première version, les signes +, > et : sont utilisés directement dans l'URL.  
>* Dans la seconde version, ces caractères spéciaux sont encodés pour respecter les normes URL :  
>   * %2B pour +
>   * %3E pour >
>   * %3A pour :     
>
> L'encodage assure que l'URL est correctement interprétée par le serveur, notamment si elle est passée via des outils ou environnements qui pourraient modifier ces caractères.

# Vidéo 2 : JavaScript Object Notation (JSON) Search In-Depth


