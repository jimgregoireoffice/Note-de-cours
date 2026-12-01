# Ping entre deux VM en mode Host-only

## Objectif

Vérifier que deux machines virtuelles connectées au même réseau Host-only peuvent communiquer entre elles avec la commande `ping`.

## Étapes

1. **Éteindre les VM**, puis ouvrir les paramètres de chacune (VM > Settings).
2. Dans **Network Adapter**, choisir **Host-only** pour les deux VM. Elles doivent utiliser le même réseau virtuel (par défaut VMnet1).
3. Vérifier que **Connected** et **Connect at power on** sont cochés.
4. Démarrer les deux VM.
5. Dans chaque VM, ouvrir l'invite de commandes et taper `ipconfig` pour noter l'adresse IP.
6. Vérifier que les deux adresses IP sont dans le **même sous-réseau** (même masque). Exemple : `192.168.10.10` et `192.168.10.11` avec le masque `255.255.255.0`. Une adresse en `169.254.x.x` signifie qu'aucune adresse n'a été attribuée : il faut alors configurer une IP fixe.
7. **Désactiver le pare-feu Windows** sur les deux VM (voir la section suivante).
8. Depuis la VM 1, tester avec l'adresse IP de la VM 2 : `ping 192.168.10.11`
9. Refaire le test dans l'autre sens : depuis la VM 2, `ping 192.168.10.10`
10. Une réponse du type `Réponse de 192.168.10.11 : octets=32 temps<1ms` confirme que la communication fonctionne.

## Importance du pare-feu

Par défaut, le pare-feu Windows **<mark>bloque les requêtes d'écho ICMP entrantes</mark>** (le ping). Si le pare-feu est actif, le ping peut échouer avec « Délai d'attente dépassé » même si le réseau virtuel est bien configuré.

> [!WARNING]
> - Le pare-feu doit être modifié **<mark>dans les VM</mark>**, et non sur l'hôte : c'est la VM qui reçoit le ping qui le bloque.
> - Pour un laboratoire, la méthode la plus simple est de **désactiver temporairement le pare-feu** sur les VM pendant le test.
> - Alternative plus sûre : garder le pare-feu actif et activer la règle entrante **Partage de fichiers et d'imprimantes (Demande d'écho - ICMPv4-In)**.
> - <mark>Réactiver le pare-feu après le test.</mark>

## Dépannage rapide

| Problème | Vérification |
|---|---|
| Délai d'attente dépassé | Pare-feu actif sur la VM qui reçoit le ping. |
| Hôte de destination inaccessible | IP dans des sous-réseaux différents ou adaptateurs sur des VMnet différents. |
| Adresse 169.254.x.x | Aucune adresse attribuée : configurer une IP fixe. |
| Deux cartes réseau dans la même plage | Désactiver la carte inutile. |

## À retenir

> [!IMPORTANT]
> - Les deux VM doivent être sur le même réseau Host-only.
> - Les adresses IP doivent être dans le même sous-réseau.
> - Le pare-feu des VM doit laisser passer l'ICMP (ou être désactivé temporairement).
> - Tester avec l'adresse IP, pas avec le nom de la machine.
