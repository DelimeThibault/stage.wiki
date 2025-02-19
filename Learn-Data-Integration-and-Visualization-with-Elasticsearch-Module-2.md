# Vidéo 1 : Aggregations, Buckets, and Metrics

Elasticsearch aggregations can sometimes take the place of hadoop / spark /etc - and return results instantly


"CHATGPT Explique le retour de la commande" 
```bash
curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{

    "aggs": {
        "ratings": {
            "terms": {
                "field": "rating"
            }
        }
    }
}'
```

"Idem CHATGPT quel est la différence et explique le retour (j'ai mis les 2 commandes en dessous avec leurs retour garde les dans la doc si tu troves que c'est utile)"
student@es8:~$ curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{

    "aggs": {
        "ratings": {
            "terms": {
                "field": "rating"
            }
        }
    }
}'
{
  "took" : 27,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 10000,
      "relation" : "gte"
    },
    "max_score" : null,
    "hits" : [ ]
  },
  "aggregations" : {
    "ratings" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 0,
      "buckets" : [
        {
          "key" : 4.0,
          "doc_count" : 53636
        },
        {
          "key" : 3.0,
          "doc_count" : 40094
        },
        {
          "key" : 5.0,
          "doc_count" : 26422
        },
        {
          "key" : 3.5,
          "doc_count" : 26272
        },
        {
          "key" : 4.5,
          "doc_count" : 17102
        },
        {
          "key" : 2.0,
          "doc_count" : 15102
        },
        {
          "key" : 2.5,
          "doc_count" : 11100
        },
        {
          "key" : 1.0,
          "doc_count" : 5622
        },
        {
          "key" : 1.5,
          "doc_count" : 3582
        },
        {
          "key" : 0.5,
          "doc_count" : 2740
        }
      ]
    }
  }
}
student@es8:~$ curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{
    "query": {
        "match": {
            "rating": 5.0
        }
    },
    "aggs": {
        "ratings": {
            "terms": {
                "field": "rating"
            }
        }
    }
}'
{
  "took" : 33,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 10000,
      "relation" : "gte"
    },
    "max_score" : null,
    "hits" : [ ]
  },
  "aggregations" : {
    "ratings" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 0,
      "buckets" : [
        {
          "key" : 5.0,
          "doc_count" : 26422
        }
      ]
    }
  }
}
"Idem (garde au moins la commande curl -XGET et explique la. Le retour c'est toi qui voit si c'est utile de la garder" 
```bash
student@es8:~$ curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{
    "query": {
        "match_phrase": {
            "title": "Star Wars Episode IV"
        }
    },
    "aggs": {
        "avg_ratings": {
            "avg": {
                "field": "rating"
            }
        }
    }
}'
{
  "took" : 67,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 251,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [ ]
  },
  "aggregations" : {
    "avg_ratings" : {
      "value" : 4.231075697211155
    }
  }
}
```



# Vidéo 2 : Histograms

```bash
curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{
    "aggs": {
        "whole_ratings": {
            "histogram": {
                "field": "rating",
                "interval": 1.0
            }
        }
    }
}'
```

```bash
curl -XGET '127.0.0.1:9200/movies/_search?size=0&pretty' -d '
{
    "aggs": {
        "Release": {
            "histogram": {
                "field": "Year",
                "interval": 10
            }
        }
    }
}'
```

# Vidéo 3 : Time Series

```bash
curl -XGET '127.0.0.1:9200/kafka-logs/_search?size=0&pretty' -d '
{
    "aggs": {
        "timestamp": {
            "date_histogram": {
                "field": "@timestamp",
                "calendar_interval": "hour"
            }
        }
    }
}'
```

# Vidéo 4 (Exercise) Generating Histogram Data

## Enoncé exercice : 
When did my site go down on May5, 2017 ? (bucket 500 status) codes by the minute in kafka-logs)

```bash
curl -XGET '127.0.0.1:9200/kafka-logs/_search?size=0&pretty' -d '
{
    "query": {
        "match": {
            "http.response.status_code": 500
        }
    },
    "aggs": {
        "timestamp": {
            "date_histogram": {
                "field": "@timestamp",
                "calendar_interval": "hour"
            }
        }
    }
}'
```

