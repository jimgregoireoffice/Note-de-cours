# Hyperviseurs et technologies de virtualisation

> [!NOTE]
> Cette note complète [Notions essentielles](00-notions-essentielles.md). Elle sert à comprendre **ce qui se passe sous le capot** et à répondre aux questions du genre « pourquoi VMware Workstation et pas ESXi? » ou « est-ce que Docker, c'est de la virtualisation? ».

## L'hyperviseur, plus en détail

Un **hyperviseur** est la couche logicielle qui <mark>partage les ressources physiques (processeur, mémoire, disque, réseau) entre plusieurs machines virtuelles</mark> et qui isole ces machines les unes des autres.

Il remplit trois rôles :

- **Allouer** les ressources à chaque VM (vCPU, RAM, disque, carte réseau virtuelle).
- **Isoler** les VM : une VM qui plante ne devrait pas faire planter les autres.
- **Traduire** les instructions de l'invité vers le matériel réel.

### Type 1 (bare metal)

L'hyperviseur s'installe **directement sur le matériel**, sans système d'exploitation intermédiaire.

| Caractéristique | Détail |
|---|---|
| Installation | Sur le serveur nu, à la place du système d'exploitation |
| Performance | Très élevée, proche du matériel |
| Usage | Serveurs de production, centres de données, infonuagique |
| Administration | Souvent à distance, par interface web ou console |
| Exemples | **VMware ESXi**, Microsoft Hyper-V Server, Proxmox VE, XCP-ng, Nutanix AHV |

### Type 2 (hosted)

L'hyperviseur est **une application installée sur un système d'exploitation existant**.

