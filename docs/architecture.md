# open-source-private-cloud – Architecture du lab

> Objectif : reproduire à petite échelle une pile d'infrastructure de cloud privé open source (Debian, Proxmox, Ceph, Ansible, GitLab CI, supervision), y porter d'anciens blueprints Nutanix Calm, et publier le tout dans un dépôt GitHub public comme démonstration.
>
> Version : 0.1 – 4 décembre 2026 – Akim Sissaoui

---

## 1. Périmètre

### MVP

Le MVP est **terminé** quand :

1. Debian 13 + Proxmox VE 9.x tourne sur le Threadripper, accessible en SSH et en web (`https://<ip>:8006`) depuis le Mac et le NUC.
2. Un cluster Proxmox **imbriqué** de 3 nœuds (`pve1`, `pve2`, `pve3`) est formé, avec **Ceph** opérationnel (3 MON, 3 OSD, état `HEALTH_OK`).
3. Un playbook Ansible, lancé depuis le NUC, gère le **cycle de vie** d'un cluster Linux sur ce cluster Proxmox : déploiement, ajout d'un nœud, retrait d'un nœud, décommissionnement.
4. Le dépôt GitHub public contient le code, ce document et un README avec le schéma et une démonstration (captures ou sortie de commandes).

**Hors MVP** (phases suivantes, voir § 8) : VLAN, routeur virtuel, WireGuard, GitLab CI, Prometheus/Grafana, SDN EVPN, k3s, OpenStack.

### Garde-fous

- Ne pas élargir le périmètre avant que le MVP soit fini.

---

## 2. Matériel et réseau existant

| Élément | Détail |
|---|---|
| Hôte du lab | AMD Threadripper, 16 cœurs, 128 Go RAM, 5 disques de 2 To, 2 cartes réseau. Actuellement sous Manjaro (à effacer). |
| Poste de contrôle | NUC (Ansible, Git) |
| Poste de travail | Mac M4 Max (navigateur, VS Code, Claude Code, SSH) |
| Réseau domestique | Deco X50 + switch 5 ports Gigabit non administrable. **Pas de VLAN, pas de routage avancé.** |

Conséquence : toute la segmentation (VLAN, routage) vit **à l'intérieur** de l'hôte. Le réseau domestique ne voit que des trames non étiquetées.

---

## 3. Vue d'ensemble

```mermaid
flowchart TB
    subgraph HOME["Réseau domestique (plat, sans VLAN)"]
        DECO["Deco X50 / Internet"]
        SW["Switch 5 ports GbE"]
        NUC["NUC – Ansible"]
        MAC["Mac M4 Max"]
        DECO --- SW
        SW --- NUC
        SW --- MAC
    end

    subgraph L0["Niveau 0 – Threadripper : Debian 13 + Proxmox VE"]
        VMBR0["vmbr0 (NIC1) – gestion de l'hôte"]
        VMBR2["vmbr2 – pont interne, sans carte physique\n10.10.10.0/24, NAT par l'hôte"]
        TANK[("ZFS miroir 'tank'\ndisques 1 + 2")]

        subgraph L1["Niveau 1 – cluster Proxmox imbriqué + Ceph"]
            PVE1["pve1\nOSD : disque 3"]
            PVE2["pve2\nOSD : disque 4"]
            PVE3["pve3\nOSD : disque 5"]
            subgraph L2["Niveau 2 – charges de travail"]
                CL["Cluster Linux de démo\n(géré par Ansible)"]
            end
        end
    end

    SW --- VMBR0
    VMBR2 --- PVE1
    VMBR2 --- PVE2
    VMBR2 --- PVE3
    PVE1 & PVE2 & PVE3 --- CL
    NUC -. "SSH (rebond via l'hôte) + API Proxmox" .-> VMBR0
```

Trois niveaux :

- **Niveau 0** : l'hôte physique (Debian + Proxmox), qui porte les VM du lab.
- **Niveau 1** : trois VM Proxmox formant un cluster avec Ceph. C'est l'équivalent d'un petit cloud privé hyperconvergé.
- **Niveau 2** : les VM de démonstration, créées et gérées par Ansible via l'API du cluster de niveau 1.

---

## 4. Niveau 0 – Hôte physique

### 4.1 Système

- **Debian 13 « Trixie »** installée en netinst, sans environnement de bureau (serveur SSH + utilitaires standard).
- **Proxmox VE 9.x** ajouté par-dessus, selon la procédure officielle « Install Proxmox VE on Debian 13 Trixie » du wiki Proxmox.
- Nom d'hôte : `pve0`.

### 4.2 Préparation (avant d'effacer Manjaro)

