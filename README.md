---
title: "Proxmox - Gestion des machines virtuelles en CLI"
description: "Créer, configurer, sauvegarder, cloner et importer des machines virtuelles Proxmox en ligne de commande avec qm, vzdump et qemu-img."
show_toc: true
---

## 😎 Introduction

Dans cette ressource, tu vas apprendre à **gérer des machines virtuelles sous Proxmox en ligne de commande (CLI)**.  
L’administration des machines virtuelles en CLI permet aux administrateurs systèmes et DevOps d'**automatiser le déploiement et la gestion des infrastructures** sans dépendre de l’interface web de Proxmox.

![](images/proxmox-cli-introduction.png)

## 🎯 Objectifs

- ✅ Créer et gérer des machines virtuelles en ligne de commande
- ✅ Gérer les snapshots, les clones et les modèles pour optimiser le déploiement
- ✅ Réaliser une sauvegarde de VM
- ✅ Importer des VM
- ✅ Convertir des disques virtuels et les attacher aux machines virtuelles

## 👉 Prérequis

Pour mener à bien cette ressource, tu as besoin d'un **serveur Proxmox opérationnel**, ainsi que d'un **accès root via SSH**. Déploie ton hyperviseur dans ton environnement de lab.

## 📢 Introduction

Comme tu le sais sûrement, Proxmox VE offre plusieurs méthodes pour administrer tes machines virtuelles, conteneurs LXC, ton cluster, ton stockage...

La plus connue, l'interface web, permet un pilotage via un navigateur.

