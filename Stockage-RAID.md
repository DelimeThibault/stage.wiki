# Le principe du RAID et les différents types

Le RAID (Redundant Array of Independent Disks) est une technique qui combine plusieurs disques durs (ou SSD) pour améliorer la performance, la capacité de stockage et surtout la tolérance aux pannes grâce à la redondance des données.

## RAID 0 – Striping
- **Principe** : Les données sont découpées en morceaux (stripes) et réparties sur plusieurs disques.
- **Avantages** : 
  - Amélioration significative des performances en lecture et écriture.
- **Inconvénients** : 
  - Aucune redondance. Si un disque tombe en panne, toutes les données sont perdues.

## RAID 1 – Mirroring
- **Principe** : Les données sont dupliquées sur deux disques (miroir).
- **Avantages** :
  - Excellente tolérance aux pannes ; si un disque échoue, l’autre continue de fonctionner.
- **Inconvénients** :
  - Capacité de stockage effective limitée à 50 % de la somme totale des disques, car chaque donnée est stockée en double.

## RAID 5 – Parité répartie
- **Principe** : Les données et des informations de parité (permettant de reconstituer les données en cas de panne) sont réparties sur tous les disques.
- **Avantages** :
  - Bon compromis entre performance, capacité de stockage et sécurité.
  - Tolère la défaillance d’un disque.
- **Inconvénients** :
  - Nécessite au moins trois disques.
  - La reconstruction après une panne peut être longue et intensive en ressources.

## RAID 6 – Double parité répartie
- **Principe** : Similaire au RAID 5, mais avec deux blocs de parité au lieu d’un.
- **Avantages** :
  - Permet la défaillance simultanée de deux disques sans perte de données.
- **Inconvénients** :
  - Impact plus important sur les performances en écriture.
  - Nécessite un minimum de quatre disques.

## RAID 10 (ou RAID 1+0) – Combinaison de mirroring et de striping
- **Principe** : Les données sont d’abord dupliquées (RAID 1) puis réparties (RAID 0) sur plusieurs paires de disques.
- **Avantages** :
  - Offre à la fois une haute performance et une grande tolérance aux pannes.
- **Inconvénients** :
  - Coût élevé en termes de capacité, car la moitié des disques est utilisée pour la redondance.
  - Nécessite au minimum quatre disques.

---

Chaque configuration RAID présente des compromis entre performance, coût et sécurité. Le choix dépendra des besoins spécifiques en termes de rapidité d’accès aux données, de budget et de tolérance au risque de perte de données.