- [ ] Sauvegarder ce qui compte dans `/home` (dont `~/.ssh` et les dépôts Git non poussés).
- [ ] `lsblk -o NAME,SIZE,MODEL,SERIAL` : identifier les 5 disques et noter leurs identifiants `/dev/disk/by-id/…`.
- [ ] `smartctl -a` sur chaque disque : secteurs réalloués, secteurs en attente, heures de fonctionnement.
- [ ] `ip link` : noter le nom des deux cartes réseau.
- [ ] BIOS : activer **SVM** (virtualisation AMD) et **IOMMU**.
- [ ] Après installation : vérifier que la virtualisation imbriquée est active : `cat /sys/module/kvm_amd/parameters/nested` doit renvoyer `1`.

### 4.3 Disques

| Disque | Usage |
|---|---|
| Disques 1 + 2 | Petite partition système en RAID 1 (mdadm, ext4 ou LVM) pour Debian ; le reste en **miroir ZFS `tank`** pour les disques des VM de niveau 1. |
| Disque 3 | Attaché en brut à `pve1` (OSD Ceph) |
| Disque 4 | Attaché en brut à `pve2` (OSD Ceph) |
| Disque 5 | Attaché en brut à `pve3` (OSD Ceph) |

Attachement d'un disque brut à une VM : `qm set <vmid> -scsi1 /dev/disk/by-id/<id-du-disque>`.

> À confirmer : la machine a-t-elle aussi un SSD/NVMe système ? Si oui, Debian va dessus et les disques 1 + 2 servent entièrement au ZFS `tank`.

### 4.4 Réseau de l'hôte

| Pont | Carte physique | Rôle | Adressage |
|---|---|---|---|
| `vmbr0` | NIC1 | Gestion de l'hôte (SSH, web Proxmox) | IP fixe sur le réseau domestique (réservation DHCP dans le Deco) |
| `vmbr2` | aucune | Réseau interne du lab | `10.10.10.1/24` sur l'hôte, qui fait passerelle |

- Routage IP activé sur l'hôte (`net.ipv4.ip_forward=1`) et **NAT** de `10.10.10.0/24` vers `vmbr0`, pour que les VM du lab accèdent à Internet.
- NIC2 : réservée pour la phase 4 (patte WAN du routeur virtuel, `vmbr1`).

### 4.5 Accès depuis le NUC et le Mac

MVP : **rebond SSH** via l'hôte.

```ssh-config
Host pve0
    HostName <ip-de-pve0>
    User akim

Host 10.10.10.*
    ProxyJump pve0
    User akim
```

Ansible utilise automatiquement cette configuration. L'API de `pve1` est atteinte via un tunnel SSH, ou directement si une route statique est ajoutée sur le NUC (`10.10.10.0/24 via <ip-de-pve0>`).

---

## 5. Niveau 1 – Cluster Proxmox imbriqué + Ceph

### 5.1 VM `pve1` à `pve3`

