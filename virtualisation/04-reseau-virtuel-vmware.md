# Le réseau virtuel de VMware Workstation

> [!NOTE]
> La note [Ping entre deux VM en mode Host-only](01-ping-host-only.md) montre le mode host-only en pratique. Cette note explique **comment VMware construit ses réseaux** : les commutateurs virtuels, les services NAT et DHCP, et le dépannage.

## Les commutateurs virtuels (VMnet)

VMware Workstation crée sur l'hôte des **commutateurs virtuels** appelés **VMnet**. Chaque carte réseau d'une VM est branchée à l'un de ces commutateurs.

| VMnet | Mode par défaut | Rôle |
|---|---|---|
| **VMnet0** | Bridged (pont) | Relie les VM au réseau physique de l'hôte |
| **VMnet1** | Host-only | Réseau privé entre l'hôte et les VM, sans Internet |
| **VMnet8** | NAT | Réseau privé avec accès à Internet par l'hôte |
| **VMnet2 à VMnet7, VMnet9 à VMnet19** | Non utilisé | Commutateurs personnalisés, à configurer au besoin |

On les voit et on les modifie dans **Edit > Virtual Network Editor** (dans les versions récentes, cette fenêtre demande les droits d'administrateur).

> [!IMPORTANT]
> <mark>Les modes NAT, bridged et host-only ne sont pas trois « types de réseau » différents : ce sont trois façons de brancher la carte réseau virtuelle sur un commutateur virtuel.</mark>

## Valeurs par défaut typiques

Après une installation standard, on retrouve souvent :

| Élément | Valeur typique |
|---|---|
| Adaptateur hôte de VMnet1 | `192.168.x.1` |
| Adaptateur hôte de VMnet8 | `192.168.x.1` |
| Passerelle NAT de VMnet8 | `192.168.x.2` |
| Plage DHCP de VMnet8 | `192.168.x.128` à `192.168.x.254` |
| Serveur DNS transmis par le NAT | Adresses DNS de l'hôte |

Les deux derniers chiffres du deuxième octet varient d'une installation à l'autre (`192.168.10.x`, `192.168.233.x`, etc.). C'est pour cette raison qu'il faut **toujours vérifier avec `ipconfig`** au lieu de supposer une adresse.

## Mode NAT en détail

Le NAT de VMware n'est pas le NAT du routeur de la maison : c'est un **service logiciel sur l'hôte** (`VMware NAT Service`) qui traduit les adresses.

Fonctionnement :

1. La VM reçoit une adresse dans le réseau VMnet8, par exemple `192.168.233.128`.
2. Elle envoie son trafic à la passerelle virtuelle `192.168.233.2`.
3. Le service NAT remplace l'adresse source par celle de l'hôte et transmet la requête.
4. Au retour, il retraduit et remet le paquet à la bonne VM.

Conséquences :

- La VM **a accès à Internet** sans configuration.
- La VM **n'est pas visible** depuis le réseau local : personne ne peut l'atteindre directement.
- Plusieurs VM en NAT peuvent sortir en même temps, chacune avec sa propre adresse interne.
- La VM peut joindre l'hôte, mais l'hôte ne peut pas initier une connexion vers elle sans redirection de port.

### Redirection de port (port forwarding)

Pour rendre un service d'une VM accessible depuis l'hôte ou depuis le réseau local :

**Virtual Network Editor > VMnet8 > NAT Settings > Add**

| Champ | Exemple |
|---|---|
| Host port | `8080` |
| Type | TCP |
| Virtual machine IP address | `192.168.233.128` |
| Virtual machine port | `80` |

Ensuite, `http://localhost:8080` sur l'hôte atteint le serveur web de la VM.

> [!TIP]
> La redirection de port est la façon propre d'exposer un serveur de laboratoire en NAT. C'est aussi le principe utilisé par un routeur domestique pour publier un serveur sur Internet.

## Mode bridged en détail

En mode bridged, la carte réseau virtuelle est **raccordée au réseau physique**. La VM obtient une adresse du **même réseau que l'hôte**, généralement par le DHCP du routeur réel.

- La VM apparaît comme un ordinateur de plus sur le réseau (elle a une adresse `192.168.1.x` comme les autres).
- Les autres appareils du réseau peuvent la joindre.
- L'administrateur du réseau peut voir et bloquer la VM comme n'importe quel poste.

> [!WARNING]
> Deux pièges fréquents en mode bridged :
> - <mark>Le réglage « Automatic » choisit une carte au hasard</mark> (Wi-Fi, Ethernet, VPN, adaptateur virtuel). Il faut sélectionner explicitement la bonne carte physique dans les paramètres de la VM.
> - Sur un réseau d'entreprise ou d'école, la VM peut déclencher une alerte de sécurité ou être mise en quarantaine. <mark>En laboratoire scolaire, mieux vaut éviter le bridged sur le réseau de l'établissement.</mark>

## Mode host-only en détail

Le mode host-only crée un réseau **entièrement interne** : l'hôte et les VM se voient, mais rien ne sort.

- Aucune passerelle par défaut vers Internet.
- Le DHCP de VMware peut quand même distribuer des adresses sur VMnet1.
- Si le DHCP de VMnet1 est désactivé et qu'aucune adresse fixe n'est configurée, l'invité s'attribue une adresse `169.254.x.x` (APIPA) : c'est le symptôme vu dans la note sur le ping.

### Donner un accès Internet à un laboratoire host-only

Deux méthodes courantes :

1. **Partage de connexion Windows** : dans les propriétés de la carte de l'hôte connectée à Internet, onglet **Partage**, cocher « Autoriser d'autres utilisateurs du réseau à se connecter… » et choisir l'adaptateur VMnet1. L'hôte devient passerelle (`192.168.x.1`).
2. **Une VM routeur** : une VM avec deux cartes (une en bridged ou NAT, une en host-only) qui fait office de routeur et de pare-feu. C'est l'exercice classique pour apprendre le routage.

> [!IMPORTANT]
> <mark>Le host-only est le mode à privilégier pour les laboratoires de sécurité, de domaine Active Directory ou de tests destructifs</mark> : la VM ne peut pas atteindre le réseau réel ni Internet.

## Choisir le bon mode

| Besoin | Mode recommandé |
|---|---|
| La VM doit aller sur Internet, simplement | **NAT** |
| La VM doit être joignable par les autres postes du réseau | **Bridged** |
| Laboratoire isolé entre l'hôte et plusieurs VM | **Host-only** |
| Simuler un réseau d'entreprise complet (routeur, serveur, clients) | **Host-only** + une VM routeur, ou commutateurs VMnet personnalisés |
| Tester un logiciel malveillant | **Host-only**, sans Tools, sans dossier partagé |
| Serveur web à consulter depuis l'hôte | **NAT** + redirection de port |

## Vérifier et dépanner

### Commandes utiles dans l'invité

```text
ipconfig /all            Windows : adresse, masque, passerelle, DNS, bail DHCP
ipconfig /release        Windows : libérer l'adresse
ipconfig /renew          Windows : redemander une adresse
ipconfig /flushdns       Windows : vider le cache DNS
ping 192.168.x.2         tester la passerelle NAT
ping 8.8.8.8             tester Internet sans dépendre du DNS
nslookup exemple.com     tester la résolution de noms
```

```bash
ip a                      Linux : adresses des interfaces
ip route                  Linux : table de routage
ping -c 4 192.168.x.2     tester la passerelle
```

### Sur l'hôte

- Vérifier les **services** : `VMware NAT Service`, `VMware DHCP Service`, `VMware Authorization Service`.
- Vérifier les **cartes réseau virtuelles** dans `ncpa.cpl` (`VMnet1`, `VMnet8`).
- Restaurer les réglages par défaut : **Virtual Network Editor > Change Settings > Restore Defaults**.

### Tableau de dépannage

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Adresse `169.254.x.x` | Pas de DHCP, pas d'adresse fixe | `ipconfig /all`, DHCP de VMnet1 |
| Ping vers Internet échoue, ping vers la passerelle réussit | DNS ou NAT | `ping 8.8.8.8`, puis `nslookup` |
| Aucune communication entre deux VM host-only | VMnet différents | Paramètres réseau de chaque VM |
| La VM bridged n'obtient pas d'adresse | Mauvaise carte physique choisie | « Bridged to » dans les paramètres |
| L'hôte ne peut pas joindre un service de la VM en NAT | Pas de redirection de port | NAT Settings du VMnet8 |
| Ping échoue alors que le réseau est correct | Pare-feu de l'invité | Voir la note sur le ping host-only |
| Connexion très lente ou instable | Carte Wi-Fi en bridged, ou antivirus | Tester en NAT |

> [!TIP]
> Méthode de dépannage en quatre étapes, dans cet ordre : **adresse IP → passerelle → DNS → pare-feu**. On ne teste pas Internet avant d'avoir une adresse valide.

## À retenir

> [!IMPORTANT]
> - VMnet0 = bridged, VMnet1 = host-only, VMnet8 = NAT.
> - Le NAT de VMware est un service sur l'hôte, pas le routeur du réseau.
> - En NAT, la VM sort mais n'est pas joignable : il faut une redirection de port.
> - En bridged, la VM est un poste de plus sur le réseau physique.
> - En host-only, il n'y a pas d'Internet par défaut.
> - `169.254.x.x` signifie « aucune adresse obtenue ».
