# IS-IS sous GNS3

IS-IS est un protocole de routage à état de liens, surtout utilisé dans les réseaux d'opérateurs. Ce lab le met en place sur sept routeurs Cisco 7200 émulés dans GNS3, répartis sur trois zones.

Le but était de voir comment il réagit quand un lien tombe ou qu'une métrique change, puis de faire tourner IPv4 et IPv6 en parallèle avec le mode multi-topology.

## Topologie

<img src="docs/topologie-isis.png" alt="Topologie du réseau" width="60%">

| Routeur | Niveau | Loopback0   | NET                         |
| ------- | ------ | ----------- | --------------------------- |
| A       | L1     | 192.168.1.1 | `49.0001.1921.6800.1001.00` |
| A1      | L1     | 192.168.1.3 | `49.0001.1921.6800.1003.00` |
| A2      | L1     | 192.168.1.4 | `49.0001.1921.6800.1004.00` |
| B       | L1-L2  | 192.168.1.2 | `49.0001.1921.6800.1002.00` |
| C       | L1-L2  | 192.168.2.2 | `49.0002.1921.6800.2002.00` |
| D       | L1     | 192.168.2.1 | `49.0002.1921.6800.2001.00` |
| E       | L2     | 192.168.3.1 | `49.0003.1921.6800.3001.00` |

Le NET est construit à partir de la loopback : `192.168.1.1` s'écrit `192.168.001.001`, ce qui donne le System ID `1921.6800.1001`.

## Configuration de base

Exemple sur A, qui est un routeur de niveau 1 :

```
interface Loopback0
 ip address 192.168.1.1 255.255.255.255
 ip router isis
!
interface FastEthernet0/1
 ip address 192.168.11.1 255.255.255.252
 ip router isis
!
router isis
 net 49.0001.1921.6800.1001.00
 is-type level-1
```

B et C n'ont pas de ligne `is-type`, car un routeur Cisco est L1-L2 par défaut. E est en `level-2-only`.

## Routage entre les zones

Un routeur L1 ne connaît que sa zone. Pour en sortir, A utilise une route par défaut vers B :

```
i*L1 0.0.0.0/0 [115/10] via 192.168.11.2, FastEthernet0/1
```

Personne n'a configuré cette route. B est relié au niveau 2, donc il met le bit ATT à 1 dans sa LSP de niveau 1, et A en déduit qu'il peut lui envoyer tout ce qui sort de la zone. On voit ce bit dans la base de B :

```
IS-IS Level-1 Link State Database:
LSPID        LSP Seq Num  LSP Checksum  LSP Holdtime  ATT/P/OL
A.00-00      0x00000021   0xBFD9        1177          0/0/0
B.00-00    * 0x0000001C   0x9231        1187          1/0/0
B.02-00    * 0x00000010   0x1B0E        1177          0/0/0
```

`B.02-00` n'est pas un routeur : c'est le pseudo-nœud qui représente le lien Ethernet entre A et B.

## Synchronisation des bases

Pour voir les routeurs échanger leurs LSP, j'ai lancé `clear isis *` sur A avec Wireshark sur le lien A-B :

1. A repart de zéro et envoie sa LSP avec le numéro de séquence `0x02`.
2. B en connaît une version plus récente (`0x22`) et la renvoie.
3. A reprend la main en publiant la version `0x23`.
4. B envoie son CSNP, la liste de toutes les LSP qu'il connaît.
5. A compare avec sa base vide et demande ce qui lui manque avec un PSNP.
6. B envoie les cinq LSP demandées.

## Métriques

Par défaut, le trafic entre B et C prend le lien direct. Pour le faire passer par E, j'ai mis ce lien à 30, alors que le détour par E coûte 20 :

```
interface FastEthernet0/0
 isis metric 30 level-2
```

Avec ce changement sur B seulement, le routage devient asymétrique. De A vers D, le paquet passe par E. De D vers A, il prend toujours le lien direct :

```
D#traceroute 192.168.1.1
  1 192.168.22.2
  2 192.168.33.1
  3 192.168.11.1
```

Une métrique IS-IS ne compte que dans le sens de sortie. Une fois C modifié aussi, les deux sens passent par E.

## Panne du lien B-E

J'ai coupé l'interface f1/0 de B, en capturant les trames sur le lien B-C.

B annonce la panne tout de suite, puisque c'est son interface qui tombe. E ne réagit qu'environ 24 secondes plus tard : dans GNS3, son interface reste up, donc il doit attendre la fin du holding timer (30 s, compté depuis le dernier Hello de B). Il supprime alors le pseudo-nœud du lien en envoyant sa LSP avec une durée de vie de 0.

Le trafic bascule sur le lien direct B-C, et les métriques vues par B augmentent :

| Destination   | Avant | Après |
| ------------- | ----- | ----- |
| Loopback de D | 40    | 50    |
| Loopback de C | 30    | 40    |
| Loopback de E | 20    | 50    |

Quand le lien est rétabli, tout revient par E et la table de routage est identique à celle du départ.

## Élection du DIS

A, A1 et A2 sont sur le même switch. Sur ce type de réseau, IS-IS élit un DIS, qui crée le pseudo-nœud et envoie régulièrement les CSNP.

Les trois routeurs ont la même priorité (64), donc c'est l'adresse MAC la plus haute qui gagne : A2. J'ai ensuite passé A à 100 :

```
interface FastEthernet0/0
 isis priority 100
```

A prend la place de A2 en une seconde environ. Le nouveau DIS s'impose dès que sa priorité est plus élevée, sans attendre que l'ancien tombe.

En coupant ensuite A1, une seule LSP change, celle du pseudo-nœud. A et A2 n'ont rien à renvoyer, car ils annoncent un lien vers le pseudo-nœud et pas vers chaque voisin.

## IPv6 et multi-topology

IPv6 est activé sur B, C et D seulement, avec deux réseaux : `2001:AAAA::/64` entre B et C, et `2001:BBBB::/64` entre C et D. A1, A2 et le switch ont été retirés avant cette partie.

```
router isis
 metric-style wide
 address-family ipv6
  multi-topology
```

Le mode multi-topology a besoin des métriques `wide`. Je les ai mises sur les cinq routeurs, même A et E qui restent en IPv4, pour que tous comprennent les mêmes LSP.

IS-IS calcule alors deux topologies séparées. Pour aller de B à C :

|      | Chemin | Métrique |
| ---- | ------ | -------- |
| IPv4 | par E  | 20       |
| IPv6 | direct | 10       |

La métrique de 30 ne s'applique qu'à IPv4, et E n'existe pas dans la topologie IPv6.

La différence se voit bien en coupant le lien B-C. En IPv4, rien ne change, puisque le trafic passait déjà par E. En IPv6, B n'a plus aucun chemin :

```
B#traceroute 2001:BBBB::1
% No valid source address for destination
```

Pour éviter ça, il faudrait activer IPv6 sur E et sur ses liens avec B et C.

## Fichiers

- `configurations/ipv4/` : configs des 7 routeurs à la fin de la partie IPv4
- `configurations/ipv6/` : configs de A, B, C, D et E à la fin de la partie IPv6
- `docs/` : schéma de la topologie
