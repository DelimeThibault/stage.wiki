# Vidéo 1 Data Frame Transforms

## Why transform ? 

* **Performance** e.g. complex dashboards
* **Result Limitations** e.g. the maximum number of buckets returned, or the ordering and filterinf limitations of aggregations

Dimensionality of Data group by specific entities, like fields

### Step ONE DEFINE

- identifier
- source
- pivot
- destination

### Step TWO RUN

- destination index
- assurance validations
- checkpoint

## The Transformation Definition

* pivot.group_by  
aggregate based on Terms, Histograms, Date Histogram

* pivot.aggregations  
Calculate the Average, Max, Min, Sum, Value count, custom metrics, and more

1. Télécharger le fichier de log
Toute la procédure se trouve sur cette URL : http://media.sundog-soft.com/es/transforms-8.txt
```bash