# Vidéo 5 & 6 : Nested Aggregations - Part 1 & 2

Aggregations can be nested for more powerful queries.  
For example, what's the average rating for each Star Wars movie ?  
Let's undertake this as an activity - and show you what can go wrong along the way

"CHATGPT Explique l'erreur, je ne pense pas qu'il est esssentiel de la garder dans la doc." explique juste et fait au mieux comme d'habitude

```bash
student@es8:~$ curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{
    "query": {
        "match_phrase": {
            "title": "Star Wars"
        }
    },
    "aggs": {
        "titles": {
            "terms": {"field": "title"},
            "aggs": {
                "avg_rating": {
                    "avg": {
                        "field": "rating"
                    }
                }
            }
        }
    }
}'
{
  "error" : {
    "root_cause" : [
      {
        "type" : "illegal_argument_exception",
        "reason" : "Fielddata is disabled on [title] in [ratings]. Text fields are not optimised for operations that require per-document field data like aggregations and sorting, so these operations are disabled by default. Please use a keyword field instead. Alternatively, set fielddata=true on [title] in order to load field data by uninverting the inverted index. Note that this can use significant memory."
      }
    ],
    "type" : "search_phase_execution_exception",
    "reason" : "all shards failed",
    "phase" : "query",
    "grouped" : true,
    "failed_shards" : [
      {
        "shard" : 0,
        "index" : "ratings",
        "node" : "ISmt0Bh2Sz-nQZg1QE_jgw",
        "reason" : {
          "type" : "illegal_argument_exception",
          "reason" : "Fielddata is disabled on [title] in [ratings]. Text fields are not optimised for operations that require per-document field data like aggregations and sorting, so these operations are disabled by default. Please use a keyword field instead. Alternatively, set fielddata=true on [title] in order to load field data by uninverting the inverted index. Note that this can use significant memory."
        }
      }
    ],
    "caused_by" : {
      "type" : "illegal_argument_exception",
      "reason" : "Fielddata is disabled on [title] in [ratings]. Text fields are not optimised for operations that require per-document field data like aggregations and sorting, so these operations are disabled by default. Please use a keyword field instead. Alternatively, set fielddata=true on [title] in order to load field data by uninverting the inverted index. Note that this can use significant memory.",
      "caused_by" : {
        "type" : "illegal_argument_exception",
        "reason" : "Fielddata is disabled on [title] in [ratings]. Text fields are not optimised for operations that require per-document field data like aggregations and sorting, so these operations are disabled by default. Please use a keyword field instead. Alternatively, set fielddata=true on [title] in order to load field data by uninverting the inverted index. Note that this can use significant memory."
      }
    }
  },
  "status" : 400
}
```

```bash
curl -XPUT '127.0.0.1:9200/ratings/_mapping?pretty' -d '
{
    "properties": {
        "title": {
            "type": "text",
            "fielddata": "true"
        }
    }
}'
```
"CHATGPT il n'y a plus le message d'erreur mais on a pas le résultat que l'on veut explique pourquoi"

