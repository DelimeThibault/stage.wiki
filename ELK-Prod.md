Champ dans une ligne de log :

| Champ                     | Exemple                                  |
|---------------------------|------------------------------------------|
| Timestamp                 | 09/25/2024 13:25:56.236                  |
| Computer-Name             | RADIUS-L1                                |
| Event-Source              | IAS                                      |
| NAS-IP-Address            | 10.12.4.41                               |
| NAS-Identifier            | a205d6ad297a                             |
| Called-Station-Id         | A2-05-D6-AD-29-7A:eduroam                |
| NAS-Port-Type             | 19                                       |
| Service-Type              | 2                                        |
| NAS-Port                  | 64                                       |
| Calling-Station-Id        | 2A-69-C3-1B-73-30                        |
| Connect-Info              | CONNECT 54Mbps 802.11g                   |
| Acct-Session-Id           | F373D05FC5A4AD01                         |
| Acct-Multi-Session-Id     | 920D9572E77C17C4                         |
| Framed-MTU                | 1002                                     |
| Client-IP-Address         | 10.12.4.41                               |
| Client-Vendor             | 0                                        |
| Client-Friendly-Name      | wlw-AP-vlan4                             |
| User-Name                 | HE137581@students.ephec.be               |
| Proxy-Policy-Name         | ephec.be                                 |
| Provider-Type             | 1                                        |
| SAM-Account-Name          | EPHEC\HE137581                           |
| Fully-Qualifed-User-Name  | EPHEC\HE137581                           |
| NP-Policy-Name            | EDUROAM - local access                   |
| Class                     | 311 1 10.4.2.29 09/14/2024 23:25:30 11532326 |
| EAP-Friendly-Name         | Microsoft: Secured password (EAP-MSCHAP v2) |
| Authentication-Type       | 11                                       |
| Packet-Type               | 1                                        |
| Reason-Code               | 0                                        |
| PEAP-Fast-Roamed-Session  | 0                                        | 
| MS-CHAP-Domain            | 014550484543                             |
| Framed-Protocol           | 1                                        |
| Cisco-AV-Pair             | mDNS=true                                |
| Tunnel-Type               | 13                                       |
| Tunnel-Medium-Type        | 6                                        |
| Tunnel-Pvt-Group-ID       | 2734                                     |
| Remote-Server-Address     | 193.190.198.33                           |
| Reply-Message             | Request Denied                           |
| Termination-Action        | 1                                        |
| Session-Timeout           | 180                                      |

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

