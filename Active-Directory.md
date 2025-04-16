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

| Liste des étendues | Description                                                                    |
|--------------------|--------------------------------------------------------------------------------|
| Domaine local      | Utilisable uniquement dans le domaine dans lequel il est créé                  |
| Globale            | Utilisable dans le domaine local et tous les domaines approuvés par le domaine |
| Universelle        | Portée maximale puisqu'il est accessible dans l'ensemble de la forêt           |

![Screenshot 2025-04-15 at 09 08 23](https://github.com/user-attachments/assets/2daf18ad-485c-4fcf-8ae0-b197d3dcf231)

## Le type du groupe

| Liste des types | Description                                                |
|--------------------|------------------------------------------------------------|
| Groupe de sécurité | Gérer les autorisations d'accès aux ressources        |
| Groupe de distribution | Création de listes de distribution, pour Exchange par exemple |

## Les groupes par défaut

- **Les groupes intégrés ("Built-in")**  
Ces groupes ont une étendue toujours locale.  
Assigner des autorisations sur des fonctions d'administration

- **Les groupes spéciaux**  
Groupes gérés exclusivement par le système.
Par exemple : "tout le monde" et "Utilisateurs authentifiées"

- **Les groupes prédéfinis**  
Ces groupes prédéfinis sont là en complément des groupes intégrés, sauf que pour eux il y a différents niveaux d'étendues qui sont prédéfinies et qu'on ne peut pas modifier

# Les différents rôles ADDS, ADFS, ADCS

## ADDS - Active Directory Domain Services

- **Contrôle d'accès aux ressources, gestion des objets (utilisateurs, ordinateurs, etc.), authentification** 

## ADCS - Active Directory Certificate Services

- **Permet de gérer et de créer des clés ainsi que des certificats : autorité de certification d'entreprise** 

| Quelques exemples                               |
| ----------------------------------------------- |
| Basculer en LDAPS                               |
| Signer les scripts PowerShell                   |
| HTTPS pour les applications Web de l'entreprise |
| Certificat pour le bureau à distance            |

## ADFS - Active Directory Federation Services

- **Permet de simplifier l'accès à des applications (interne ou externe)**  
**Par exemple :** mettre en place une authentification unique, c'est-à-dire du SSO (Single Sign-On) avec Office 365

## ADRMS - Active Directory Rights Management Services

- **Est un système de gestion avancés, qui au-delà des autorisations classiques**  

- Exemple :
  "J'autorise les utilisateurs à sauvegarder le fichier, mais je n'autorise pas l'impression du fichier"  

**Sécurise les fichiers au niveau des accès**

## ADLDS - Active Directory Lightwieght Directory Services

Pas de notion de domaine, ni d'accès  
Intérêt : Créer une base d'utilisateurs, pouvant être utilisé dans le cadre d'un processus d'authentification auprès de l'annuaire LDAP. Pour une application tierce, par exemple

# Catalogue Global

**C'est un annuaire qui regroupe des éléments provenant de l'ensemble de la forêt, c'est en quelque sorte un annuaire central**

Un contrôleur de domaine avec ce rôle va être capable de localiser un objet dans l'ensemble de la forêt

Le premier contrôleur de domain l'est par défaut.  
Minimum d'en avoir 2.

* **Sur une forêt mono-domaine** : recommander d'activer ce rôle sur tous les contrôleurs de domaine

* **Forêt multi-domaines** : d'après Microsoft, il faut définir un catalogue global (au minimum) sur un site lorsqu'il y a une centaine d'utilisateurs

## Les quatres fonctions clés

* Rechercher des objets dans la forêt
* Informations sur les appartenances aux groupes universels
* Résolution des nom prinicpaux d'utilisateurs (UPN)
* Vérification des références d'objets inter-domaines

# Les cinq rôles FSMO

## FSMO = Flexible Single Master Operation

**Détenir un rôle signifie pour un contrôleur de domaine qu'il est capable de "réaliser une action particulière au sein de l'annuaire"**

Notamment pour éviter les risques de conflits..
    
    * Maître d'attribution des noms de domaine
    * Contrôleur de schéma
    * Maître RID
    * Maître d'infrastructure
    * Emulateur PDC

Ne peut être attribué qu'à un seul contrôleur de domaine

### Les 5 rôles d'un FSMO

| Rôles                     | Description                                 |
|---------------------------|---------------------------------------------|
| Maître d’attribution des noms de domaine | Distribuer des noms de domaine aux contrôleurs de domaine |
| Contrôleur de schéma | Gère la structure de l’annuaire Active Directory au sein de la forêt |
| Maître RID | Il attribue des pools RID aux DC pour générer les SID des futurs objets  |
| Maître d’infrastructure | Gérer les références entre plusieurs objets |
| Émulateur PDC | Gestion de l’heure (serveur de temps) et des mots de passe |

### La gestion des maîtres d'opération

Les rôles FSMO peuvent être réparti entre les contrôleurs de domain, selon plusieurs méthodes.

* Interface graphique (console)
* Ligne de commande : ntdsutil
* PowerSehll
* Opération de "seizing"

# Les relations d’approbations

**Une relation d'approbation est un lien de confiance (Trust Relationshio) établie entre deux domaines Active Directory, voir même entre deux forêts Active Directory**

### Exemples :
* Une entreprise dispose de plusieurs filiales avec des noms différents
* Une multinationale, qui sciendera son infrastructure en plusieurs domaines, on peut imaginer un par zone géographique
* La fusion de deux entreprises existantes

## Direction & Transitivité

### Direction
Dans le cadre d'une relation d'approbation, la direction peut-être unidirectionnelle c'est-à-dire uniquement dans un sens, ou bidirectionnelle c'est-à-dire dans les deux sens.

### Transitivité
La transitivité signifie que si un domaine A approuve un domaine B, et que ce domaine B approuve un domaine C, alors le domaine A approuvera implicitement le domaine C

## Approbations prédéfinies et externes

### Prédéfinies
Créées automatiquement lorsque l'on ajoute un sous-domaine au sein d'un domaine existant ou dans une même forêt.

### Externes
Créer une relation d'approbation entre deux forêt ou entre deux domaines de deux forêts différentes.

# Le partage SYSVOL et la réplication

**SYSVOL = System Volume. Il sert à stocker des données spécifiques qui doivent être répliquées entre les contrôleurs de domaine ou accesssibles par les ordinateurs client**


* Scripts de connexion
* Stratégie de groupe (GPO)

```
C:\Windows\SYSVOL
```

Est partagé sur chaque contrôleur de domaine

| Dossiers | Description                                                     |
|----------|-----------------------------------------------------------------|
| Domain   | Il contient deux sous-dossiers pour stocker les GPO et scripts  |
| Policies | Contient toutes les GPO du domaine                              |
| Scripts  | Contient les scripts                                            |
| Staging  | File d’attente des données en attente de réplication            |

## Réplication

**Nécessité de répliquer les données afin que les données soient identiques sur les différents membres.**

* Base d'annuaire Active Directory
* Les GPO et les scripts (SYSVOL)
* Enregistrements DNS

Le protocol RPC over IP (Remote Procedures Call over Internet Protocol) est utilisé pour répliquer la base d'annuaire.


![Screenshot 2025-04-15 at 13 03 53](https://github.com/user-attachments/assets/cd260de5-7a30-4612-8ea2-0220ecf7dc5e)


Exceptions où la réplication est immédiate : c'est le cas par exemple lorsqu'on désactive un utilisateur, change un mot de passe ... Et de toute action liée à la sécurité

## Gestion des sites

Il est indispensable de déclarer ses différents sites dans la console "Sites et services Active Directory", puis créer des liens entre les sites ainsi qu'indiquer les adresses réseau utilisées sur ces sites.

Par défaut, la réplication intersites a lieu toutes les 3 heures sur chaque lein intersites.

Lors de la création d'un premier domaine, il y a toujours un site par défaut nommé "Default-First-Site-Name"