Mais nous pouvons aussi administrer ces éléments via la ligne de commande, ainsi que via une [API REST](https://pve.proxmox.com/wiki/Proxmox_VE_API).

Proxmox dispose de plusieurs outils d'administration en CLI (liste non exhaustive) :

- `qm` : pour gérer et interagir avec les machines virtuelles (cycle de vie : création, démarrage, snapshots, clone, import, affichage de la configuration...)
- `pct` : pour gérer des conteneurs LXC
- `vzdump` : pour sauvegarder les VM et les conteneurs LXC
- `pveum` (PVE User Manager) : outil pour gérer les utilisateurs et les groupes
- `pvesh` (PVE command line utility) : qui est l'interface CLI de l’API REST de Proxmox
- `pveam` (PVE Appliance Manager) : qui permet de gérer des images ISO et des templates
- `pveum` (PVE User Management) : permet de gérer les utilisateurs, les groupes et les permissions

Bien que l’interface graphique soit intuitive et utile pour les tâches courantes, l’administration via la CLI offre **plus de flexibilité et de rapidité** pour :

- Automatiser la gestion des machines virtuelles (déploiement en masse, scripting)
- Gérer tes nœuds Proxmox à distance via SSH sans nécessiter d’accès à une interface web
- Intervenir en cas de problème

Dans cette ressource, nous allons nous concentrer sur **la gestion des machines virtuelles KVM en CLI**.

---

## 🔧 Création et gestion des machines virtuelles en CLI

### pveum

✨ Pour administrer ton hyperviseur Proxmox via CLI c'est très simple, il suffit de s'y connecter en SSH :

```bash
ssh root@adresse-ip-du-proxmox
```

Si tu te connectes via le compte root, aucun problème de droits.

Par défaut, seul `root` peut administrer les VM car il dispose du rôle `Administrator`.

✨ On pourrait créer un utilisateur `admin-vm` disposant des droits nécessaires avec les commandes `pveum` :

```bash
root@pve1:~# pveum useradd admin-vm@pve -comment "Administrateur des VM"

root@pve1:~# pveum passwd admin-vm@pve
Enter new password: **************
Retype new password: **************

root@pve1:~# pveum aclmod / -user admin-vm@pve -role Administrator
```

✨ Et vérifier les permissions de cet utilisateur avec les commandes suivantes :

```bash
pveum user list
pveum acl list
```

✨ L'utilisateur `admin-vm` peut alors se connecter via l'interface graphique, en prenant soin d'utiliser le **royaume PVE** (et non PAM) :

![](images/connexion-royaume-pve.png)

Mais cet utilisateur est un utilisateur déclaré dans l'environnement Proxmox, il n'est pas déclaré comme un utilisateur de l'OS, et donc n'apparaît pas dans le fichier `/etc/passwd`.

De ce fait, on ne pourra pas se connecter en SSH à Proxmox avec cet utilisateur.

Pour la suite de la ressource, nous utiliserons l'utilisateur `root` pour administrer l'hyperviseur via la CLI, et même s'il s'agit d'une mauvaise pratique, cela va nous simplifier la vie.

[Lien vers la documentation de `pveum`](https://pve.proxmox.com/pve-docs/pveum.1.html)

### Création d’une VM

La commande **`qm create`** permet de **créer une machine virtuelle** avec des paramètres personnalisés.

✨ Dans cet exemple, nous créons une VM avec des spécifications de base :

```bash
root@pve1:~# qm create 900 --name vm-test --memory 2048 --net0 virtio,bridge=vmbr0 --cores 2 --sockets 1
```

- `900` → Identifiant unique de la VM.
- `--name vm-test` → Nom de la VM.
- `--memory 2048` → RAM allouée en Mo.
- `--net0 virtio,bridge=vmbr0` → Interface réseau en mode bridge.
- `--cores 2 --sockets 1` → 2 cœurs CPU avec un socket.

![](images/vm-creee-qm-create.png)

✨ La commande `qm list` permet de lister les VM déployées sur l'hyperviseur :

```bash
root@pve1:~# qm list
```

✨ Avec la commande `qm config [VMID]`, on affiche la configuration d'une VM :

```bash
root@pve1:~# qm config 900
boot: order=net0
cores: 2
memory: 2048
meta: creation-qemu=9.0.2,ctime=1740397271
name: vm-test
net0: virtio=BC:24:11:26:94:E8,bridge=vmbr0
smbios1: uuid=139c0d5a-e143-4faf-9455-02f3dc76b8fe
sockets: 1
vmgenid: aaf83c24-cfdf-40b4-9a41-cbf81f65d6c0
```

Cette commande affiche en réalité le contenu du fichier de configuration de la VM passée en paramètre, qui se trouve généralement dans `/etc/pve/qemu-server/ID.conf`, où le nom de fichier correspond à l'ID de la VM :

```bash
root@pve1:~# cat /etc/pve/qemu-server/900.conf
boot: order=net0
cores: 2
memory: 2048
meta: creation-qemu=9.0.2,ctime=1740397271
name: vm-test
net0: virtio=BC:24:11:26:94:E8,bridge=vmbr0
smbios1: uuid=139c0d5a-e143-4faf-9455-02f3dc76b8fe
sockets: 1
vmgenid: aaf83c24-cfdf-40b4-9a41-cbf81f65d6c0
```

La VM est bien créée, mais ne dispose pas d'image ISO pour l’installation du système.

### Ajout d'une image ISO

Lors de l'installation d'un nœud Proxmox par défaut, on se retrouve avec 2 espaces de stockage locaux : `local` et `local-lvm` ou `local-zfs` (selon si on choisit une installation basée sur `LVM` ou sur `ZFS`) :

![](images/stockages-locaux-proxmox.png)

✨ Ces stockages locaux sont déclarés dans le fichier `/etc/pve/storage.cfg` de chaque nœud Proxmox VE :

```bash
root@pve1:~# cat /etc/pve/storage.cfg
dir: local
        path /var/lib/vz
        content vztmpl,iso,backup

lvmthin: local-lvm
        thinpool data
        vgname pve
        content images,rootdir
```

On peut voir l'emplacement du stockage local qui prend en charge le type de fichier `iso` : `/var/lib/vz`.

✨ On peut alors obtenir la liste des ISO disponibles sur notre stockage local en listant le répertoire `/var/lib/vz/template/iso/` :

```bash
root@pve1:~# ls -l /var/lib/vz/template/iso/
total 29023260
-rw-r--r-- 1 root root  659554304 Feb 10  2024 debian-12.5.0-amd64-netinst.iso
```

Si tu ne disposes pas d'image ISO déjà téléchargée, une façon très simple consiste à télécharger une image `.iso` directement en CLI.

✨ Navigue jusqu'au stockage local qui héberge les images `.iso` et télécharge l'image avec `wget` :

```bash
root@pve1:~# cd  /var/lib/vz/template/iso
root@pve1:/var/lib/vz/template/iso# wget https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.5.0-amd64-netinst.iso
```

✨ Bien, maintenant que l'on dispose d'une image ISO de Debian, ajoutons cette image ISO dans le lecteur CD-ROM de notre VM :

```bash
root@pve1:~# qm set 900 --cdrom local:iso/debian-12.5.0-amd64-netinst.iso
```

![](images/iso-dans-lecteur-cdrom.png)

### Modifier une VM

La commande **`qm set`** permet de **modifier une VM existante**.

✨ On peut par exemple ajouter des ressources CPU et RAM :

```bash
root@pve1:~# qm set 900 --cores 4 --memory 4096
```

![](images/vm-cpu-ram-modifies.png)

✨ On peut aussi définir le BIOS et activer UEFI si nécessaire. Si l'on souhaite utiliser UEFI plutôt que BIOS, on va utiliser la commande :

```bash
root@pve1:~# qm set 900 --bios ovmf
```

Cette commande équivaut à la procédure en graphique :

![](images/bios-ovmf-uefi.png)

✨ Nous avons configuré notre VM pour utiliser UEFI, il est donc nécessaire de déclarer un disque EFI. Comme les disques EFI sont des disques spéciaux avec une taille fixe, il s'agit d'une syntaxe un peu spéciale qui passe la taille à 0, le reste se fait automatiquement :

```bash
root@pve1:~# qm set 900 --efidisk0 local-lvm:0
```

✨ On se retrouve alors avec un disque EFI sur le stockage indiqué :

![](images/disque-efi.png)

### Configuration des cartes réseaux

✨ Dans la commande suivante, on ajoute une deuxième interface réseau en bridge :

```bash
root@pve1:~# qm set 900 --net1 virtio,bridge=vmbr2
```

![](images/deuxieme-carte-reseau.png)

✨ On dispose aussi de la possibilité de modifier une carte réseau. Dans l'exemple, on passe notre carte réseau `net0` de `vmbr0` à `vmbr1` :

```bash
root@pve1:~# qm set 900 --net0 virtio,bridge=vmbr1
```

✨ Vérifions les cartes réseaux de la VM :

```bash
root@pve1:~# qm config 900 | grep virtio
net0: virtio=BC:24:11:65:E5:1C,bridge=vmbr1
net1: virtio=BC:24:11:62:12:BA,bridge=vmbr2
```

### Ajout de disques

Notre VM n'est pas encore prête à démarrer, il lui manque un disque système.

✨ Dans l'exemple, on dispose d'un stockage lvm-thin. On va alors ajouter à la `vm 900` une interface `scsi0` et créer un **disque de 20 Go** sur ce stockage :

```bash
root@pve1:~# qm set 900 --scsi0 local-lvm:20
```

![](images/disque-scsi0-20go.png)

✨ Vérifions les disques SCSI attachés à la VM :

```bash
root@pve1:~# qm config 900 | grep scsi
boot: order=ide2;scsi0
scsi0: local-lvm:vm-900-disk-1,size=20G
```

✨ ou les disques IDE :

```bash
root@pve1:~# qm config 900 | grep ide
boot: order=ide2;scsi0
ide2: local:iso/debian-12.5.0-amd64-netinst.iso,media=cdrom,size=629M
```

### Boot order

✨ Notre VM étant opérationnelle, nous allons maintenant indiquer l'ordre de démarrage afin de démarrer en priorité sur le CD-ROM contenant l'image ISO :

```bash
root@pve1:~# qm set 900 --boot order='ide2;scsi0'
```

![](images/ordre-de-boot.png)

### Agent qemu

✨ Il peut être sympa d'utiliser l'agent qemu dans notre VM :

```bash
root@pve1:~# qm set 900 --agent enabled=1
```

### Démarrage, arrêt et redémarrage d’une VM

✨ Parfait, nous sommes à présent prêts pour démarrer notre VM :

```bash
root@pve1:~# qm start 900
```

![](images/demarrage-vm-iso-debian.png)

C'est parfait, la VM démarre bien sur l'ISO de Debian installée dans le lecteur CD-ROM virtuel de la VM.

✨ Vérifions si la VM est en cours d’exécution :

```bash
root@pve1:~# qm status 900
status: running
```

✨ Arrêtons proprement la VM :

```bash
root@pve1:~# qm stop 900
```

✨ On peut aussi forcer l’arrêt d’une VM (équivalent d’un `poweroff`) avec la commande :

```bash
root@pve1:~# qm stop 900 --skiplock
```

✨ Ou la redémarrer lorsqu'elle est en fonctionnement :

```bash
root@pve1:~# qm reboot 900
```

✨ Pour supprimer une VM, il est nécessaire de l’arrêter préalablement :

```bash
root@pve1:~# qm stop 900
root@pve1:~# qm destroy 900
```

## 📷 Gestion des snapshots

Dans la section précédente nous avons configuré notre VM, puis nous l'avons démarrée, tout ça en CLI.

Pour avoir une machine prête à l'usage, il faut passer maintenant par l'installation de l'OS en graphique, comme d'habitude.  
Nous verrons dans une autre ressource que cette étape peut aussi être automatisée mais pour l'instant, **installe ton système via l'interface graphique**.

Bon, notre machine virtuelle étant prête, nous allons voir comment on peut réaliser des **snapshots**, et restaurer notre VM d'après un snapshot.

✨ Réalisons un snapshot de notre VM 900 :

```bash
root@pve1:~# qm snapshot 900 snapshot1 --description "Avant mise à jour"
```

![](images/snapshot-vm.png)

✨ Tu peux aussi créer un snapshot incluant la mémoire RAM avec l'option `--vmstate 1` :

```bash
root@pve1:~# qm snapshot 900 snapshot2 --description "RAM inclue" --vmstate 1
```

✨ Listons les snapshots créés :

```bash
root@pve1:~# qm listsnapshot 900
`-> snapshot1                   2025-02-24 16:18:19     Avant mise ▒ jour
 `-> snapshot2                  2025-02-24 16:22:14     RAM inclue
  `-> current                                           You are here!
```

✨ Pour revenir à un snapshot précédent, utilise la commande `qm rollback` :

```bash
root@pve1:~# qm rollback 900 snapshot1
```

✨ Et pour supprimer un snapshot, pour faire du ménage par exemple, utilise la commande `qm delsnapshot` :

```bash
root@pve1:~# qm delsnapshot 900 snapshot2
```

## 👬 Cloner une VM

Et maintenant, passons au clonage.

Les clones peuvent être de **deux types** :

- Les clones complets, qui sont une copie indépendante, où les VM clonées disposent de leur propre disque
- Les clones liés, qui dépendent du disque de la VM originale (le disque original est verrouillé, et on écrit désormais sur un delta de ce disque...)

✨ Pour créer un clone complet d’une VM :

```bash
root@pve1:~# qm clone 900 901 --name cloned-vm-test --full true
```

Il faut que la VM soit éteinte pour réaliser un clone.
{:.alert-warning}

Remarque que le clonage ne clone pas les snapshots s'il y en a.

✨ Et pour créer un clone lié :

```bash
root@pve1:~# qm clone 900 902 --name linked-vm-test --full false
Linked clone feature is not supported for 'local-lvm:vm-900-disk-0' (efidisk0)
```

Comme notre VM utilise UEFI avec un disque dédié EFI, le clone lié ne fonctionne pas dans notre cas.
{:.alert-warning}

## ⭐ Convertir une VM en modèle

Si tu veux **déployer rapidement plusieurs VM identiques**, il est recommandé de **convertir une VM en modèle**.

✨ Créer un modèle de VM :

```bash
root@pve1:~# qm template 901
```

Comme pour le clonage, tu dois éteindre la VM au préalable. De toute façon, ton terminal te l'indique clairement :

```bash
root@pve1:~# qm template 901
you can't convert a VM to template if VM is running
```

✨ Ensuite, il est très facile de créer une VM à partir du template :

```bash
root@pve1:~# qm clone 901 902 --name template-vm-test
```

Pour info, un modèle est une VM en lecture seule qui peut être clonée autant de fois que nécessaire.

✨ Si tu souhaites supprimer un template, c'est la même commande que pour supprimer une VM :

```bash
root@pve1:~# qm destroy 901
  Logical volume "base-901-disk-1" successfully removed.
  Logical volume "base-901-disk-0" successfully removed.
```

## 💾 Sauvegarde

`vzdump` est l’outil intégré à Proxmox permettant d'effectuer une sauvegarde complète d’une machine virtuelle.

Voici 3 liens renvoyant vers la documentation de `vzdump` :

- [https://pve.proxmox.com/pve-docs/vzdump.1.html](https://pve.proxmox.com/pve-docs/vzdump.1.html)
- [https://pve.proxmox.com/pve-docs-6/chapter-vzdump.html](https://pve.proxmox.com/pve-docs-6/chapter-vzdump.html)
- [https://pve.proxmox.com/wiki/Backup_and_Restore](https://pve.proxmox.com/wiki/Backup_and_Restore)

Plusieurs types de sauvegardes sont pris en charge :

- **Sauvegarde complète (`snapshot`)** : permet d’enregistrer l’état actuel de la VM (idéal pour les VMs actives).
- **Sauvegarde en mode `stop`** : éteint la VM avant la sauvegarde pour garantir une copie cohérente.
- **Sauvegarde en mode `suspend`** : met la VM en pause le temps de la sauvegarde, puis la redémarre.

Des options de compression sont aussi disponibles : **lzo**, **gzip** ou encore **zstd**.

Lorsque tu effectues une sauvegarde, il faut prévoir la destination où tu vas stocker ta sauvegarde. En effet, les stockages de type bloc ne prennent pas en charge les sauvegardes, seulement les stockages de type fichier.
{:.alert-info}

Le mieux est de se référer à la documentation pour plus d'informations :  
[https://pve.proxmox.com/pve-docs/pve-admin-guide.html#chapter_storage](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#chapter_storage)

✨ Nous allons créer une sauvegarde en mode snapshot sur notre VM 900 :

```bash
root@pve1:~# vzdump 900 --mode snapshot --storage local
```

- `900` → Identifiant de la machine virtuelle à sauvegarder
- `--mode snapshot` → Effectue une sauvegarde à chaud sans arrêter la VM
- `--storage local` → Sauvegarde stockée sur le disque local de Proxmox

Résultat :

![](images/sauvegarde-vzdump.png)

✨ Tu peux voir les sauvegardes disponibles sur ton hyperviseur en listant le contenu du répertoire `/var/lib/vz/dump`, car il s'agit de l'emplacement par défaut :

```bash
root@pve1:~# ls -lh /var/lib/vz/dump/
total 3.0G
-rw-r--r-- 1 root root 1.6K Feb 25 17:28 vzdump-qemu-900-2025_02_25-17_28_28.log
-rw-r--r-- 1 root root 3.0G Feb 25 17:28 vzdump-qemu-900-2025_02_25-17_28_28.vma
```

✨ Pour restaurer une VM d'après sa sauvegarde, rien de plus facile :

```bash
root@pve1:~# qmrestore /var/lib/vz/dump/vzdump-qemu-900-2025_02_25-17_28_28.vma 904
```

- `qmrestore` → Commande pour restaurer une VM depuis une sauvegarde
- `/var/lib/vz/dump/vzdump-qemu-900-2025_02_25-17_28_28.vma` → Chemin du fichier de sauvegarde
- `904` → ID de la nouvelle VM créée à partir de la sauvegarde

Pourquoi un nouvel ID ?

Car si j'essaie de restaurer sur l'ID d'origine et que la VM existe, j'aurai une erreur : `unable to restore VM 900 - VM 900 already exists on node pve1`

✨ Tu n'as plus qu'à démarrer cette nouvelle VM et vérifier son fonctionnement, elle doit être identique à la VM source :

```bash
root@pve1:~# qm start 904
```

## 🔄 Conversion de disque

Les disques des VM sous Proxmox peuvent être de plusieurs types :

- **QCOW2 (`.qcow2`)** → Format recommandé pour Proxmox
- **RAW (`.raw`)** → Format brut

Le format des disques va dépendre du type de stockage.  
Le stockage **local** est un stockage de type fichier, et prend en charge les 2 formats de disque (`.raw` et `.qcow2`).  
Le stockage local-lvm (de type bloc) en revanche, ne prend en charge que le format `.raw`.

Tu peux parcourir la documentation de Proxmox sur le sujet du stockage et des différentes possibilités afférentes aux types de stockage :  
[https://pve.proxmox.com/pve-docs/pve-admin-guide.html#chapter_storage](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#chapter_storage)

Parfois, il sera nécessaire de réaliser une **conversion de disque** entre ces différents formats.

C'est ce que nous allons faire en utilisant la commande `qemu-img convert`.

Nous aurons besoin d'une nouvelle machine virtuelle, que nous déploierons sur le stockage **local**.  
Pour que le déploiement et l'installation de notre nouvelle VM soient rapides et légers, nous utiliserons la distribution [Alpine Linux](https://www.alpinelinux.org/).

✨ Et comme nous savons à présent télécharger une image ISO, créer et configurer une VM en CLI, profitons-en pour mettre en pratique ce que l'on a appris jusqu'ici :

```bash
root@pve1:~# wget -O /var/lib/vz/template/iso/alpinelinux.iso https://dl-cdn.alpinelinux.org/alpine/v3.21/releases/x86_64/alpine-standard-3.21.3-x86_64.iso

root@pve1:~# qm create 905 --name alpine --memory 512 --net0 virtio,bridge=vmbr0 --cores 1 --sockets 1 --cdrom local:iso/alpinelinux.iso --bios seabios --scsi0 local:5 --boot order='ide2;scsi0' --agent enabled=1

root@pve1:~# qm start 905
```

Pour t'aider dans l'installation de ton système, tu peux suivre la documentation :  
[https://wiki.alpinelinux.org/wiki/Alpine_setup_scripts#setup-alpine](https://wiki.alpinelinux.org/wiki/Alpine_setup_scripts#setup-alpine)

✨ À la fin de l'installation, on peut éteindre la VM, retirer l'image ISO du CD-ROM, puis redémarrer :

```bash
root@pve1:~# qm stop 905

root@pve1:~# qm set 905 --ide2 none,media=cdrom

root@pve1:~# qm start 905
```

✨ Résultat après installation en graphique, une VM toute neuve déployée sur le stockage **local** :

![](images/vm-alpine-stockage-local.png)

✨ Affichons les informations sur la VM :

```bash
root@pve1:~# qm config 905
agent: enabled=1
bios: seabios
boot: order=ide2;scsi0
cores: 1
ide2: none,media=cdrom
memory: 512
meta: creation-qemu=9.0.2,ctime=1740473938
name: alpine
net0: virtio=BC:24:11:DE:5F:8F,bridge=vmbr0
scsi0: local:905/vm-905-disk-0.raw,size=5G
smbios1: uuid=18df21a9-836c-4865-85e7-597f27293c9a
sockets: 1
vmgenid: e9f030e6-e385-4ae3-bfff-e2316357e734
```

Le disque de la VM est de type `.raw`.

✨ Nous allons le convertir en disque `.qcow2` avec la commande `qemu-img convert` :

```bash
root@pve1:~# qemu-img convert -O qcow2 /var/lib/vz/images/905/vm-905-disk-0.raw  /var/lib/vz/images/905/vm-905-disk-0.qcow2
```

✨ Le processus de conversion crée en fait un autre disque au format `.qcow2` en plus du disque `.raw` :

```bash
root@pve1:~# ls -l /var/lib/vz/images/905/
total 548772
-rw-r--r-- 1 root root  208011264 Feb 25 10:19 vm-905-disk-0.qcow2
-rw-r----- 1 root root 5368709120 Feb 25 10:16 vm-905-disk-0.raw
```

✨ Maintenant, il faut éteindre la VM et attacher le disque au format `.qcow2` à la VM :

```bash
root@pve1:~# qm stop 905
root@pve1:~# qm set 905 --scsi0 local:905/vm-905-disk-0.qcow2
```

✨ Vérifions en démarrant la VM :

```bash
root@pve1:~# qm start 905
```

✨ Et supprimons l'ancien disque au format `.raw` :

```bash
root@pve1:~# rm /var/lib/vz/images/905/vm-905-disk-0.raw
```

Tu as la possibilité de modifier le type de disque pour les futures VM en modifiant directement le fichier de configuration du stockage, en rajoutant l'option `format qcow2` dans le bloc de stockage local :
{:.alert-info}

```bash
root@pve1:~# cat /etc/pve/storage.cfg
dir: local
        path /var/lib/vz
        content backup,vztmpl,images,iso
        shared 0
        format qcow2

lvmthin: local-lvm
        thinpool LVM-thin-SSD
        vgname pve
        content rootdir,images
```

Félicitations, tu as réussi à convertir un disque au format `.raw` en `.qcow2` avec `qemu-img convert` !

## ♻️ Importation et conversion de machines virtuelles

Les hyperviseurs comme **VMware Workstation, VMware ESXi, Hyper-V et VirtualBox** utilisent **des formats de disques propriétaires** pour stocker les machines virtuelles :

- **VMware** → utilise le format **VMDK** (`.vmdk`).
- **Hyper-V** → utilise le format **VHD/VHDX** (`.vhd`, `.vhdx`).
- **VirtualBox** → utilise le format **VDI** (`.vdi`).

Si tu veux déplacer une VM d'un hyperviseur vers un autre, **le format du disque ne sera pas reconnu** par l'hyperviseur de destination.

Il existe donc un problème de compatibilité qui empêche une migration d'un environnement à un autre.

La solution est d'utiliser un format d'export standardisé, le format **OVF (Open Virtualization Format)**.

### OVF (Open Virtualization Format)

OVF est un **format standardisé** permettant d’échanger des machines virtuelles entre hyperviseurs. Il stocke la configuration de la VM dans un format **XML lisible**.

Un fichier OVF peut contenir plusieurs fichiers :

- `.ovf` : Fichier XML décrivant la VM (configuration matérielle, réseau)
- `.vmdk` : Fichier de disque virtuel de la VM
- `.mf` : Fichier de manifeste contenant les checksums des fichiers
- `.cert` : (Optionnel) Certificat pour signer le package OVF

Comme le format `.ovf` a été créé par VMware, puis standardisé, il est normal de retrouver des fichiers de disque au format `.vmdk`...

---

### OVA (Open Virtualization Archive)

Une archive **OVA** est simplement un package OVF compressé.

Les fichiers `.ova` peuvent contenir une ou plusieurs machines virtuelles, et donc plusieurs fichiers `.ovf`, plusieurs fichiers de disques virtuels `.vmdk`...

Le format OVA est pratique pour stocker et distribuer une VM complète ou un ensemble de VM en un seul fichier compressé.

#### Étape 1 : Importer un fichier OVF/OVA dans Proxmox

Maintenant que l'on connaît les fichiers `.ova` et `.ovf`, on va pouvoir récupérer une machine Alpine au format `.ova`, pour l'importer dans notre hyperviseur Proxmox, et disposer d'une machine prête à l'emploi, sans devoir passer par la phase d'installation.

✨ Nous allons récupérer le fichier `.ova` depuis [ce lien](https://sourceforge.net/projects/virtualimages/files/AlpineLinux/), dans notre emplacement réservé aux images `.iso` :

```bash
root@pve1:~# wget -O /var/lib/vz/template/iso/alpine.ova \
https://sourceforge.net/projects/virtualimages/files/AlpineLinux/alpine-2.6.2.ova/download
```

Même si l'archive `.ova` n'apparaît pas sur ton stockage via l'interface graphique, le fichier est bien présent :

```bash
root@pve1:/var/lib/vz/template/iso# ls -l
total 29579088
-rw-r--r-- 1 root root  256901120 Feb 14 00:09 alpinelinux.iso
-rw-r--r-- 1 root root   51161600 Nov 17 23:15 alpine.ova
```

#### Étape 2 : Extraire le fichier OVA

✨ On va extraire les fichiers de l’OVA :

```bash
root@pve1:/var/lib/vz/template/iso# tar -xvf alpine.ova
alpine-2.6.2.ovf
alpine-2.6.2-disk1.vmdk
```

✨ Tu peux lister les fichiers extraits :

```bash
root@pve1:/var/lib/vz/template/iso# ls -l
total 29823424
-rw------- 1 root root   82252800 Aug 19  2013 alpine-2.6.2-disk1.vmdk
-rw------- 1 root root      12059 Aug 19  2013 alpine-2.6.2.ovf
-rw-r--r-- 1 root root   82266112 Aug 19  2013 alpine.ova
```

- `alpine-2.6.2.ovf` → Fichier de configuration
- `alpine-2.6.2-disk1.vmdk` → Fichier du disque virtuel

Nous n'aurons pas besoin du fichier de configuration. Le seul fichier qui nous intéresse est le fichier de disque.

#### Étape 3 : Conversion du disque VMDK en QCOW2

✨ Maintenant, nous allons convertir le disque au format `.qcow2` :

```bash
root@pve1:/var/lib/vz/template/iso# qemu-img convert -O qcow2 alpine-2.6.2-disk1.vmdk alpine-2.6.2-disk1.qcow2
```

✨ Puis on vérifie le fichier converti :

```bash
root@pve1:/var/lib/vz/template/iso# qemu-img info alpine-2.6.2-disk1.qcow2
image: alpine-2.6.2-disk1.qcow2
file format: qcow2
virtual size: 8 GiB (8589934592 bytes)
disk size: 211 MiB
cluster_size: 65536
Format specific information:
    compat: 1.1
    compression type: zlib
    lazy refcounts: false
    refcount bits: 16
    corrupt: false
    extended l2: false
Child node '/file':
    filename: alpine-2.6.2-disk1.qcow2
    protocol type: file
    file length: 211 MiB (220921856 bytes)
    disk size: 211 MiB
```

#### Étape 4 : Création d'une VM et y attacher le disque converti

✨ Crée une nouvelle VM (en CLI SVP 😉) :

```bash
root@pve1:~# qm create 906 --name import-alpine --memory 512 --net0 virtio,bridge=vmbr0 --cores 1 --sockets 1
```

✨ Pour être sûr que le disque virtuel reste au format `qcow2` lors de l'import sur l'espace de stockage, il faut s'assurer d'avoir la mention `format qcow2` dans le fichier de configuration `/etc/pve/storage.cfg` :

```bash
root@pve1:/var/lib/vz/template/iso# cat /etc/pve/storage.cfg
dir: local
        path /var/lib/vz
        content backup,vztmpl,images,iso
        shared 0
        format qcow2
```

✨ À présent, nous allons importer le disque converti.

```bash
root@pve1:/var/lib/vz/template/iso# qm importdisk 906 alpine-2.6.2-disk1.qcow2 local
importing disk 'alpine-2.6.2-disk1.qcow2' to VM 906 ...
Formatting '/var/lib/vz/images/906/vm-906-disk-0.qcow2', fmt=qcow2 cluster_size=65536 extended_l2=off preallocation=metadata compression_type=zlib size=8589934592 lazy_refcounts=off refcount_bits=16
transferred 0.0 B of 8.0 GiB (0.00%)
transferred 95.0 MiB of 8.0 GiB (1.16%)
transferred 212.2 MiB of 8.0 GiB (2.59%)
...
transferred 7.9 GiB of 8.0 GiB (98.54%)
transferred 8.0 GiB of 8.0 GiB (99.55%)
transferred 8.0 GiB of 8.0 GiB (100.00%)
transferred 8.0 GiB of 8.0 GiB (100.00%)
unused0: successfully imported disk 'local:906/vm-906-disk-0.qcow2'
```

✨ Le disque apparaît comme inutilisé :

![](images/disque-importe-inutilise.png)

✨ Donc nous allons attacher ce disque converti :

```bash
root@pve1:/var/lib/vz/template/iso# qm set 906 --scsi0 local:906/vm-906-disk-0.qcow2
```

✨ On indique l’ordre de boot :

```bash
root@pve1:/var/lib/vz/template/iso# qm set 906 --boot order=scsi0
```

✨ Et enfin, on démarre la VM :

```bash
root@pve1:/var/lib/vz/template/iso# qm start 906
```

La machine virtuelle est maintenant fonctionnelle.

## ☝️ Résumé des commandes utilisées

**Gestion des utilisateurs :**

- `pveum useradd <user>@<realm>` : Crée un nouvel utilisateur Proxmox
- `pveum passwd <user>@<realm>` : Change le mot de passe d’un utilisateur
- `pveum aclmod / -user <user>@<realm> -role <role>` : Attribue un rôle spécifique à un utilisateur sur un périmètre (`/` pour l'accès global)
- `pveum user list` : Affiche la liste des utilisateurs Proxmox
- `pveum acl list` : Affiche les permissions attribuées aux utilisateurs et groupes

**Gestion des machines virtuelles :**

- `qm create <vmid> --option valeur` : Crée une nouvelle VM avec un ID et des paramètres définis
- `qm list` : Liste toutes les VM existantes
- `qm config <vmid>` : Affiche la configuration d’une VM
- `qm set <vmid> --option valeur` : Modifie la configuration d’une VM
- `qm start <vmid>` : Démarre une VM
- `qm status <vmid>` : Affiche l’état actuel d’une VM (en cours d’exécution, arrêtée...)
- `qm stop <vmid>` : Arrête une VM
- `qm stop <vmid> --skiplock` : Force l'arrêt d'une VM (équivalent d'un `poweroff`)
- `qm reboot <vmid>` : Redémarre une VM qui est en fonctionnement
- `qm destroy <vmid>` : Supprime une VM et ses disques associés

**Gestion des snapshots :**

- `qm snapshot <vmid> <nom_snapshot>` : Crée un snapshot de la VM
- `qm listsnapshot <vmid>` : Liste tous les snapshots d’une VM
- `qm rollback <vmid> <nom_snapshot>` : Revient à un snapshot précédent
- `qm delsnapshot <vmid> <nom_snapshot>` : Supprime un snapshot

**Clonage et création de modèle :**

- `qm clone <vmid> <new-vmid> --name <nom>` : Clone une VM existante vers une nouvelle VM avec un ID différent
- `qm template <vmid>` : Convertit une VM en modèle pour créer d’autres VMs rapidement

**Sauvegarde et restauration :**

- `vzdump <vmid> --mode <mode> --storage <stockage>` : Sauvegarde une VM sous forme d’archive compressée
- `qm restore <new-vmid> <backup-file>` : Restaure une VM à partir d’une sauvegarde

**Gestion des disques et image :**

- `qemu-img convert -O <format> <source> <destination>` : Convertit un disque d’un format à un autre
- `qemu-img info <chemin_du_disque>` : Affiche les informations d’un fichier de disque virtuel
- `qm importdisk <vmid> <chemin_du_disque> <stockage>` : Importe un disque dans une VM

## 💪 Challenge

Tu es administrateur système et tu dois **importer une machine virtuelle à partir d’un fichier OVA** disponible [ici](https://drive.google.com/file/d/1fygT_K4CEiwqzyEw-A1gV-7x4yFRulq_/view?usp=sharing), puis **la démarrer sous Proxmox**.

**Et tout cela en CLI bien sûr !!!**

Une fois la VM déployée et opérationnelle, connecte-toi avec l’utilisateur `root` et le mot de passe `toor`. Un **message secret** s’affichera dans le terminal.

**ÉTAPES :**

1. Crée une VM avec les spécifications suivantes :
   1. name : `quest-alpine`
   2. memory : `512M`
   3. Une carte réseau `bridge`
   4. `1 vCPU` et `1 cœur`
   5. Aucun disque dur
   6. BIOS
2. Importe le fichier OVA sur Proxmox
3. Extrais les fichiers
4. Convertis le disque au format `.qcow2`
5. Attache-le à ta nouvelle VM
6. Définis l'ordre de boot pour démarrer sur le disque
7. Démarre la VM et accède au terminal
8. Connecte-toi avec `root/toor` et récupère le message secret affiché dans le terminal

### 🧐 Critères de réussite

- La VM importée démarre sous Proxmox et le message secret s'affiche dans le terminal après connexion avec `root/toor`.
