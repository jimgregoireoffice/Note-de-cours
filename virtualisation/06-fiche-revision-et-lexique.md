# Fiche de révision et lexique

> [!NOTE]
> Fiche condensée pour la révision avant un examen ou une évaluation de laboratoire. Tout le contenu vient des autres notes du dossier.

## Les 10 notions à savoir sans hésiter

| # | Notion | Réponse courte |
|---|---|---|
| 1 | Virtualisation | Exécuter plusieurs systèmes d'exploitation sur un même ordinateur physique |
| 2 | Hyperviseur | Logiciel qui crée et gère les VM |
| 3 | Type 1 vs type 2 | Type 1 sur le matériel (ESXi); type 2 sur un OS (VMware Workstation Pro) |
| 4 | Hôte / invité | Hôte = ordinateur physique; invité = système dans la VM |
| 5 | VMnet0/1/8 | 0 = bridged, 1 = host-only, 8 = NAT |
| 6 | NAT | La VM sort par l'hôte, mais n'est pas joignable de l'extérieur |
| 7 | Host-only | Réseau privé hôte + VM, sans Internet par défaut |
| 8 | Bridged | La VM est un poste de plus sur le réseau physique |
| 9 | Instantané | État enregistré de la VM à un instant T, réversible |
| 10 | VMware Tools | Pilotes et services installés dans l'invité pour les performances et l'intégration |

## Chiffres et repères utiles

| Repère | Valeur |
|---|---|
| Configuration minimale d'un laboratoire | 2 vCPU, 2 à 4 Go de RAM, 30 Go de disque |
| RAM à laisser à l'hôte | 4 Go minimum, idéalement 8 Go |
| Adresse APIPA (aucune adresse obtenue) | `169.254.x.x` |
| Passerelle NAT typique | `192.168.x.2` |
| Adaptateur hôte typique de VMnet1 et VMnet8 | `192.168.x.1` |
| Raccourci pour libérer la souris | `Ctrl + Alt` |
| Extensions | `.vmx` configuration, `.vmdk` disque, `.vmsd` instantanés, `.log` journal |

## Tableau comparatif des modes réseau

| Critère | NAT | Bridged | Host-only |
|---|---|---|---|
| Accès à Internet | Oui, par l'hôte | Oui, directement | Non par défaut |
| Adresse IP | Réseau VMnet8 | Réseau physique de l'hôte | Réseau VMnet1 |
| Visible depuis le réseau local | Non | Oui | Non |
| Joignable depuis l'hôte | Oui | Oui | Oui |
| Isolation | Moyenne | Faible | Forte |
| Usage typique | Navigation, mises à jour | Simuler un poste du réseau | Laboratoire isolé |

## Questions types et réponses courtes

**Pourquoi ne pas donner 8 vCPU à une VM?**
Parce que l'hôte doit fournir ces threads simultanément. Au-delà du nombre de cœurs physiques, la VM attend et devient plus lente.

**Pourquoi le ping entre deux VM échoue-t-il alors que le réseau est bon?**
Le pare-feu de l'invité qui reçoit bloque l'ICMP entrant. Il faut autoriser l'écho ICMP ou le désactiver temporairement.

**Quelle différence entre un instantané et une sauvegarde?**
L'instantané vit dans le même dossier que la VM et ne protège pas contre une perte de disque. Une sauvegarde est une copie indépendante, sur un autre support.

**Pourquoi agrandir le disque virtuel ne change-t-il rien dans Windows?**
Le fichier `.vmdk` grossit, mais la partition de l'invité garde sa taille. Il faut étendre le volume dans le système invité.

**Un conteneur Docker est-il une VM?**
Non. Le conteneur partage le noyau de l'hôte; la VM a son propre noyau et son système complet.

**Pourquoi activer VT-x dans le BIOS?**
Pour que le processeur offre les instructions d'assistance à la virtualisation, sans lesquelles une VM 64 bits ne démarre pas.

**Que signifie une adresse en `169.254.x.x`?**
Que l'invité n'a obtenu aucune adresse par DHCP et s'est auto-attribué une adresse APIPA : le réseau virtuel ou le DHCP est mal configuré.

## Lexique français / anglais

| Français | Anglais | Définition |
|---|---|---|
| Machine virtuelle | Virtual machine (VM) | Ordinateur logiciel exécuté par un hyperviseur |
| Hôte | Host | Ordinateur physique qui exécute les VM |
| Invité | Guest | Système d'exploitation dans la VM |
| Hyperviseur | Hypervisor | Logiciel de virtualisation |
| Instantané | Snapshot | Enregistrement réversible de l'état d'une VM |
| Clone lié | Linked clone | Copie qui dépend de la VM d'origine |
| Clone complet | Full clone | Copie indépendante |
| Disque préalloué | Thick provisioned | Espace réservé d'avance |
| Disque dynamique | Thin provisioned | Espace alloué à la demande |
| Carte réseau virtuelle | Virtual NIC | Adaptateur réseau de la VM |
| Commutateur virtuel | Virtual switch (VMnet) | Réseau virtuel de VMware |
| Redirection de port | Port forwarding | Traduire un port de l'hôte vers un port de la VM |
| Paravirtualisation | Paravirtualization | Virtualisation avec pilotes conscients de l'hyperviseur |
| Conteneur | Container | Isolation de processus partageant le noyau de l'hôte |
| Infonuagique | Cloud computing | Ressources informatiques louées à la demande |
| Reprise après sinistre | Disaster recovery | Remise en service après une panne majeure |
| Émulation | Emulation | Simulation logicielle d'un autre processeur |

## Plan de révision en trois passes

1. **Comprendre** : relire [Notions essentielles](00-notions-essentielles.md) et [Hyperviseurs et technologies](02-hyperviseurs-et-technologies.md).
2. **Manipuler** : refaire les exercices 1, 2 et 4 de la note [Sécurité, dépannage et laboratoires](05-securite-depannage-et-labo.md).
3. **Vérifier** : répondre aux questions types ci-dessus sans regarder les réponses, puis relire les tableaux comparatifs.

> [!IMPORTANT]
> Si une réponse ne vient pas naturellement, retourner à la note correspondante plutôt que de mémoriser la fiche. La fiche sert à vérifier, pas à remplacer la compréhension.
