### Tableau des Connexions

| **Source**       | **Port Source** | **Câble** | **Destination**     | **Port Destination** | **Interface Serveur** |
|-----------------|-----------------|-----------|---------------------|----------------------|-----------------------|
| Pare-feu (FW)   | Port 1 (WAN)    | WAN         | Internet            | -                    | -                     |
| Pare-feu (FW)   | Port 2 (LAN)    | FW         | SwL3                | Port 1               | -                     |
| SwL3            | Port 2          | L1        | S_10Gb              | OOB Port               | -              |
| S_10Gb          | Port 1         | D1        | Srv1                | enp65s0f0            | Data                  |
| S_10Gb          | Port 2         | D2        | Srv2                | enp65s0f0            | Data                  |
| S_10Gb          | Port 3         | D3        | Srv3                | enp65s0f0            | Data                  |
| SwL3            | Port 3          | M1        | Srv1                | enp8s0f0             | MGT                   |
| SwL3            | Port 4          | M2        | Srv2                | enp8s0f0             | MGT                   |
| SwL3            | Port 5          | M3        | Srv3                | enp8s0f0             | MGT                   |
| SwL3            | Port 6          | T1        | Srv1                | enp8s0f1             | Trunk                 |
| SwL3            | Port 7          | T2        | Srv2                | enp8s0f1             | Trunk                 |
| SwL3            | Port 8          | T3        | Srv3                | enp8s0f1             | Trunk                 |
| SwL3            | Port 9          | MGT FW    | FW                | MGT   | -   |
| SwL3            | Port 10         | PDU       | PDU               | MGT   | -   |


### Explications

- **Pare-feu Palo Alto PA-3020 (FW)** :
  - **Port 1 (WAN)** : Connecté à Internet.
  - **Port 2 (LAN)** : Connecté au port 1 du switch de couche 3 (SwL3). Point d'entrée pour le trafic interne.

- **Switch de couche 3 (SwL3)** :
  - **Port 1** : Connecté au port LAN du pare-feu (FW).
  - **Port 2** : Connecté au port OOB du switch 10Gb (S_10Gb) pour gérer le trafic de données (câble L1).
  - **Ports 3-5** : Connectés aux interfaces de gestion (MGT) des serveurs (Srv1, Srv2, Srv3) via `enp8s0f0` (câbles M1, M2, M3).
  - **Ports 6-8** : Connectés aux interfaces de trunk des serveurs (Srv1, Srv2, Srv3) via `enp8s0f1` (câbles T1, T2, T3).

- **Switch 10Gb (S_10Gb)** :
  - **OOB Port** : Connecté au port 2 du switch de couche 3 (SwL3) pour gérer le trafic de données (câble L1).
  - **Ports 1-3** : Connectés aux interfaces de données (Data) des serveurs (Srv1, Srv2, Srv3) via `enp65s0f0` (câbles D1, D2, D3).

---

### Tableau des Connexions Électriques

| **Appareil**      | **Prise PDU** | **Câble d'Alimentation**|
|-------------------|---------------|-------------------------|
| PDU (à l'arrière)         | Prise 0       | Câble PW0               |
| Serveur 1 (Srv1) | Prise 1       | Câble PW1                |
| Serveur 2 (Srv2) | Prise 2       | Câble PW2                |
| Serveur 3 (Srv3) | Prise 3       | Câble PW3                |
| Switch L3 (SwL3) | Prise 4       | Câble PW4                |
| Switch 10Gb (S_10Gb) | Prise 5     | Câble PW5              |
| Pare-feu (FW)    | Prise 6       | Câble PW6                |
| (Prise 1 dans l'int web du pdu = connexion à d'autres PDU)  |

---
 
# Plan d'Adressage

##  Adressage des Équipements

### Tableau Récapitulatif des Configurations

| Device     | Interface       | VLAN  | Adresse IP        | Description                  |
|------------|-----------------|-------|-------------------|------------------------------|
| FW          | Port 1 (WAN)        | N/A | DHCP             | Connexion vers WAN         |
| FW          | Port 2 (LAN)        | N/A | 192.168.100.254     | Connexion vers SwL3     |
| FW          | N/A                 | N/A | 10.8.0.1 (/24 )     | OpenVPN                 |
| **SwL3**     | Vlan10             | 10  | 192.168.10.254/24   | Management VLAN         |
| **SwL3**     | Vlan20             | 20  | 192.168.20.254/24  | VLAN                     |
| **SwL3**     | Vlan30             | 30  | 192.168.30.254/24  | VLAN                     |
| **SwL3**     | Vlan100            | 100 | 192.168.100.1/24   | VLAN                     |
| **SwL3**     | GigabitEthernet0/1 | 100  | N/A            | Connexion au Firewall (LAN) |
| **SwL3**     | GigabitEthernet0/2 | 10  | N/A              | Connexion Sw_10Gb OOB      |
| **SwL3**     | GigabitEthernet0/3 | 10  | N/A              | Connexion MGT Srv1         |
| **SwL3**     | GigabitEthernet0/4 | 10  | N/A              | Connexion MGT Srv2         |
| **SwL3**     | GigabitEthernet0/5 | 10  | N/A              | Connexion MGT Srv3         |
| **SwL3**     | GigabitEthernet0/6 | TR  | N/A              | Connexion Trunk Srv1       |
| **SwL3**     | GigabitEthernet0/7 | TR  | N/A              | Connexion Trunk Srv2       |
| **SwL3**     | GigabitEthernet0/8 | TR  | N/A              | Connexion Trunk Srv3       |
| **SwL3**     | GigabitEthernet0/9 | 10  | N/A              | Connexion console au FW    |
| **SwL3**     | GigabitEthernet0/10 | 10  | N/A             | Connexion console au PDU   |
| **SwL3**     | GigabitEthernet0/13 | 10  | N/A             | Connexion Vlan 10          |
| **SwL3**     | GigabitEthernet0/13 | 20  | N/A             | Conenxion Vlan 20          |
| **SwL3**     | GigabitEthernet0/13 | 30  | N/A             | Connexion Vlan 30          |
| **Sw10Gb**   | TenGigabitEthernet1/0/1 | N/A  | N/A        | Connexion Data Srv1        |
| **Sw10Gb**   | TenGigabitEthernet1/0/2 | N/A  | N/A        | Connexion Data Srv2        |
| **Sw10Gb**   | TenGigabitEthernet1/0/3 | N/A  | N/A        | Connexion Data Srv3        |
| **Sw10Gb**   | OOB                | N/A  | 192.168.10.98/24 | Connexion OOB au SwL3     |

---

## Routage
  - `192.168.10.0/24` (MGT) Gateway : (`192.168.10.254`).
  - `192.168.20.0/24` (VLAN20) Gateway : (`192.168.20.254`).
  - `192.168.30.0/24` (VLAN30) Gateway : (`192.168.30.254`).