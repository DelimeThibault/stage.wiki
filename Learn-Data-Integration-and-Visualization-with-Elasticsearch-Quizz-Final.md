# Synthèse Quiz Elasticsearch - Logstash - Kibana

## 1. Avantage du logging centralisé avec Logstash et Elasticsearch
- **Réponse :** Permet de gérer et analyser efficacement des logs provenant de multiples sources en un seul endroit.

## 2. Fonction principale du plugin Logstash HTTP Poller
- **Réponse :** Extraire périodiquement des données depuis des endpoints HTTP et stocker la réponse dans Elasticsearch.

## 3. Configurations pouvant être appliquées via Logstash
- **Réponse :** 
  - Mapper les agents utilisateurs et adresses IP à une géolocalisation
  - Importer des données CSV dans Elasticsearch
  - Surveiller des fichiers de logs pour détecter des changements

## 4. Sources de données que Logstash peut lire
- **Réponse :** Apache Kafka, base de données MySQL, Amazon S3

## 5. Plugin d’entrée pour collecter des tweets
- **Réponse :** Twitter input plugin

## 6. Plugin pour extraire périodiquement des données HTTP
- **Réponse :** HTTP Poller plugin

## 7. Étapes pour configurer Logstash pour collecter des Syslogs via TCP et surveiller des fichiers
- **Réponse :** 
  - Configurer un plugin d’entrée TCP
  - Utiliser le plugin d’entrée Syslog
  - Mettre en place un plugin de sortie Elasticsearch
  - Utiliser le plugin File input pour surveiller les fichiers

## 8. Tâches effectuées par Logstash quand il est intégré à Apache Spark
- **Réponse :** 
  - Traiter et envoyer de gros volumes de données vers Elasticsearch
  - Charger et parser des données dans Elasticsearch

## 9. Filtre commun pour extraire des motifs de logs non structurés
- **Réponse :** Grok filter

## 10. Configuration nécessaire pour exporter des données MySQL vers Elasticsearch via Logstash
- **Réponse :** JDBC input plugin

## 11. Fonctionnalités d’Elasticsearch utiles pour identifier l’heure d’une panne de site
- **Réponse :** Date histograms

## 12. Avantage principal des agrégations imbriquées (nested) dans Elasticsearch
- **Réponse :** Permet de décomposer les données selon plus d’une dimension

## 13. Rôle de Kibana dans l’Eastic Stack
- **Réponse :** Visualisation et exploration de données

## 14. Fonctionnalités de Kibana
- **Réponse :** 
  - Création de tableaux de bord pour visualiser des données
  - Exploration de données interactive
  - Gestion de clusters Elasticsearch
  - Analyses avancées avec machine learning

## 15. Type d’histogramme pour regrouper des événements en fonction du temps
- **Réponse :** Date histogram

## 16. Visualisations possibles dans un dashboard Kibana Lens
- **Réponse :** Scatter plot, Vertical bar chart, Text box, Pie chart, Line chart

## 17. Combinaison de visualisations pour un dashboard Kibana Lens
- **Réponse :** Bar charts, Tag Clouds, Pie charts

## 18. Étapes pour utiliser SQL avec Elasticsearch
- **Réponse :** 
  - Configurer les rôles et permissions pour SQL
  - Utiliser l’API REST SQL pour exécuter des requêtes
  - Écrire des requêtes SQL dans Kibana Dev Tools
  - Créer des visualisations directement à partir de SQL

## 19. Comment assurer la compatibilité entre Kibana et Elasticsearch
- **Réponse :** 
  - Utiliser la même version pour Kibana et Elasticsearch
  - Vérifier la matrice de compatibilité officielle

## 20. Fonctionnalité Kibana pour créer des visualisations flexibles avec Metricbeat
- **Réponse :** Kibana Visual Builder
