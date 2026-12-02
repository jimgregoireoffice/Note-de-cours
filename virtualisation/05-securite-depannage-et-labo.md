# Sécurité, dépannage et laboratoires

> [!NOTE]
> Cette note rassemble ce qu'on apprend vraiment en faisant des laboratoires : les erreurs qui reviennent, les réflexes de sécurité et une série d'exercices gradués pour pratiquer VMware Workstation Pro.

## Sécurité d'un laboratoire virtualisé

Une VM **n'est pas** un bac à sable parfait. Elle partage le processeur, la mémoire et le disque de l'hôte.

### Les risques à connaître

| Risque | Explication | Protection |
|---|---|---|
| **Évasion de VM** (*VM escape*) | Une faille permet de sortir de l'invité et d'exécuter du code sur l'hôte | Garder VMware à jour; ne pas exposer de VM non fiable |
| **Réseau partagé** | Une VM bridged est visible sur le réseau réel | Utiliser host-only pour les tests risqués |
| **Dossier partagé** | Un chemin direct entre l'hôte et l'invité | Désactiver les dossiers partagés |
| **Presse-papiers et glisser-déposer** | Transfert involontaire de contenu | Désactiver l'isolation des invités |
| **Instantané corrompu** | Un instantané n'est pas une sauvegarde | Copier la VM sur un autre support |
| **Image téléchargée piégée** | Une appliance OVA peut contenir du code malveillant | Télécharger seulement chez l'éditeur |
| **VM oubliée** | Une VM allumée et non maintenue devient une porte d'entrée | Inventorier et éteindre les VM inutilisées |

### Règles de base pour un laboratoire

