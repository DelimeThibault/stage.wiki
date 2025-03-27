### **RFID (Radio Frequency Identification)**
- **RFID** est une technologie utilisée pour identifier et suivre des objets à l'aide de radiofréquences. Elle se compose de deux parties principales : les étiquettes RFID (ou tags) et les lecteurs RFID. Les étiquettes contiennent des informations d'identification et peuvent être lues par les lecteurs sans nécessiter de contact physique.
- **Applications** : RFID est utilisé dans divers secteurs tels que la gestion des stocks, le suivi des actifs, le contrôle d'accès, et la logistique pour améliorer l'efficacité et la précision des opérations.

---

### **PDU (Power Distribution Unit)**
- Une **PDU** est un dispositif utilisé pour distribuer l'alimentation électrique, souvent dans des environnements de centres de données ou des installations réseau. Elle permet de fournir de l'électricité à plusieurs appareils à partir d'une seule source d'alimentation.
- **Types de PDU** :
  - **Basic PDU** : Fournit une distribution d'électricité de base sans fonctionnalités de surveillance ou de gestion.
  - **Metered PDU** : Inclut des fonctionnalités de surveillance de la consommation d'énergie.
  - **Switched PDU** : Permet de contrôler à distance l'alimentation des prises individuelles.
  - **Monitored PDU** : Offre des capacités de surveillance à distance de l'état de l'alimentation et des mesures environnementales.

---

### **AAA (Authentication, Authorization, Accounting)**
- **AAA** est un protocole utilisé pour gérer l'accès aux ressources réseau. Il se compose de trois fonctions principales :
  - **Authentification** : Vérifie l'identité des utilisateurs avant de leur accorder l'accès au réseau.
  - **Autorisation** : Détermine les ressources et services auxquels un utilisateur authentifié peut accéder.
  - **Traçabilité** : Enregistre les activités des utilisateurs pour des raisons de sécurité et de gestion.

---

### **MTU (Maximum Transmission Unit)**
- L'**unité de transmission maximale (MTU)** correspond à la taille, en octets, du plus grand paquet IP possible, englobant les en-têtes IP, les en-têtes de protocole de couche 4 et les données de couche 4 pouvant figurer dans une trame Ethernet.

---
 
### **Hub L0**
- **Description** : Dispositif passif qui relaie le signal sans distinction.
- **Exemple** : Multiplexeur optique.

### **Hub L1**
- **Description** : Répéteur simple qui envoie les données à tous les ports, sans gestion des adresses.

### **Hub L2**
- **Description** : Fonctionne comme un switch en dirigeant les données en fonction des adresses MAC, améliorant ainsi l'efficacité du réseau.

---

### **SFP (Small Form-factor Pluggable)**
- **SFP** est un module d'interface réseau compact et hot-pluggable utilisé pour les applications de télécommunication et de communication de données. Il supporte divers standards de communication tels que SONET, Gigabit Ethernet, Fibre Channel, et PON. Les débits typiques initiaux étaient de 1 Gbit/s pour Ethernet et jusqu'à 4 Gbit/s pour Fibre Channel.

### **SFP+**
- **SFP+** est une version améliorée de SFP, supportant des débits allant jusqu'à 16 Gbit/s. Il est utilisé pour des applications telles que 8 Gbit/s Fibre Channel, 10 Gigabit Ethernet, et Optical Transport Network standard OTU2. SFP+ permet également des connexions directes sans transceivers dédiés.

--- 

### **PXE**
* PXE (Preboot Execution Environment) : Permet à un ordinateur de démarrer à partir d'un réseau et non un disque dur pour installer des systèmes d'exploitation ou des configurations.

### **WoL**
* WoL (Wake-on-LAN) : Permet de démarrer un ordinateur à distance via le réseau en envoyant un "paquet magique" à son adresse MAC.

### **SCCM**
* SCCM (System Center Configuration Manager) : Outil de gestion de Microsoft pour déployer des logiciels, des mises à jour, et gérer les configurations de sécurité sur de grandes flottes d'ordinateurs et de serveurs.

--- 

### **Câble Droit**
* Pour un câble droit, les fils sont disposés dans le même ordre à chaque extrémité du câble. (RJ45)
Utilisé principalement pour connecter des dispositifs différents, comme un ordinateur à un switch ou un routeur

### **Câble Croisé**
* Pour un câble croisé, les fils sont disposés différemment à chaque extrémité du câble (RJ45), suivant les normes T568A et T568B. 
Utilisé pour connecter des dispositifs similaires, comme deux ordinateurs entre eux ou deux switches

--- 

Un port MDIX (Medium Dependent Interface Crossover) est une version de l'interface MDI (Medium Dependent Interface) qui permet la connexion entre des dispositifs similaires. Voici les points clés concernant les ports MDIX :

Fonctionnement :

Les ports MDIX sont conçus pour permettre la connexion directe entre deux dispositifs réseau similaires, comme deux switches ou deux ordinateurs, sans avoir besoin d'un câble croisé[6](https://www.techtarget.com/searchnetworking/definition/MDI-MDIX)[7](https://community.fs.com/article/mdi-vs-mdix-and-auto-mdimdix-basis.html).
Utilisation :

Les ports MDIX sont généralement trouvés sur les switches, hubs, et certains routeurs. Ils permettent l'utilisation d'un câble droit (straight-through) pour connecter ces dispositifs entre eux, simplifiant ainsi la gestion des câbles[8](https://en.wikipedia.org/wiki/Medium-dependent_interface)[9](https://www.versitron.com/blogs/post/auto-mdi-mdix-detailed-overview).
Auto MDI/MDIX :

De nombreux dispositifs réseau modernes sont équipés de la fonctionnalité Auto MDI/MDIX, qui détecte automatiquement le type de câble utilisé (droit ou croisé) et ajuste la configuration du port en conséquence. Cela élimine le besoin de choisir manuellement le bon type de câble[10](https://www.cbtnuggets.com/blog/technology/networking/what-is-mdi-x)[11](https://ascentoptics.com/blog/how-does-auto-mdi-mdix-facilitate-efficient-networking/).