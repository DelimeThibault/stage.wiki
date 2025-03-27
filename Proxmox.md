## Fichiers de dépôts

### 1. **Désactiver les dépôts Enterprise**
Dans `nano /etc/apt/sources.list.d/pve-enterprise.list`  
Mettre en commentaire : `# deb https://enterprise.proxmox.com/debian/pve bookworm InRelease`

### 2. **Ajouter les dépôts Proxmox gratuits**
Dans `nano /etc/apt/sources.list.d/pve-no-subscription.list`  
Ajouter : `deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription`

### 3. **Désactiver le dépôt Ceph Enterprise**

Dans `nano /etc/apt/sources.list.d/ceph.list`  
Mettre en commentaire :`# deb https://enterprise.proxmox.com/debian/ceph-quincy bookworm InRelease`  
Ajouter le dépôt public : `deb http://download.proxmox.com/debian/ceph-quincy bookworm no-subscription`

### 4. **Mettre à jour le cache APT**
`apt update`