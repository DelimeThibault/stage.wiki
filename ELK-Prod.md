Pour importer plusieurs fichier dans logstash : 

```conf
input {
  file {
    path => "/chemin/vers/logs/iaslog*.log"
    start_position => "beginning"
    sincedb_path => "/chemin/vers/sincedb/sincedb"
  }
}

filter {
  xml {
    source => "message"
    target => "event"
    store_xml => true
    force_array => false
  }
  date {
    match => ["[event][Timestamp][content]", "MM/dd/yyyy HH:mm:ss.SSS"]
    target => "@timestamp"
    timezone => "UTC"
  }
  mutate {
    remove_field => ["message"]
    add_field => {
      "source_file" => "%{path}"
    }
  }
}

output {
  elasticsearch {
    hosts => ["http://localhost:9200"]
    index => "iaslog"
  }
}
```