| Caractéristique | Détail |
|---|---|
| Installation | Comme un logiciel, sur Windows, Linux ou macOS |
| Performance | Bonne, mais avec un intermédiaire (l'OS hôte) |
| Usage | Laboratoires, tests, formation, poste de travail |
| Administration | Directement à la souris, sur le poste |
| Exemples | **VMware Workstation Pro**, Oracle VirtualBox, VMware Fusion (macOS), Parallels Desktop (macOS), QEMU (avec accélération) |

> [!IMPORTANT]
> <mark>VMware Workstation Pro est un hyperviseur de type 2</mark>. C'est le bon outil pour apprendre et faire des laboratoires, mais ce n'est pas ce qu'on installe sur un serveur de production : à ce niveau, on utilise ESXi ou Hyper-V.

> [!TIP]
> Moyen mnémotechnique : **type 1 = le patron est seul dans l'édifice** (l'hyperviseur parle directement au matériel). **Type 2 = le patron a un gérant au-dessus de lui** (le système d'exploitation hôte).

## La virtualisation assistée par le matériel

Pour qu'une VM soit rapide, le processeur doit offrir des instructions spécialisées qui permettent à l'hyperviseur de prendre le contrôle sans tout simuler.

| Technologie | Fabricant | Nom courant |
|---|---|---|
| **VT-x** | Intel | Intel Virtualization Technology |
| **AMD-V** | AMD | AMD Virtualization (anciennement SVM) |
| **EPT** | Intel | Extended Page Tables (gestion mémoire assistée) |
| **NPT / RVI** | AMD | Nested Page Tables |
| **IOMMU / VT-d** | Intel et AMD | Accès direct des périphériques à la mémoire |

Ces fonctions s'activent dans le **BIOS/UEFI** de l'ordinateur, souvent sous un nom comme :

- `Intel Virtualization Technology` ou `VT-x`
- `SVM Mode` ou `AMD-V`
- `Intel VT-d` ou `IOMMU`

### Vérifier que la virtualisation est activée dans Windows

1. Ouvrir le **Gestionnaire des tâches** (`Ctrl + Maj + Échap`).
2. Onglet **Performance**, puis **Processeur**.
3. Chercher la ligne **Virtualisation**.

Si on lit « **Activé** », tout va bien. Si on lit « Désactivé », il faut redémarrer dans le BIOS/UEFI pour l'activer.

> [!WARNING]
> Sans VT-x ou AMD-V, VMware Workstation refuse de démarrer une VM 64 bits avec un message du type *« This host supports Intel VT-x, but Intel VT-x is disabled »*. <mark>Ce n'est pas un problème de VMware : c'est un réglage du BIOS.</mark>

## Hyper-V, WSL2 et les conflits d'hyperviseurs

Sur Windows, plusieurs technologies peuvent vouloir utiliser la virtualisation matérielle en même temps :

- **Hyper-V** (l'hyperviseur de Microsoft, de type 1).
- **WSL2** (le sous-système Linux, qui roule dans une VM Hyper-V).
- **La virtualisation basée sur la virtualisation** (VBS), utilisée par Windows 11 pour la sécurité.
- **VMware Workstation** et **VirtualBox**.

Depuis les versions récentes, VMware Workstation Pro et VirtualBox peuvent cohabiter avec Hyper-V grâce à une couche de compatibilité (l'API Windows Hypervisor Platform). La performance des VM peut toutefois être réduite.

| Situation | Effet |
|---|---|
| Hyper-V activé + VMware Workstation récent | Fonctionne, souvent plus lentement |
| Hyper-V activé + VMware Workstation ancien | Erreur au démarrage de la VM |
| WSL2 installé | Active Hyper-V et la plateforme d'hyperviseur Windows |
| VM 64 bits refusée sans message clair | Vérifier VT-x, Hyper-V et VBS |

Pour désactiver Hyper-V quand c'est nécessaire (laboratoire seulement) :

```powershell
# Dans une invite PowerShell ouverte en tant qu'administrateur
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All
```

> [!WARNING]
> Désactiver Hyper-V <mark>casse WSL2, Docker Desktop, Sandbox Windows et certaines fonctions de sécurité</mark>. Il faut savoir pourquoi on le fait, et le réactiver ensuite.

## Virtualisation, émulation, conteneurisation

Ces trois mots ne veulent pas dire la même chose. C'est une question fréquente en entrevue et en examen.

| Technologie | Principe | Isolation | Performance | Exemple |
|---|---|---|---|---|
| **Virtualisation** | Un hyperviseur partage le matériel entre des VM complètes, chacune avec son noyau | Forte | Très bonne | VMware Workstation, ESXi |
| **Émulation** | Le logiciel **simule** un autre type de processeur, instruction par instruction | Forte | Lente | QEMU sans accélération, émulateurs de consoles |
| **Conteneurisation** | Plusieurs conteneurs partagent **le noyau de l'hôte**; on isole les processus, pas le matériel | Moyenne | Excellente | Docker, Podman, LXC |
| **Paravirtualisation** | L'invité sait qu'il est virtualisé et utilise des pilotes optimisés | Forte | Très bonne | Xen PV, pilotes VMware Tools |

> [!IMPORTANT]
> <mark>Un conteneur n'est pas une machine virtuelle.</mark> Une VM a son propre noyau et son propre système d'exploitation complet; un conteneur partage le noyau de l'hôte et ne contient que l'application et ses dépendances. C'est pour ça qu'un conteneur démarre en quelques secondes et une VM en quelques dizaines de secondes.

### Autres formes de virtualisation

| Forme | Définition courte |
|---|---|
| **VDI** (Virtual Desktop Infrastructure) | Les postes de travail sont des VM exécutées sur un serveur central; l'utilisateur s'y connecte à distance |
| **Infonuagique (IaaS)** | Une VM louée chez un fournisseur (AWS EC2, Azure VM, Google Compute Engine) |
| **Virtualisation de présentation** | Publier une application au lieu d'un bureau complet (RemoteApp, Citrix) |
| **Virtualisation de stockage** | Regrouper des disques physiques en un ensemble logique (SAN, RAID, vSAN) |
| **Virtualisation réseau** | Créer des réseaux logiques indépendants du câblage (VLAN, SDN, NSX) |
| **Virtualisation imbriquée** | Faire rouler un hyperviseur à l'intérieur d'une VM (utile pour apprendre ESXi) |

## Pourquoi virtualiser : avantages et limites

### Avantages

- **Économie de matériel** : un serveur physique peut remplacer plusieurs serveurs.
- **Isolation** : un test risqué ne touche pas le poste réel.
- **Rapidité** : créer, cloner, restaurer une VM prend quelques minutes.
- **Consolidation** : moins d'électricité, moins d'espace, moins de câblage.
- **Reproductibilité** : tout le monde peut repartir de la même image.
- **Reprise après sinistre** : une VM se copie et se redémarre ailleurs.

### Limites et inconvénients

- **Performances** : il y a toujours une couche entre l'invité et le matériel.
- **Point de défaillance unique** : si l'hôte tombe, toutes ses VM tombent.
- **Gestion des ressources** : une VM mal dimensionnée peut affamer l'hôte.
- **Complexité** : sauvegardes, licences, réseau et sécurité deviennent plus abstraits.
- **Sécurité** : une VM compromise peut devenir une plateforme d'attaque interne.
- **Licences** : chaque système invité garde ses propres règles de licence.

## À retenir

> [!IMPORTANT]
> - Un hyperviseur de **type 1** s'installe directement sur le matériel (ESXi, Hyper-V); un **type 2** s'installe sur un OS (VMware Workstation Pro, VirtualBox).
> - La virtualisation matérielle (**VT-x / AMD-V**) doit être activée dans le BIOS/UEFI.
> - Hyper-V, WSL2 et la sécurité VBS de Windows peuvent entrer en conflit avec VMware.
> - **Émulation** simule le processeur; **conteneurisation** partage le noyau; **virtualisation** isole des systèmes complets.
> - Les VM servent aux laboratoires et à la consolidation de serveurs, pas à remplacer un hyperviseur de type 1 en production.
