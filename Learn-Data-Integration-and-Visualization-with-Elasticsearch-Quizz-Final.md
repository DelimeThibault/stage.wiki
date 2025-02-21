# Quiz Complet : Logstash, Elasticsearch, Kibana, Spark, Hadoop

**1. Quel est l'avantage d'utiliser la centralisation des logs avec Logstash et Elasticsearch ?**  
Réponse : Cela permet de gérer et d'analyser efficacement des logs provenant de multiples sources en un seul endroit  

**2. Quel est le rôle principal du plugin HTTP Poller de Logstash ?**  
Réponse : Extraire périodiquement des données depuis des endpoints HTTP et stocker la réponse dans Elasticsearch  

**3. Quelles configurations peuvent être appliquées via Logstash ?**  
Réponse :  
- Mapper les agents utilisateurs et adresses IP à la géolocalisation  
- Importer des données CSV dans Elasticsearch  
- Surveiller des fichiers de logs pour détecter des changements  

**4. Quelles sources de données Logstash peut-il lire ?**  
Réponse : Apache Kafka, base de données MySQL, Amazon S3  

**5. Quel plugin d'entrée configureriez-vous dans Logstash pour collecter des tweets ?**  
Réponse : Plugin d'entrée Twitter  

**6. Quel plugin Logstash utiliseriez-vous pour extraire périodiquement des données depuis des endpoints HTTP et stocker la réponse dans Elasticsearch ?**  
Réponse : Plugin HTTP Poller  

**7. Quelles étapes sont nécessaires pour configurer Logstash afin de collecter des messages Syslog via une connexion TCP ou la surveillance de fichiers ?**  
Réponse :  
- Configurer un plugin d'entrée TCP  
- Utiliser le plugin d'entrée Syslog  
- Implémenter un plugin de sortie Elasticsearch  
- Utiliser le plugin d'entrée File pour surveiller les fichiers  

**8. Quelles tâches Logstash peut-il effectuer lorsqu'il est intégré avec Apache Spark ?**  
Réponse :  
- Traiter et injecter de grands ensembles de données dans Elasticsearch  
- Charger et parser des données dans Elasticsearch  

**9. Quel filtre Logstash est couramment utilisé pour extraire des motifs à partir de logs non structurés ?**  
Réponse : Filtre Grok  

**10. Quelle configuration est nécessaire pour exporter des données de MySQL vers Elasticsearch via Logstash ?**  
Réponse : Plugin d'entrée JDBC  

**11. Quelles fonctionnalités d'Elasticsearch sont utiles pour identifier l'heure d'une panne de site ?**  
Réponse : Histogrammes de dates  

**12. Quel est l'avantage principal des agrégations imbriquées dans Elasticsearch ?**  
Réponse : Permet de décomposer les données selon plusieurs dimensions  

**13. Quel rôle joue Kibana dans la stack Elastic ?**  
Réponse : Visualisation et exploration des données  

**14. Quelles fonctionnalités propose Kibana dans la stack Elastic ?**  
Réponse :  
- Visualisation via des tableaux de bord  
- Exploration interactive des données  
- Gestion des clusters Elasticsearch  
- Analyse avancée des données avec machine learning  

**15. Quel type d'histogramme utiliseriez-vous pour regrouper des événements en fonction du temps afin d'identifier l'heure d'une panne de site ?**  
Réponse : Histogramme de dates  

**16. Quelles visualisations peut-on inclure dans un dashboard Kibana Lens ?**  
Réponse : Graphique en nuage de points, Diagramme à barres verticales, Zone de texte, Diagramme circulaire, Graphique linéaire  

**17. Quelles visualisations peut-on combiner dans un dashboard Kibana Lens ?**  
Réponse : Diagrammes à barres, Nuages de tags, Diagrammes circulaires  

**18. Quelles étapes sont impliquées dans l'utilisation de SQL avec un index Elasticsearch ?**  
Réponse :  
- Configurer les rôles et permissions pour SQL  
- Utiliser l'API REST SQL pour exécuter des requêtes  
- Rédiger des requêtes SQL dans Kibana Dev Tools  
- Créer des visualisations directement à partir des requêtes SQL  

**19. Comment garantir la compatibilité entre Kibana et Elasticsearch ?**  
Réponse :  
- Utiliser le même numéro de version pour Kibana et Elasticsearch  
- Vérifier la matrice de compatibilité dans la documentation officielle  

**20. Quelle fonctionnalité de Kibana permet de créer des visualisations flexibles basées sur les métriques collectées par Metric Beat ?**  
Réponse : Kibana Visual Builder  

**21. Quelles sont les capacités d'Apache Spark lorsqu'il est intégré à Elasticsearch pour gérer de grands ensembles de données ?**  
Réponse : Streaming de données en temps réel, Transformation efficace des données, Traitement des données en mémoire, Traitement parallèle des données  

**22. Quelles étapes sont impliquées dans le réindexage des données dans Elasticsearch ?**  
Réponse : Création d'un nouvel index, Utilisation de l'API _reindex, Suppression de l'ancien index avant réindexage  

**23. Quelles fonctionnalités sont supportées par les agrégations dans Elasticsearch ?**  
Réponse : Calcul de métriques, Réalisation d'analyses complexes, Regroupement des données  

**24. Quel est l'avantage principal d'Elasticsearch par rapport aux outils traditionnels de traitement de Big Data comme Hadoop ou Spark ?**  
Réponse : Traitement et récupération des données en temps réel  

**25. Quelles opérations peuvent être réalisées grâce aux agrégations imbriquées dans Elasticsearch ?**  
Réponse :  
- Génération d'un histogramme de dates pour des données de ventes  
- Calcul de la note moyenne de chaque film Star Wars  
- Calcul de métriques comme la somme et la moyenne  

**26. Quelle caractéristique de Hadoop permet un traitement parallèle par rapport à Elasticsearch ?**  
Réponse : Le framework MapReduce de Hadoop permet un calcul distribué  

**27. Quelles fonctionnalités peuvent être utilisées pour créer des visualisations dans Kibana ?**  
Réponse : Agrégation Nuage de tags, Workpad Canvas, Kibana Lens  

**28. Quelle fonctionnalité de Kibana permet de créer un workpad pour visualiser des données importées d'un index NGINX ?**  
Réponse : Kibana Canvas  

**29. Quel est le but principal d'utiliser Kibana Canvas ?**  
Réponse : Créer des visualisations personnalisables et des workpads pour présenter les données  

**30. Quel est le rôle principal de Filebeat dans un cluster Elasticsearch ?**  
Réponse : Diffuser en continu des logs dans Elasticsearch à grande échelle