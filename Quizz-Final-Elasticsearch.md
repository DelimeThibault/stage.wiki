# Synthèse Quiz Elasticsearch

## 1. Contraintes fondamentales de REST
- **Client-Serveur** : Séparation claire entre le client et le serveur.
- **Sans état (Stateless)** : Le serveur ne conserve aucun état entre les requêtes.
- **Cacheabilité (Cacheable)** : Les réponses indiquent leur possibilité d'être mises en cache.
- **Interface Uniforme (Uniform Interface)** : Standardise l'interaction avec les ressources (identification, représentation, hypermédia, etc.).
- **Système en Couches (Layered System)** : Architecture pouvant être composée de plusieurs couches (proxy, load balancer, etc.).
- **Code à la Demande (Code on Demand)** *(optionnel)* : Permet d'envoyer du code (ex. JavaScript) pour étendre les fonctionnalités côté client.

---

## 2. Elasticsearch et REST
- **Méthode HTTP** : Indique l'action à effectuer sur la ressource (GET, POST, PUT, DELETE, etc.).
- **Connexion SSH** :
  - Utiliser un terminal ou une application SSH (PuTTY sur Windows, Terminal sur macOS, client SSH sur Linux).
  - Le port **22** doit être ouvert sur le serveur.
- **Import d'un Document** :
  - Utiliser la méthode `POST` ou `PUT` sur l'URL de l'index (exemple : `curl -X POST "http://localhost:9200/mon_index/_doc"`).
  - Ajouter l'en-tête `Content-Type: application/json`.
  - Fournir le document en JSON dans le corps de la requête (ex. : `-d '{ "champ": "valeur" }'`).

---

## 3. Index Inversé
- Permet de **mapper** les termes aux documents dans lesquels ils apparaissent.
- Facilite une **recherche en texte intégral** rapide en localisant efficacement les documents contenant les termes recherchés.

---

## 4. TF-IDF (Term Frequency - Inverse Document Frequency)
- Mesure l'**importance** d'un terme dans un document par rapport à l'ensemble du corpus.
- Un TF-IDF élevé indique que le terme est fréquent dans le document mais **rare** dans l'ensemble des documents.

---

## 5. Composants de l'Elastic Stack
- **Elasticsearch** : Moteur de recherche et d'analyse distribué.
- **Logstash** : Pipeline de collecte et de transformation des données.
- **Kibana** : Interface de visualisation et d'exploration des données.
- **Beats** : Agents légers pour la collecte des données (Filebeat, Metricbeat, etc.).
- **X-Pack** : Ensemble de fonctionnalités (sécurité, monitoring, alerting, machine learning).

---

## 6. Datatype Flattened dans Elasticsearch
- **Avantages** :
  - Évite l'explosion des mappings lorsque les clés ne sont pas connues à l'avance.
- **Limitations** :
  1. Support limité pour les requêtes complexes (absence de structure imbriquée).
  2. Augmentation potentielle de l'espace de stockage avec un grand nombre de clés uniques.
  3. Flexibilité réduite pour interroger individuellement les champs.
  4. Impact possible sur les performances d'indexation en cas de forte variabilité des clés.

---

## 7. Paramètres de Mapping et Stratégies
- **ignore_malformed** : Permet d'ignorer les champs malformés lors de l'indexation.
- **Désactivation du mapping dynamique** : Évite la création automatique de champs non souhaités.
- **Établir des directives claires** pour structurer les données (par exemple, pour les logs).

---

## 8. Champs Keyword vs. Text
- **Keyword** :
  - Utilisé pour des correspondances exactes.
  - Ne subit pas d'analyse (pas de tokenisation ni de stemming).
  - Idéal pour les identifiants, les tags ou les catégories.
- **Text** :
  - Utilisé pour la recherche en texte intégral.
  - Analyse du contenu (tokenisation, mise en minuscule, etc.).
  - Adapté aux longs textes.

---

## 9. Analyse de Texte : Tokenisation et Filtres
- **Tokenisation** : Découpage du texte en unités (tokens, mots).
- **Filtres** : Application de transformations sur les tokens (conversion en minuscules, suppression des stopwords, synonymes, etc.).

---

## 10. Requêtes de Proximité et Floues
- **Requête Fuzzy (Floue)** : Corrige les fautes de frappe et gère les variations d'orthographe.
- **match_phrase avec slop** : Permet de trouver des documents où les termes sont proches, même avec un ordre différent ou des mots supplémentaires.

---

## 11. search_as_you_type
- Améliore l'expérience utilisateur en fournissant des suggestions et des résultats **en temps réel** lors de la saisie de la requête.

---

## 12. Format de Requête JSON
- **Avantages** :
  - Évite les problèmes liés à l'encodage d'URL.
  - Plus lisible et maintenable.
  - Permet des requêtes complexes et imbriquées avec une logique booléenne.

---

## 13. Implémentation d'une Interface de Recherche
- **Configuration des mappings** : Définir correctement les types de champs et les analyseurs.
- **Mise en place de la pagination** : Utiliser `from` et `size` ou `search_after` pour gérer les ensembles de résultats volumineux.
- **Options supplémentaires** :
  - Intégrer `search_as_you_type` pour l'auto-complétion.
  - Utiliser des requêtes avancées (par exemple, `query_string`) selon les besoins.