- Créer un **dossier dédié** aux VM, par exemple `D:\VM\`, et ne rien y mélanger.
- Nommer les VM clairement (`LAB-WINSRV-2022`, `LAB-CLIENT-01`).
- Prendre un **instantané nommé** avant chaque manipulation importante.
- Ne jamais utiliser un compte personnel ou un mot de passe réel dans une VM de test.
- Pour un test de logiciel inconnu : réseau **host-only**, VMware Tools absent, dossiers partagés désactivés.
- Documenter ce qu'on fait : une note par laboratoire, avec les commandes et les résultats.
- Éteindre proprement la VM et supprimer les VM devenues inutiles.

> [!DANGER]
> Ne jamais brancher une VM de test sur le réseau **bridged** d'une entreprise ou d'une école, et ne jamais y laisser une VM infectée allumée. <mark>Une VM compromise sur un réseau réel attaque de vrais appareils.</mark>

## Instantanés, clones et modèles

Trois outils proches, souvent confondus.

| Outil | Ce qu'il fait | Quand l'utiliser |
|---|---|---|
| **Instantané** (*snapshot*) | Enregistre l'état exact à un instant T | Juste avant une manipulation risquée |
| **Clone** | Copie complète ou liée d'une VM | Créer plusieurs VM à partir d'une base installée |
| **Modèle** (*template*) | VM de référence, souvent en lecture seule | Déployer rapidement plusieurs VM identiques |

Règles sur les instantanés :

- Un instantané **grossit** : chaque nouveau bloc modifié est conservé.
- Prendre un instantané **VM éteinte** donne un résultat plus fiable qu'une VM allumée.
- Ne pas empiler 10 instantanés : cela ralentit la VM et complique le retour arrière.
- **Fusionner** ou **supprimer** les instantanés quand ils ne servent plus (attention : « supprimer » consolide les données, cela ne revient pas en arrière).
- Un instantané **ne protège pas** contre la perte du disque : il vit dans le même dossier.

> [!WARNING]
> <mark>Reverting vers un instantané efface tout ce qui a été fait depuis.</mark> Sauvegarder les fichiers produits dans l'invité avant de revenir en arrière.

## Les pannes classiques

| Message ou symptôme | Cause | Solution |
|---|---|---|
| *« Intel VT-x is disabled »* | Virtualisation désactivée dans le BIOS/UEFI | Activer VT-x / AMD-V dans le firmware |
| *« VMware Workstation and Hyper-V are not compatible »* | Hyper-V, WSL2 ou VBS actif | Mettre à jour VMware, ou désactiver Hyper-V |
| *« The file is in use »* | Une autre instance ou un processus tient le verrou | Fermer VMware, supprimer le dossier `.lck` en dernier recours |
| VM très lente | Trop de vCPU, RAM insuffisante, disque lent, antivirus | Revenir à 2 vCPU, libérer de la RAM, déplacer sur un SSD |
| Écran noir au démarrage | Problème d'affichage ou d'accélération 3D | Désactiver l'accélération 3D, démarrer en mode basse résolution |
| Souris capturée, impossible de sortir | VMware Tools manquant | Installer VMware Tools, ou utiliser `Ctrl + Alt` |
| Résolution figée en petit | VMware Tools non installé | Installer les Tools, redimensionner la fenêtre |
| Disque plein sur l'hôte | Disques dynamiques qui ont grossi, instantanés | Compacter, supprimer les instantanés, déplacer les VM |
| Heure décalée dans l'invité | Pas de synchronisation | Activer la synchronisation de l'heure des Tools |
| Copier-coller ne fonctionne pas | Isolation des invités ou Tools | Vérifier les réglages et installer les Tools |
| VM ne démarre plus après un changement | Configuration `.vmx` invalide | Consulter le fichier `.log`, restaurer un instantané |
| Impossible d'ouvrir une VM copiée | Conflit d'identifiant ou de verrou | Utiliser **File > Open** sur le `.vmx`, pas un double-clic sur un `.vmdk` |

### Où chercher quand ça ne marche pas

1. Le **message d'erreur exact**, recopié tel quel dans une recherche.
2. Le fichier **`.log`** du dossier de la VM.
3. Les **services VMware** sur l'hôte.
4. Le **journal des événements Windows** de l'hôte.
5. Les paramètres réseau avec `ipconfig /all` dans l'invité.

## Exercices progressifs

### Exercice 1 — Première VM (base)

**Objectif** : créer une VM et y installer un système.

1. Créer une VM avec l'ISO d'une distribution Linux légère (Ubuntu, Debian ou Linux Mint).
2. Attribuer 2 vCPU, 2 Go de RAM et un disque dynamique de 30 Go.
3. Choisir le mode **NAT**.
4. Installer le système, puis installer `open-vm-tools`.
5. Vérifier l'accès à Internet avec `ping 8.8.8.8` et `nslookup`.

**À remettre** : capture de `ipconfig` ou `ip a`, et preuve du ping.

### Exercice 2 — Deux VM en host-only

**Objectif** : faire communiquer deux VM isolées.

1. Cloner la VM de l'exercice 1 pour obtenir une deuxième VM.
2. Passer les deux VM en **host-only**.
3. Configurer une adresse fixe dans chacune (`192.168.50.10` et `192.168.50.11`, masque `255.255.255.0`).
4. Vérifier la communication dans les deux sens avec `ping`.
5. Justifier l'absence d'accès à Internet.

### Exercice 3 — Comparer les modes réseau

**Objectif** : observer la différence entre NAT, bridged et host-only.

1. Passer une VM dans chacun des trois modes, une à la fois.
2. Noter à chaque fois : adresse IP, passerelle, accès Internet, visibilité depuis l'hôte.
3. Remplir un tableau comparatif avec les résultats observés.

**À remettre** : le tableau rempli et une phrase d'interprétation par mode.

### Exercice 4 — Instantanés et retour arrière

**Objectif** : comprendre le coût et l'utilité d'un instantané.

1. Prendre un instantané nommé `avant-modif`.
2. Créer un fichier volumineux dans l'invité (par exemple 500 Mo).
3. Observer la taille du dossier de la VM sur l'hôte.
4. Revenir à l'instantané et vérifier que le fichier a disparu.

### Exercice 5 — Redirection de port

**Objectif** : publier un service depuis une VM en NAT.

1. Installer un serveur web minimal dans la VM (`apt install nginx` ou Apache).
2. Dans **Virtual Network Editor > VMnet8 > NAT Settings**, rediriger le port `8080` de l'hôte vers le port `80` de la VM.
3. Ouvrir `http://localhost:8080` depuis l'hôte.
4. Expliquer pourquoi la VM n'était pas joignable avant la redirection.

### Exercice 6 — Laboratoire de sécurité isolé

**Objectif** : simuler un environnement d'analyse.

1. Créer une VM avec un réseau **host-only**, sans VMware Tools, sans dossier partagé.
2. Documenter la configuration d'isolation dans une note.
3. Vérifier depuis l'invité qu'aucune adresse publique n'est joignable.

## Checklist avant de remettre un laboratoire

- [ ] La VM porte un nom clair et se trouve dans le bon dossier.
- [ ] Les ressources attribuées sont raisonnables (2 vCPU, RAM laissée à l'hôte).
- [ ] Le mode réseau correspond à l'objectif du laboratoire.
- [ ] VMware Tools est installé (sauf pour un test d'isolation).
- [ ] Un instantané nommé a été pris avant les manipulations.
- [ ] Les captures d'écran montrent les commandes **et** les résultats.
- [ ] Le dépannage rencontré est documenté (message d'erreur, solution).
- [ ] Les VM de test risquées sont éteintes ou supprimées.

## À retenir

> [!IMPORTANT]
> - Une VM n'est pas un bac à sable parfait : elle partage le matériel de l'hôte.
> - Pour un test risqué : host-only, sans Tools, sans dossier partagé.
> - Un instantané n'est pas une sauvegarde, et revenir en arrière efface les changements.
> - `169.254.x.x`, VT-x désactivé et Hyper-V actif sont les trois pannes les plus fréquentes.
> - Un bon laboratoire se documente : commandes, résultats, erreurs et solutions.