```bash
student@es8:~$ curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{
    "query": {
        "match_phrase": {
            "title": "Star Wars"
        }
    },
    "aggs": {
        "titles": {
            "terms": {"field": "title"},
            "aggs": {
                "avg_rating": {
                    "avg": {
                        "field": "rating"
                    }
                }
            }
        }
    }
}'
{
  "took" : 301,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 1062,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [ ]
  },
  "aggregations" : {
    "titles" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 3424,
      "buckets" : [
        {
          "key" : "star",
          "doc_count" : 1062,
          "avg_rating" : {
            "value" : 3.8587570621468927
          }
        },
        {
          "key" : "wars",
          "doc_count" : 1062,
          "avg_rating" : {
            "value" : 3.8587570621468927
          }
        },
        {
          "key" : "episode",
          "doc_count" : 1009,
          "avg_rating" : {
            "value" : 3.8785926660059467
          }
        },
        {
          "key" : "the",
          "doc_count" : 779,
          "avg_rating" : {
            "value" : 3.7362002567394095
          }
        },
        {
          "key" : "of",
          "doc_count" : 367,
          "avg_rating" : {
            "value" : 3.742506811989101
          }
        },
        {
          "key" : "a",
          "doc_count" : 283,
          "avg_rating" : {
            "value" : 4.196113074204947
          }
        },
        {
          "key" : "1977",
          "doc_count" : 251,
          "avg_rating" : {
            "value" : 4.231075697211155
          }
        },
        {
          "key" : "hope",
          "doc_count" : 251,
          "avg_rating" : {
            "value" : 4.231075697211155
          }
        },
        {
          "key" : "iv",
          "doc_count" : 251,
          "avg_rating" : {
            "value" : 4.231075697211155
          }
        },
        {
          "key" : "new",
          "doc_count" : 251,
          "avg_rating" : {
            "value" : 4.231075697211155
          }
        }
      ]
    }
  }
}
```
```bash
curl -XDELETE 127.0.0.1:9200/ratings

curl -XPUT '127.0.0.1:9200/ratings' -d '
{
    "mappings": {
        "properties": {
            "title": {
                "type": "text",
                "fielddata": "true",
                "fields": {
                    "raw": {
                        "type": "keyword"
                    }
                }
            }
        }
    }
}'

sudo nano IndexRatings.py
Mettre en commentaire le es.indices.delete(index="ratings", ignore=404)
python3 IndexRatings.py
curl -XGET '127.0.0.1:9200/ratings/_mapping?pretty'
```

```bash
student@es8:~$ curl -XGET '127.0.0.1:9200/ratings/_search?size=0&pretty' -d '
{
    "query": {
        "match_phrase": {
            "title": "Star Wars"
        }
    },
    "aggs": {
        "titles": {
            "terms": {
                "field": "title.raw"
            },
            "aggs": {
                "avg_rating": {
                    "avg": {
                        "field": "rating"
                    }
                }
            }
        }
    }
}'
{
  "took" : 18,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 1062,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [ ]
  },
  "aggregations" : {
    "titles" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 7,
      "buckets" : [
        {
          "key" : "Star Wars: Episode IV - A New Hope (1977)",
          "doc_count" : 251,
          "avg_rating" : {
            "value" : 4.231075697211155
          }
        },
        {
          "key" : "Star Wars: Episode V - The Empire Strikes Back (1980)",
          "doc_count" : 211,
          "avg_rating" : {
            "value" : 4.2156398104265405
          }
        },
        {
          "key" : "Star Wars: Episode VI - Return of the Jedi (1983)",
          "doc_count" : 196,
          "avg_rating" : {
            "value" : 4.137755102040816
          }
        },
        {
          "key" : "Star Wars: Episode I - The Phantom Menace (1999)",
          "doc_count" : 140,
          "avg_rating" : {
            "value" : 3.107142857142857
          }
        },
        {
          "key" : "Star Wars: Episode II - Attack of the Clones (2002)",
          "doc_count" : 92,
          "avg_rating" : {
            "value" : 3.157608695652174
          }
        },
        {
          "key" : "Star Wars: Episode III - Revenge of the Sith (2005)",
          "doc_count" : 78,
          "avg_rating" : {
            "value" : 3.4294871794871793
          }
        },
        {
          "key" : "Star Wars: Episode VII - The Force Awakens (2015)",
          "doc_count" : 41,
          "avg_rating" : {
            "value" : 3.8536585365853657
          }
        },
        {
          "key" : "Rogue One: A Star Wars Story (2016)",
          "doc_count" : 27,
          "avg_rating" : {
            "value" : 3.925925925925926
          }
        },
        {
          "key" : "Star Wars: The Last Jedi (2017)",
          "doc_count" : 12,
          "avg_rating" : {
            "value" : 3.125
          }
        },
        {
          "key" : "Star Wars: The Clone Wars (2008)",
          "doc_count" : 7,
          "avg_rating" : {
            "value" : 2.357142857142857
          }
        }
      ]
    }
  }
}
```







