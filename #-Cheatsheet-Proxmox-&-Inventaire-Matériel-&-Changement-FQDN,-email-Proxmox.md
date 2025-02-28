# Cheatsheet Proxmox & Inventaire Matériel

## 1. Installation et Configuration de Proxmox

### A. Préparation
- Télécharger l'ISO Proxmox VE depuis le site officiel.
- Créer une clé USB bootable avec l'ISO (la même clé peut être utilisée sur plusieurs serveurs).

### B. Installation de Proxmox
1. Démarrer le serveur depuis l'ISO.
2. Suivre les étapes de l'installation :
   - Choisir le disque d'installation (pour un disque unique, sélectionner **ZFS (single disk)**, assimilé à ZFS RAID0).
   - Configurer le réseau :
     - **Hostname :** pve
     - **FQDN :** pve.lab
     - **IP statique :** ex. `192.168.100.10/24`
     - **Gateway :** ex. `192.168.100.1`
     - **DNS :** ex. `8.8.8.8`
3. Finaliser l'installation et retirer l'ISO du lecteur pour éviter de redémarrer dessus.

### C. Accès à Proxmox
- Depuis le navigateur, accéder à l'interface via :
https://192.168.100.10:8006

---

## 2. Commandes d'Inventaire Matériel

### CPU
- Informations générales :
```bash
lscpu
```
* Détails pour chaque CPU :
```bash
cat /proc/cpuinfo | less
```
### RAM
* Utilisation mémoire :
```bash
free -h
```
* Détails sur les modules (capacité, fréquence, etc.) :
```bash
dmidecode -t memory | less
```
ou
```bash
lshw -class memory
```
### Stockage
* Lister les disques et partitions :
```bash
lsblk
```
* Afficher la table des partitions :
```bash
fdisk -l
```
* Vérifier l'état SMART (exemple pour /dev/sda) :
```bash
smartctl -a /dev/sda
```
### Réseau
* Afficher la configuration IP et les interfaces :
```bash
ip a
```
* Lister les contrôleurs Ethernet PCIe :
```bash
lspci | grep -i ethernet
```
* Détails sur une interface (exemple `eth0`) :
```bash
ethtool eth0
```
## 3. Gestion et Maintenance
### Arrêt / Réinitialisation Propre
* Éteindre le serveur proprement :
```bash
shutdown -h now
```
ou avec systemd :
```bash
systemctl poweroff
```
### Nettoyage des Logs (optionnel)
* Pour vider un fichier log (exemple pour syslog) :

```bash
> /var/log/syslog
```
## 4. Accès Réseau en Environnement de Test
Mode Bridge (recommandé pour un accès direct)
Chaque serveur reçoit sa propre IP (ex. `192.168.100.10`, `192.168.100.11`, etc.).
Accès via :
```cpp
https://[IP_du_serveur]:8006
```

## 5. Conseils Divers
* **Réinstallation pour réinitialiser :**  
Pour repartir sur une configuration propre, réinstaller Proxmox est la méthode la plus fiable.
* **Sauvegarde :**  
Toujours sauvegarder les configurations ou données importantes avant toute réinitialisation ou modification majeure.
* **Utiliser des outils de pagination :**  
Pour visualiser de longues sorties, utiliser `less` ou `head` (ex. : `dmidecode -t memory | less`).

# Modification du FQDN et de l'Adresse Email dans Proxmox

## Changer le FQDN

1. **Modifier le fichier `/etc/hostname` :**

   Ouvre le fichier avec un éditeur de texte, par exemple :
   ```bash
   nano /etc/hostname
   ```
Remplace l'ancien nom par le nouveau (exemple : `pve2`).

2. Mettre à jour le fichier `/etc/hosts` :

Ouvre le fichier :

```bash
nano /etc/hosts
```

Modifie la ligne associée à l'ancien FQDN. Par exemple, change :

```bash
127.0.1.1 pve.lab pve
```
en :
```bash
127.0.1.1 pve2.lab pve2
```
3. Appliquer le changement sans redémarrage :

Recharge le nouveau nom d'hôte avec :

```bash
hostname -F /etc/hostname
```
Vérifie ensuite que le FQDN a bien été mis à jour :

```bash
hostname --fqdn
```

## Modifier l'Adresse Email
### Option 1 : Via l'Interface Web de Proxmox
1. Connecte-toi à l'interface web de Proxmox.
2. Dans le menu de gauche, clique sur Datacenter.
3. Accède à l'onglet Users.
4. Sélectionne l'utilisateur root@pam et clique sur Edit.
5. Modifie le champ Email avec la nouvelle adresse souhaitée.
6. Sauvegarde les modifications.
7. 
### Option 2 : Via la Ligne de Commande
1. Modifier le fichier `/etc/aliases` :

Ouvre le fichier :

```bash
nano /etc/aliases
```
Ajoute ou modifie la ligne suivante :

```graphql
root: votre.nouvelle.adresse@example.com
```

2. Mettre à jour la base des alias :
Exécute la commande suivante pour recompiler les alias :

```bash
newaliases
```