| Paramètre | Valeur |
|---|---|
| CPU | 6 vCPU, type `host` (indispensable pour la virtualisation imbriquée) |
| RAM | 24 Go chacune (72 Go au total, il reste environ 50 Go pour l'hôte et le reste) |
| Disque système | 64 Go sur `tank` |
| Disque Ceph | disque physique brut (disques 3, 4, 5) |
| Réseau | une carte sur `vmbr2` |
| Adresses | `pve1` 10.10.10.11, `pve2` 10.10.10.12, `pve3` 10.10.10.13 |
| Système | ISO Proxmox VE 9.x (installateur officiel) |

### 5.2 Cluster et Ceph

1. `pvecm create lab` sur `pve1`, puis `pvecm add 10.10.10.11` sur `pve2` et `pve3`.
2. `pveceph install` sur les trois nœuds.
3. `pveceph init --network 10.10.10.0/24` (MVP : réseaux public et cluster de Ceph confondus).
4. `pveceph mon create` et `pveceph mgr create` sur chaque nœud.
5. `pveceph osd create /dev/sdb` sur chaque nœud.
6. Pool RBD `vm-pool`, `size 3`, `min_size 2`, ajouté comme stockage Proxmox.
7. Vérification : `ceph -s` affiche `HEALTH_OK`, 3 OSD `up` et `in`.

### 5.3 Modèle de VM pour le niveau 2

- Image cloud Debian 13 (generic cloud, qcow2) importée sur `vm-pool`.
- cloud-init configuré (utilisateur, clé SSH publique du NUC).
- Convertie en modèle (`qm template`), par exemple VMID 9000.

---

## 6. Niveau 2 – Portage du blueprint Calm vers Ansible

### 6.1 Source

Dépôt d'origine : `Superkikim/ntnx-calm-linux-scalable-storage-cluster` (blueprint Calm, Bash). Le blueprint GPFS dépend d'une licence IBM Spectrum Scale : il n'est **pas** porté dans le MVP. On porte la version générique « cluster Linux de stockage évolutif ».

### 6.2 Correspondance des actions

| Action Calm | Playbook Ansible | Ce qu'il fait |
|---|---|---|
| Create | `deploy.yml` | Clone N VM depuis le modèle, configure le système de base et le cluster |
| Add one node | `scale_out.yml` | Ajoute une VM et l'intègre au cluster |
| Remove one node | `scale_in.yml` | Retire proprement la dernière VM du cluster, puis la supprime |
| Delete | `decommission.yml` | Retire tous les nœuds, supprime les VM et les volumes |

### 6.3 Rôles

| Rôle | Contenu (repris des scripts Calm) |
|---|---|
| `proxmox_vm` | Clonage depuis le modèle, cloud-init, disques supplémentaires, démarrage, attente du SSH. Collection Ansible `community.proxmox` (anciennement dans `community.general`, à vérifier selon la version installée). |
| `linux_base` | Nom d'hôte, accès SSH limité à un groupe par clé uniquement, root sans connexion SSH, sudo, pare-feu verrouillé, mise à jour des paquets |
| `cluster_storage` | Fichier hosts commun, `known_hosts` distribué, volumes LVM local et partagé, système de fichiers XFS, fichier de liste des nœuds |

### 6.4 Principes

- **Idempotence** : relancer un playbook ne change rien si l'état voulu est déjà atteint.
- **Inventaire dynamique** : plugin d'inventaire Proxmox, filtré par étiquette (`tag: democluster`).
- **Secrets** : jeton d'API Proxmox dédié (pas le compte root), stocké avec `ansible-vault`. Rien en clair dans le dépôt.
- Variables principales : `cluster_name`, `node_count`, `vm_cores`, `vm_memory`, `local_vg_gib`, `shared_vg_gib`.

---

## 7. Structure du dépôt

```text
open-source-private-cloud/
├── README.md                 # présentation, schéma, démonstration
├── ARCHITECTURE.md           # ce document
├── docs/
│   ├── 00-preparation.md     # sauvegarde, SMART, BIOS
│   ├── 01-host-debian-pve.md # installation Debian + Proxmox, réseau
│   ├── 02-nested-cluster.md  # pve1-3, cluster, Ceph
│   └── 03-demo.md            # captures et sorties de commandes
├── host/
│   └── interfaces.example    # /etc/network/interfaces de pve0
└── ansible/
    ├── ansible.cfg
    ├── inventory/
    │   └── proxmox.yml       # inventaire dynamique
    ├── group_vars/
    │   └── all/
    │       ├── main.yml
    │       └── vault.yml     # chiffré
    ├── roles/
    │   ├── proxmox_vm/
    │   ├── linux_base/
    │   └── cluster_storage/
    ├── deploy.yml
    ├── scale_out.yml
    ├── scale_in.yml
    └── decommission.yml
```

---

## 8. Phases suivantes (après le MVP)

| Phase | Contenu | Ce que ça démontre |
|---|---|---|
| 4 | VLAN internes (gestion, Ceph public, Ceph cluster, charges de travail) sur un `vmbr2` compatible VLAN ; routeur virtuel VyOS ou OPNsense (WAN sur NIC2/`vmbr1`) ; WireGuard pour l'accès distant | Segmentation réseau, routage, pare-feu |
| 5 | GitLab CE dans une VM ; pipeline CI qui vérifie et lance les playbooks | Infrastructure as Code avec GitLab CI |
| 6 | Prometheus + Grafana (exporters Proxmox, Ceph, nœuds) ; alertes | Supervision et observabilité |
| 7 | Proxmox SDN : zones VXLAN puis EVPN avec BGP (FRR) | Concepts d'un réseau Spine-Leaf |
| 8 | Sauvegarde (Proxmox Backup Server) et test de restauration | Stratégie de sauvegarde et de reprise |
| 9 | k3s dans des VM ; éventuellement OpenStack (Kolla-Ansible) | Conteneurs orchestrés, cloud IaaS |

---

## 9. Risques et points ouverts

| Sujet | Risque | Mesure |
|---|---|---|
| État des disques | Disques anciens ou fatigués sous Ceph | Lecture SMART avant de commencer ; remplacer si nécessaire |
| Disque système | Pas encore établi s'il existe un SSD système | À vérifier avant l'installation (§ 4.3) |
| Performances imbriquées | Les VM de niveau 2 sont plus lentes | Acceptable pour une démonstration |
| Consommation électrique | Threadripper gourmand, même au repos | Allumer uniquement pendant les sessions de lab |
| Dérive du périmètre | Tout vouloir faire d'un coup | Le MVP du § 1 fait foi |

---

## 10. Consignes pour Claude Code

- Travailler phase par phase, dans l'ordre du § 1 puis du § 8.
- **Demander confirmation avant toute action destructive** (effacement de disque, `wipefs`, suppression de VM, `pveceph osd destroy`).
- Toujours identifier les disques par `/dev/disk/by-id/`, jamais par `/dev/sdX`.
- Ne jamais écrire de secret dans le dépôt ; utiliser `ansible-vault`.
- Code Ansible idempotent, vérifié avec `ansible-lint` et lancé d'abord en `--check` quand c'est possible.
- Documenter chaque étape réalisée dans `docs/`, avec les commandes réellement exécutées.