### Tableau des Connexions

| **Source**       | **Port Source** | **Câble** | **Destination**     | **Port Destination** | **Interface Serveur** |
|-----------------|-----------------|-----------|---------------------|----------------------|------------------------|
| Pare-feu (FW)   | Port 1 (WAN)    | WAN         | Internet            | -                    | -                    |
| Pare-feu (FW)   | Port 2 (LAN)    | FW         | SwL3                | Port 1               | -                     |
| SwL3            | Port 2          | L1        | S_10Gb              | OOB Port               | -                    |
| SwL3            | Port 3          | M1        | Srv1                | enp8s0f0             | MGT                    |
| SwL3            | Port 4          | M2        | Srv2                | enp8s0f0             | MGT                    |
| SwL3            | Port 5          | M3        | Srv3                | enp8s0f0             | MGT                    |
| SwL3            | Port 6          | T1        | Srv1                | enp8s0f1             | Trunk                 |
| SwL3            | Port 7          | T2        | Srv2                | enp8s0f1             | Trunk                 |
| SwL3            | Port 8          | T3        | Srv3                | enp8s0f1             | Trunk                 |
| S_10Gb          | Port 1         | D1        | Srv1                | enp65s0f0            | Data                  |
| S_10Gb          | Port 2         | D2        | Srv2                | enp65s0f0            | Data                  |
| S_10Gb          | Port 3         | D3        | Srv3                | enp65s0f0            | Data                  |

### Explications

- **Pare-feu Palo Alto PA-3020 (FW)** :
  - **Port 1 (WAN)** : Connecté à Internet. Ce port sert de point d'entrée pour le trafic externe.
  - **Port 2 (LAN)** : Connecté au port 1 du switch de couche 3 (SwL3). Ce port sert de point d'entrée pour le trafic interne.

- **Switch de couche 3 (SwL3)** :
  - **Port 1** : Connecté au port LAN du pare-feu (FW).
  - **Port 2** : Connecté au port OOB du switch 10Gb (S_10Gb) pour gérer le trafic de données (câble L1).
  - **Ports 3-5** : Connectés aux interfaces de gestion (MGT) des serveurs (Srv1, Srv2, Srv3) via `enp8s0f0` (câbles M1, M2, M3).
  - **Ports 6-8** : Connectés aux interfaces de trunk des serveurs (Srv1, Srv2, Srv3) via `enp8s0f1` (câbles T1, T2, T3).

- **Switch 10Gb (S_10Gb)** :
  - **OOB Port** : Connecté au port 2 du switch de couche 3 (SwL3) pour gérer le trafic de données (câble L1).
  - **Ports 1-3** : Connectés aux interfaces de données (Data) des serveurs (Srv1, Srv2, Srv3) via `enp65s0f0` (câbles D1, D2, D3).

Voici le tableau des connexions électriques mis à jour avec les nouvelles désignations pour les prises d'alimentation :

### Tableau des Connexions Électriques

| **Appareil**      | **Prise PDU** | **Câble d'Alimentation** |
|-------------------|---------------|--------------------------|
| PDU (PW0)         | Prise 0       | Câble PW0                |
| Serveur 1 (Srv1) | Prise 1       | Câble PW1                |
| Serveur 2 (Srv2) | Prise 2       | Câble PW2                |
| Serveur 3 (Srv3) | Prise 3       | Câble PW3                |
| Switch L3 (SwL3) | Prise 4       | Câble PW4                |
| Switch 10Gb (S_10Gb) | Prise 5     | Câble PW5                |
| Pare-feu (FW)    | Prise 6       | Câble PW6                |

### **Plages d'adresses IP utilisées :**
- **Réseau Management (MGT - 1GbE)** : `192.168.1.0/24`
- **Réseau Trunk (VLANs - 1GbE)** : `192.168.2.0/24`
- **Réseau Data (10GbE)** : `10.10.0.0/24`
- **Réseau Proxmox / VM Bridge** : `192.168.100.0/24`
- **Réseau OOB (Out-of-Band pour le switch 10Gb)** : `192.168.40.0/24`

---

### **Adressage des équipements**
| **Équipement** | **Interface** | **IP** | **Réseau** |
|--------------|--------------|--------|----------|
| **Pare-feu (FW)** | Port 2 (LAN) | `192.168.1.1` | Management |
| **Switch L3 (SwL3)** | VLAN Management | `192.168.1.254` | Management |
| **Switch L3 (SwL3)** | VLAN Trunk | `192.168.2.254` | Trunk |
| **Switch L3 (SwL3)** | VLAN Data | `10.10.0.254` | Data |
| **Switch 10Gb (S_10Gb)** | OOB Port | `192.168.40.1` | OOB |
| **Srv1** | `enp8s0f0` | `192.168.1.11` | Management |
| **Srv1** | `enp8s0f1` | `192.168.2.11` | Trunk |
| **Srv1** | `enp65s0f0` | `10.10.0.11` | Data |
| **Srv2** | `enp8s0f0` | `192.168.1.12` | Management |
| **Srv2** | `enp8s0f1` | `192.168.2.12` | Trunk |
| **Srv2** | `enp65s0f0` | `10.10.0.12` | Data |
| **Srv3** | `enp8s0f0` | `192.168.1.13` | Management |
| **Srv3** | `enp8s0f1` | `192.168.2.13` | Trunk |
| **Srv3** | `enp65s0f0` | `10.10.0.13` | Data |

---

### **Configuration des VLANs sur le Switch L3 (SwL3)**
- **VLAN 10** : Management (`192.168.1.0/24`) → Ports `3,4,5` (MGT des serveurs)
- **VLAN 20** : Trunk (`192.168.2.0/24`) → Ports `6,7,8` (Trunk des serveurs)
- **VLAN 30** : Data (`10.10.0.0/24`) → Port `2` (liaison avec switch 10Gb)
- **VLAN 40** : OOB (`192.168.40.0/24`) → Liaison avec `S_10Gb OOB Port`

---

### **Routage**
- **Par défaut** : Route vers `192.168.1.1` (pare-feu) pour les accès extérieurs.
- **Routes internes** :
  - `192.168.1.0/24` (MGT) accessible directement via SwL3.
  - `192.168.2.0/24` (Trunk) routé en interne.
  - `10.10.0.0/24` (Data) routé via SwL3 et S_10Gb.
