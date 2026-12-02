# Ressources, disques virtuels et VMware Tools

> [!NOTE]
> La note [Notions essentielles](00-notions-essentielles.md) dit *quoi* attribuer à une VM. Cette note explique *comment* le faire correctement, où se trouvent les fichiers et comment obtenir de bonnes performances.

## Dimensionner le processeur

Dans les paramètres d'une VM, VMware Workstation demande deux choses : le **nombre de processeurs** (sockets) et le **nombre de cœurs par processeur**.

| Réglage | Signification |
|---|---|
| **Number of processors** | Nombre de processeurs virtuels (sockets) présentés à l'invité |
| **Number of cores per processor** | Nombre de cœurs dans chaque processeur virtuel |
| **Total vCPU** | Processeurs × cœurs |

Règles pratiques :

- Pour un laboratoire, **2 vCPU** suffisent presque toujours.
- Ne jamais dépasser le nombre de **cœurs physiques** de l'hôte.
- Un seul processeur virtuel avec 2 cœurs est souvent mieux reconnu qu'un système à 4 sockets d'un cœur.
- Windows 10/11 **Édition famille** ne gère qu'un seul socket physique : mettre 1 processeur et 2 ou 4 cœurs.

> [!WARNING]
> Attribuer 8 vCPU à une VM sur un processeur à 4 cœurs force l'hyperviseur à attendre que les 8 threads soient libres en même temps (*CPU ready time*). Résultat : <mark>la VM est plus lente qu'avec 2 vCPU</mark>.

## Dimensionner la mémoire

