[Playlist Youtube ](https://www.youtube.com/watch?v=qkk1lo93RpI&list=PLSuzYIVSEUT4VSB0m0NdiML2V0PDWQyAN&index=7&ab_channel=IT-Connect)

# Qu'est-ce que l'Active Directory

AD est un **annuaire** LDAP pour les OS Windows.  
Contient des **objets** : utilisateurs, ordinateurs, etc  
## Objectif 
**Centraliser**: 
- l'identification
- l'authentification

## L'intérêt d'un annuaire

- Administration centralisée et simplfiée
- Unifier l'authentification
- Identifier les objets sur le réseau
- Référencer les utilisateurs et ordinateurs

## La structure

### Les classes et les attributs
- Les utilisateurs
- Les ordinateurs
- les serveurs
- les unités d'organisation
- Les groupes

Ces objets correspondent à des classes, c'est à dire des objets disposant des mêmes attributs.

### Le schéma
Contient la définition de toutes les classes et de tous les attributs disponibles et autorisés au sein de l'annuaire.

### Les partitions d'annuaire
**3 partitions**
- Schéma
- Configuration
- Domain

# Qu'est-ce qu'un contrôleur de domaine et un domaine

Par défaut, les postes Windows sont dans un group de travail nommé "WORKGROUP"
- La base d'utilisateur est local et l'appel base "SAM"
- Très vite inadapté dès que le bombre de postes et d'utilisateurs augmente : lourd en administration
- Avantage : simple à mettre en oeuvre pour un partage de fichiers entre quelques machines

## Le modèle "Domaine"

Le passage au modèle "Domaine" nécessite la mise en place d'un domaine Active Directory sous WS
* Base du'utilisateurs, de groupes et d'ordinateurs centralisée
* Administration et gestion de la sécurité centralisée
* Synchronisation de la base d'annuaire entre tous les contrôleurs de domaine

## Les contrôleurs de domaine

Le contrôleur de domaine doit traiter les demandes d'authentification, veiller à l'application des stratégies de groupe ou encore stocker une copie de l'annuaire AD
* Ce serveur doit rester actif et joignable depuis les postes clients
* Ce premier contrôleur de domaine implique la création du domaine, de la forêt ainsi que du premier site
* Base de données "NTDS.dit"
* Recommendation : au minimum deux contrôleurs de domaine !

# Domaine, arbre et forêt

Un domaine peut contenir des sous-domaines (appelés domaines enfants)

**Un arbre est un regroupement hiérarchique de plusieurs domaines/sous-domaines**

## Quel est l'intérêt d'une forêt ?
- Le schéma Active Directory sera commun entre tous les domaines de la forêt
- Tous les domaines d'une forêt partagent un "Catalogue Global" commun
- La communication entre les domaines d'une même forêt est plus simple
- Accès aux ressources du domaine B pour un utilisateur du domaine A

## Niveau Fonctionnel

Le niveau fonctionnel est déterminé par le serveur le plus ancien. Par exemple, si vous avez plusieurs serveurs :

- 5 Windows Server 2025 avec un niveau fonctionnel 2025
- 1 Windows Server 2012 avec un niveau fonctionnel 2012

Dans ce cas, il est nécessaire d'adapter tous les autres serveurs Active Directory au niveau fonctionnel 2012 pour garantir que le serveur 2012 reste opérationnel.

# Les protocoles LDAP, DNS et Kerberos

## LDAP (Lightweight Directory Access Protocol)

**Permet de gérer des annuaires**

- Port 389 TCP
- LDAPS (LDAP over SSL)
- L'annuaire LDAP contient tous les objets de chacune des classes, notamment les utilisateurs, ordinateurs et groupes
- Un annuaire est un ensemble d'entrées, chacune dispose d'un identifiant unique
   - GUID => identificateur unique global
   - DN (Distinguished Name) => Nom unique
   - Exemple de DN :  
     **cn** = Thibault, **ou** = system, **ou** = informatique, **dc** = workshop, **dc** = lab
 
## DNS
- Sans le DNS l'Active Directory ne fonctionnera pas
- Indispensable aux postes de travail et serveurs pour localiser les contrôleurs de domaine
- Les serveur DNS contient une zone DNS pour le domaine

### Enregistrements indispensables au bon fonctionnement de l'annuaire Active Directory
- Enregistrement pour localiser le "Primary Domain Controller"
- Enregistrement pour localiser un contrôleur de domaine qui est catalogue global
- Enregistrement pour localiser les KDC du domaine
- Enregistrement pour localiser les contrôleurs de domaine du domaine cible
- Enregistrer simplement la correspondance nom/adresse IP des différents DC
- Enregistrer les contrôleurs de domaine via le GUID pour assurer la localisation dans toute la forêt.

## Kerberos
- Pour l'authentification
- Chaque contrôleur de domaine dispose d'un service de distribution de clés de sécurité, appelé "Centre de distribution de clés (KDC)"

### Deux services au sein du KDC
- **Service d'authentification (Authentification Service - AS)**
     - Ticket-Granting Ticket (TGT)
     - Le client demande un ticket "TGT", quand il l'a, il contacte le TGS
     - Le TGT valide jusqu'à ce qu'il expire (réutilisable)

- **Un service d'émission de ticjets (Tickets-Granting Service TGS)**
     - Ce service distribue des tickets aux clients pour la connexion de la machine du          domaine.
     - Ticket "TGS"
 
# Les principaux attributs d'objets dans l'Active Directory

## Les principales classes
- Ordinateur
- Contact
- Groupe
- Unité d'organisation
- Imprimante
- Utilisateur

## Les identifiants uniques

### Le DistringuishedName => DN

**Exemple de DN :**  
**cn** = Thibault, **ou** = system, **ou** = informatique, **dc** = workshop, **dc** = lab
- **cn**  
Common Name - Nom commun - nom de l'objet final ciblé

- **ou**  
OrganizationalUnit - Unité d'organisation

- **dc**  
Composant de domain - Utilisé pour indiquer le domaine cible, avec un élément "dc" par partie du domaine

### GUID (Globally Unique Identifier) est un identificateur global unique qui permet d'identifier un objet d'un annuaire Active Directory

- Il correspond à l'attribut "objectGUID" dans le schéma AD
- Attribué à la création d'un objet et ne change pas
- Unique au sein d'une forêt

## Les attributs indispensables

| Nom de l'attribut       | Description                                      |
|-------------------------|--------------------------------------------------|
| sAMAccountName          | Nom d'ouverture de session                       |
| userPrincipalName       | « UPN » : nom moderne pour l'ouverture de session|
| description             | Description de l'objet                           |
| mail                    | Adresse e-mail                                   |
| adminCount              | Égal à 1 s'il s'agit d'un compte administrateur  |
| displayName             | Nom complet qui sera affiché                     |
| givenName               | Prénom                                           |
| logonCount              | Nombre d'ouverture de session                    |
| accountExpires          | Date à laquelle ce compte expire                 |
| ObjectSID               | Identifiant de sécurité unique qui premet d'identifier un                                objet|
| pwdLastSet              | Dernière modification du mot de passe            |
| userAccountControl      | État du compte un attribut complexe              |
| proxyAdresses           | E-mail et alias de messagerie                    |

Il en existe d'autres et on peut créer soit même d'autres attributs

# Les différents types de groupe de l'Active Directory

## L'étendue du groupe

| Liste des étendues | Description                                                |
|--------------------|------------------------------------------------------------|
| Domaine local      | Utilisable uniquement dans le domaine dans lequel il est créé   |
| Globale            | Utilisable dans le domaine local et tous les domaines approuvés                          par le domaine |
| Universelle        | Portée maximale puisqu'il est accessible dans l'ensemble de la                           forêt|



## Le type du groupe



## Les groupes par défaut

