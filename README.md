# Mes notes de cours

Bienvenue dans mon dépôt de notes pour mes cours en soutien informatique.

## Légende des couleurs

Chaque note utilise le même code visuel. Le but : repérer d’un coup d’œil ce qui est important, sans tout relire.

| Repère | Signification |
|---|---|
| <mark>texte surligné</mark> | Terme clé ou définition à mémoriser. |
| ![Note](https://img.shields.io/badge/-Note-0969da?style=flat-square) | Contexte ou précision utile, mais secondaire. |
| ![Astuce](https://img.shields.io/badge/-Astuce-1a7f37?style=flat-square) | Truc, mnémotechnique ou méthode plus rapide. |
| ![À retenir](https://img.shields.io/badge/-%C3%80%20retenir-8250df?style=flat-square) | L’essentiel de la note : ce qui peut tomber à l’examen. |
| ![Attention](https://img.shields.io/badge/-Attention-9a6700?style=flat-square) | Piège ou erreur fréquente. |
| ![Danger](https://img.shields.io/badge/-Danger-cf222e?style=flat-square) | Action risquée ou irréversible. |

Une même couleur veut toujours dire la même chose, d’une note à l’autre. Les repères colorés s’affichent sur GitHub; dans un éditeur Markdown local, les encadrés apparaissent comme de simples citations et les pastilles ci-dessus ne s’affichent pas.

## Réseaux locaux

Notes sur les réseaux locaux, l’adressage IP, le DHCP, le NAT, les routeurs et les pare-feu.

- [Introduction — Réseaux locaux](reseaux-locaux/00-introduction.md)
- [Notions de base des réseaux locaux](reseaux-locaux/01-notions-de-base.md)
- [Structures de réseaux](reseaux-locaux/02-structures-de-reseaux.md)
- [Consulter les propriétés TCP/IP](reseaux-locaux/03-consulter-proprietes-tcp-ip.md)
- [Vider le cache DNS avec ipconfig /flushdns](reseaux-locaux/04-vider-cache-dns.md)
- [Convertir une adresse IPv4 : décimal ↔ binaire](reseaux-locaux/05-conversion-ipv4-binaire-decimal.md)

## Virtualisation

Notes et laboratoires réalisés avec **VMware Workstation Pro** (hyperviseur de type 2, gratuit depuis la version 17.5.2).

Parcours suggéré : notions de base → hyperviseurs et technologies → ressources et disques → réseau virtuel → laboratoires → fiche de révision.

- [Notions essentielles de la virtualisation](virtualisation/00-notions-essentielles.md) — VM, hôte, invité, hyperviseur, ISO, instantanés, modes réseau.
- [Ping entre deux VM en mode Host-only](virtualisation/01-ping-host-only.md) — laboratoire de communication entre deux VM isolées.
- [Hyperviseurs et technologies](virtualisation/02-hyperviseurs-et-technologies.md) — type 1 et type 2, VT-x/AMD-V, Hyper-V et WSL2, émulation et conteneurs.
- [Ressources, disques virtuels et VMware Tools](virtualisation/03-ressources-disques-et-vmware-tools.md) — vCPU, RAM, fichiers `.vmx` et `.vmdk`, provisionnement, Tools, performance.
- [Le réseau virtuel de VMware Workstation](virtualisation/04-reseau-virtuel-vmware.md) — VMnet0/1/8, NAT, redirection de port, bridged, host-only, dépannage.
- [Sécurité, dépannage et laboratoires](virtualisation/05-securite-depannage-et-labo.md) — risques, instantanés et clones, pannes classiques, six exercices progressifs.
- [Fiche de révision et lexique](virtualisation/06-fiche-revision-et-lexique.md) — notions clés, chiffres, questions types, lexique français/anglais.