| Notion | Explication |
|---|---|
| **RAM de la VM** | Mémoire réservée à l'invité au démarrage |
| **Mémoire vidéo** | Mémoire de la carte graphique virtuelle (64 Mo à 8 Go selon l'usage) |
| **Fichier `.vmem`** | Fichier de pagination de la VM, créé quand elle est allumée |
| **Swap de l'hôte** | Si l'hôte manque de RAM, il écrit la mémoire des VM sur le disque : tout ralentit |

Règles pratiques :

- Laisser à l'hôte **au moins 4 Go** (idéalement 8 Go) de RAM libre.
- Pour un Windows 10/11 invité : **4 Go minimum**, 8 Go pour être confortable.
- Pour un Linux serveur sans interface : **1 à 2 Go** suffisent.
- Augmenter la mémoire vidéo seulement si on utilise une interface graphique lourde, un navigateur ou de la 3D.

## Le disque virtuel

Un disque virtuel est un **fichier** sur le disque de l'hôte qui se fait passer pour un disque dur aux yeux de l'invité.

### Types de provisionnement

| Type | Comment ça fonctionne | Avantage | Inconvénient |
|---|---|---|---|
| **Alloué immédiatement** (*thick*, préalloué) | Le fichier prend tout l'espace tout de suite | Plus rapide, fragmentation réduite | Prend tout l'espace disque dès la création |
| **Dynamique** (*thin*, à croissance) | Le fichier grossit au fur et à mesure | Économise l'espace | Plus lent, se fragmente, ne rétrécit pas tout seul |

> [!TIP]
> Pour un laboratoire sur un ordinateur portable avec peu d'espace libre, choisir **dynamique**. Pour une VM qu'on utilise souvent et qu'on veut rapide, choisir **alloué immédiatement**.

### Agrandir un disque

1. Éteindre la VM (ou utiliser l'option à chaud si elle est disponible).
2. **VM > Settings > Hard Disk > Expand**.
3. Entrer la nouvelle taille.

> [!WARNING]
> Agrandir le disque virtuel **n'agrandit pas la partition à l'intérieur de l'invité**. Il faut ensuite, dans le système invité, étendre le volume :
> - **Windows** : Gestion des disques (`diskmgmt.msc`), clic droit sur le volume > **Étendre le volume**.
> - **Linux** : `growpart` puis `resize2fs` (ext4) ou `xfs_growfs` (XFS).

### Compacter un disque dynamique

Un disque dynamique ne rétrécit jamais tout seul, même après avoir supprimé des fichiers dans l'invité.

- Dans l'invité Windows : **VM > Manage > Clean Up Disks**, ou l'utilitaire de défragmentation avec l'option de compactage.
- En ligne de commande sur l'hôte :

```text
"C:\Program Files (x86)\VMware\VMware Workstation\vmware-vdiskmanager.exe" -k "D:\VM\MaVM\MaVM.vmdk"
```

## Les fichiers d'une machine virtuelle

Une VM n'est pas un seul fichier : c'est un **dossier**. Il faut connaître ces extensions, parce qu'un examen ou un dépannage porte souvent dessus.

| Fichier | Rôle |
|---|---|
| `.vmx` | **Fichier de configuration** : RAM, CPU, réseau, chemins. C'est le fichier qu'on ouvre pour « ouvrir » une VM. |
| `.vmdk` | **Disque virtuel** (un descripteur texte + un ou plusieurs fichiers de données `-flat.vmdk`) |
| `.vmsd` | Métadonnées des instantanés |
| `.vmsn` | État de la mémoire au moment d'un instantané |
| `.nvram` | Mémoire CMOS virtuelle (réglages du BIOS de la VM) |
| `.vmem` | Mémoire de la VM quand elle est allumée ou suspendue |
| `.log` | Journal de la VM : première place à consulter en cas de problème |
| `.lck` | Dossier de verrou : présent quand la VM est en cours d'utilisation |
| `.vmtm` | Fichier d'équipe (team), pour plusieurs VM liées |
| `.ova` / `.ovf` | Format d'export/import standard, portable entre hyperviseurs |

> [!WARNING]
> <mark>Ne jamais déplacer, renommer ou supprimer un fichier à l'intérieur du dossier d'une VM à la main.</mark> Utiliser **VM > Removable Devices**, **Settings** ou l'explorateur de banque de données de VMware. Un `.vmdk` déplacé casse la VM.

> [!TIP]
> Pour déplacer une VM vers un autre ordinateur, utiliser **File > Export to OVF** (ou copier le dossier complet VM éteinte). L'OVF est le format standard, lisible par VirtualBox et par les hyperviseurs de serveur.

## VMware Tools

**VMware Tools** est le paquet de pilotes et de services installé **dans le système invité**. Sans lui, la VM fonctionne, mais mal.

Ce que VMware Tools apporte :

- **Pilotes optimisés** pour la carte vidéo, la carte réseau et le contrôleur de disque (VMXNET3, PVSCSI).
- **Souris intégrée** : plus besoin de `Ctrl + Alt` pour sortir de la VM.
- **Presse-papiers partagé** et **glisser-déposer** entre l'hôte et l'invité.
- **Dossiers partagés** (HGFS).
- **Synchronisation de l'heure** avec l'hôte.
- **Redimensionnement automatique** de la résolution.
- **Scripts de démarrage et d'arrêt** propres (shutdown graceful depuis VMware).
- **Possibilité de prendre un instantané avec quiescence** (cohérence des données).

### Installer VMware Tools

**Windows** : menu **VM > Install VMware Tools**, puis exécuter le lecteur DVD virtuel dans l'invité et suivre l'assistant.

**Linux** : préférer les paquets libres fournis par la distribution, plus faciles à mettre à jour.

```bash
sudo apt update && sudo apt install open-vm-tools open-vm-tools-desktop   # Debian / Ubuntu
sudo dnf install open-vm-tools open-vm-tools-desktop                     # Fedora / RHEL
```

> [!IMPORTANT]
> <mark>Sur Linux, `open-vm-tools` remplace le paquet officiel VMware Tools</mark> et c'est la méthode recommandée. Sur Windows, il faut le paquet VMware fourni par Workstation.

## Dossiers partagés et périphériques

| Fonction | Réglage | Remarque |
|---|---|---|
| **Dossier partagé** | VM > Settings > Options > Shared Folders | Nécessite VMware Tools |
| **Glisser-déposer** | VM > Settings > Options > Guest Isolation | À désactiver sur une VM non fiable |
| **Presse-papiers partagé** | Même écran | À désactiver entre deux VM de test |
| **Clé USB** | VM > Removable Devices > USB | La clé est « retirée » de l'hôte pendant qu'elle est dans la VM |
| **Carte son, imprimante** | Removable Devices | Optionnel |
| **Accélération 3D** | Settings > Display | À activer seulement si l'invité en a besoin |

> [!WARNING]
> Les dossiers partagés et le presse-papiers partagé sont des **chemins de transfert entre l'hôte et l'invité**. Sur une VM qui exécute du code inconnu ou un échantillon de logiciel malveillant, il faut les désactiver et retirer la carte réseau.

## Performance : les réglages qui changent tout

- Installer la VM sur un **SSD**, jamais sur une clé USB ou un disque externe lent.
- Allouer le disque **immédiatement** si l'espace le permet.
- Mettre **2 vCPU**, pas 8.
- Laisser suffisamment de RAM à l'hôte.
- Installer **VMware Tools**.
- Désactiver l'accélération 3D si l'invité n'en a pas besoin.
- Fermer les VM inutilisées : une VM allumée consomme de la RAM même inactive.
- Sur un poste de travail géré, **exclure le dossier des VM de l'analyse antivirus de l'hôte** (si la politique le permet) : sinon chaque écriture disque est analysée deux fois.

> [!TIP]
> Une VM lente n'est presque jamais un problème de VMware : c'est un manque de RAM sur l'hôte, un disque saturé, un antivirus trop zélé ou trop de vCPU attribués.

## À retenir

> [!IMPORTANT]
> - Le total de vCPU = processeurs × cœurs, et il ne doit pas dépasser les cœurs physiques.
> - Le disque virtuel est un fichier `.vmdk`; alloué (thick) ou dynamique (thin).
> - Agrandir le disque ne suffit pas : il faut aussi étendre la partition dans l'invité.
> - Le `.vmx` est la configuration, le `.vmdk` le disque, le `.log` le journal de dépannage.
> - VMware Tools apporte les pilotes, la souris intégrée, les dossiers partagés et la synchronisation de l'heure.
> - On ne manipule jamais les fichiers d'une VM à la main.
