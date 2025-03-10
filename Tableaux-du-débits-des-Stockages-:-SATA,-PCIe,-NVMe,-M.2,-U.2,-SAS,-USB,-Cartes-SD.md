# Comparaison des Interfaces de Stockage : SATA, PCIe, NVMe, M.2, U.2, SAS, USB, Cartes SD

## 1. Tableau comparatif des débits

| **Interface**        | **Type**        | **Débit théorique max** |
|----------------------|----------------|--------------------------|
| **SATA I**          | HDD / SSD       | 150 Mo/s                 |
| **SATA II**         | HDD / SSD       | 300 Mo/s                 |
| **SATA III**        | HDD / SSD       | 600 Mo/s                 |
| **U.2 (SATA)**      | SSD             | 600 Mo/s                 |
| **SAS 3.0**         | HDD / SSD       | 1,5 Go/s                 |
| **SAS 4.0**         | HDD / SSD       | 3 Go/s                   |
| **U.2 (SAS 3.0)**   | HDD / SSD       | 1,5 Go/s                 |
| **U.2 (SAS 4.0)**   | HDD / SSD       | 3 Go/s                   |
| **M.2 (SAS 3.0)**   | SSD             | 1,5 Go/s                 |
| **M.2 (SAS 4.0)**   | SSD             | 3 Go/s                   |
| **PCIe 2.0 x4**     | NVMe SSD        | 2 Go/s                   |
| **PCIe 3.0 x4**     | NVMe SSD        | 4 Go/s                   |
| **PCIe 4.0 x4**     | NVMe SSD        | 8 Go/s                   |
| **PCIe 5.0 x4**     | NVMe SSD        | 16 Go/s                  |
| **PCIe 6.0 x4**     | NVMe SSD        | 32 Go/s                  |
| **M.2 (SATA)**      | SSD             | 600 Mo/s                 |
| **M.2 (PCIe 3.0 x4)** | NVMe SSD      | 4 Go/s                   |
| **M.2 (PCIe 4.0 x4)** | NVMe SSD      | 8 Go/s                   |
| **M.2 (PCIe 5.0 x4)** | NVMe SSD      | 16 Go/s                  |
| **U.2 (PCIe 3.0 x4)** | NVMe SSD      | 4 Go/s                   |
| **U.2 (PCIe 4.0 x4)** | NVMe SSD      | 8 Go/s                   |
| **USB 2.0**        | Stockage externe | 60 Mo/s                  |
| **USB 3.0 / 3.1 Gen 1 (Type-A, Type-C)** | Stockage externe | 625 Mo/s |
| **USB 3.2 Gen 2x2 (Type-C)** | Stockage externe | 2,5 Go/s       |
| **Thunderbolt 3 / 4** | Stockage externe | 5 Go/s                |

# Vitesse Lecture/Écriture – Cartes SD


| **Type de Carte SD**                   | **Vitesse de lecture** | **Vitesse d'écriture** |
|----------------------------------------|------------------------|------------------------|
| **Carte SD SDSC/SDHC (High Speed)**    | 25 MB/s                | 25 MB/s                |
| **Carte SDXC UHS-I**                   | 104 MB/s               | 104 MB/s               |
| **Carte SDXC UHS-II**                  | 312 MB/s               | 312 MB/s               |
| **Carte SDXC UHS-III**                 | 624 MB/s               | 624 MB/s               |
| **Carte SD Express**                   | 985 MB/s               | 450 MB/s               |

## 2. Explication des interfaces

### **SATA (Serial ATA)**
- Interface classique pour HDD et SSD SATA.
- **SATA III** est la version la plus récente (600 Mo/s).
- **Idéal pour un stockage de masse à faible coût.**

### **SAS (Serial Attached SCSI)**
- Interface **professionnelle** utilisée dans **les serveurs et data centers**.
- **SAS 3.0** offre jusqu'à **12 Gb/s (1,5 Go/s)**.
- **SAS 4.0** double ce débit, atteignant **24 Gb/s (3 Go/s)**.
- **Prend en charge plusieurs utilisateurs simultanés, contrairement à SATA.**
- **Fiabilité et endurance élevées**, idéale pour un fonctionnement 24/7.

### **U.2 et M.2 en SAS**
- **U.2 SAS** et **M.2 SAS** sont des formats de stockage qui utilisent le protocole **SAS** plutôt que **NVMe ou SATA**.
- Offrent **des performances identiques aux SSD SAS classiques** mais dans des **formats plus compacts**.
- **Utilisés dans des serveurs et des systèmes nécessitant un stockage haute endurance.**

### **PCIe (Peripheral Component Interconnect Express)**
- Interface rapide utilisée pour les SSD NVMe, cartes graphiques, cartes réseau.
- **Plus de lignes PCIe = plus de vitesse.**
- PCIe évolue avec les générations (2.0, 3.0, 4.0, 5.0, 6.0).

### **NVMe (Non-Volatile Memory Express)**
- Protocole optimisé pour le PCIe.
- Offre une **latence ultra-faible et des vitesses très élevées**.
- Utilisé par les SSD **M.2 NVMe et U.2 NVMe**.

### **M.2 (Format de connecteur)**
- Format compact sans câbles, utilisé pour les SSD NVMe, SAS ou SATA.
- **Attention : un M.2 peut être en SATA (600 Mo/s), SAS (12-24 Gb/s) ou en PCIe (jusqu'à 16 Go/s).**

### **U.2 (Format serveur)**
- Alternative à M.2, principalement pour les **serveurs et stations de travail**.
- Disponible en **SAS ou NVMe**.

### **USB (Universal Serial Bus)**
- **USB 2.0** : Jusqu'à 60 Mo/s.
- **USB 3.0 / 3.1 Gen 1** : Jusqu'à 625 Mo/s (5 Gbps).
- **USB 3.2 Gen 2x2** : Jusqu'à 2,5 Go/s (20 Gbps).
- **USB Type-C** prend en charge **USB 3.2 et Thunderbolt**.

### **Thunderbolt**
- **Thunderbolt 3 et 4** offrent **40 Gbps (5 Go/s)** via un port USB-C.
- **Idéal pour le stockage externe rapide et les stations d’accueil**.

### **Cartes SD**
- **Cartes SD classiques** offrent des vitesses de base de **12,5 à 25 Mo/s**.
- **Cartes UHS-I / UHS-II / UHS-III** montent jusqu'à **624 Mo/s**.
- **SD Express** utilise le PCIe et atteint **3940 Mo/s**.

## 3. Explication des lignes PCIe
Chaque **"x1", "x2", "x4", "x8", "x16"** correspond au **nombre de lignes PCIe** utilisées.

| **PCIe Version** | **x1**  | **x2**  | **x4**  | **x8**  | **x16**  |
|-----------------|---------|---------|---------|---------|---------|
| **PCIe 2.0**   | 500 Mo/s | 1 Go/s  | 2 Go/s  | 4 Go/s  | 8 Go/s  |
| **PCIe 3.0**   | 1 Go/s   | 2 Go/s  | 4 Go/s  | 8 Go/s  | 16 Go/s  |
| **PCIe 4.0**   | 2 Go/s   | 4 Go/s  | 8 Go/s  | 16 Go/s | 32 Go/s  |
| **PCIe 5.0**   | 4 Go/s   | 8 Go/s  | 16 Go/s | 32 Go/s | 64 Go/s  |
| **PCIe 6.0**   | 8 Go/s   | 16 Go/s | 32 Go/s | 64 Go/s | 128 Go/s |