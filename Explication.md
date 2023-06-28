# SafeSync

## Introduction

SafeSync est un outil de sauvegarde incrémentielle automatique utilisé pour synchroniser un dossier client avec un dossier de sauvegarde hébergé sur un serveur Linux exécutant une distribution basée sur Debian.

## Comment ça marche ?

Chaque jour, SafeSync synchronise un dossier local "ClientBackup" avec un dossier distant "DailyBackup" hébergé sur un serveur Linux à l'aide de rsync.

rsync est très efficace car il ne synchronise que les fichiers modifiés (et non pas tout le dossier à chaque fois), mais aussi parce qu'il préserve les liens symboliques dans le dossier synchronisé, ce qui permet d'économiser beaucoup d'espace.

Le contenu du dossier distant "DailyBackup" est ensuite transféré en toute sécurité vers le dossier de sauvegarde qui contient les versions quotidiennes du contenu de "DailyBackup". Chaque version est stockée dans un dossier spécifique portant le nom de la date à laquelle elle a été créée.

Le serveur de sauvegarde utilise la structure suivante :

![https://github.com/lukalafaye/SafeSync/blob/main/img/backup-structure.png](https://github.com/lukalafaye/SafeSync/blob/main/img/backup-structure.png)

Le dossier "ServerBackup" contient des dossiers "année", qui contiennent chacun 52 dossiers "semaine", lesquels contiennent également un certain nombre de dossiers "jour". Les dossiers "jour" sont créés quotidiennement en fonction de la commande "date".

Comme le dossier distant "DailyBackup" change chaque jour, une tâche systemd exécute un script bash qui crée des liens symboliques vers chaque fichier stocké dans le dossier du jour précédent, pointant vers le dossier du jour actuel nouvellement créé.

Après avoir configuré ces liens symboliques, le script bash copie le dossier "DailyBackup" dans le dossier du jour en cours en tenant compte des liens physiques des fichiers inchangés. Le script rend impossible le stockage de deux copies du même fichier côté serveur.

Les options "cp" utilisées dans le script bash sont : --remove-destination et -u.

Le processus précédent peut être illustré de la manière suivante :

![https://github.com/lukalafaye/SafeSync/blob/main/img/backup-process.png](https://github.com/lukalafaye/SafeSync/blob/main/img/backup-process.png)

## Outils utilisés côté serveur

- RSYNC : Utilitaire (open source) permettant de transférer et de synchroniser efficacement des fichiers entre des systèmes informatiques, en vérifiant la date et la taille des fichiers.
- SSH : Secure Socket Shell, un protocole réseau qui offre aux administrateurs un moyen sécurisé d'accéder à un ordinateur distant.
- SYSTEMD : Une suite logicielle qui fournit une gamme de composants système pour les systèmes d'exploitation Linux.
- LIENS PHYSIQUES : Un lien physique est simplement un nom supplémentaire pour un fichier existant sur Linux ou d'autres systèmes d'exploitation de type Unix : cp -al.

### Explication des liens physiques
Créons des liens physiques des fichiers du dossier "dbackup" pointant vers un autre dossier nommé "2"
```
cp --remove-destination -u dbackup/* backup/2/
```


Ici, le paramètre "--remove-destination" supprime chaque fichier de destination existant avant de tenter de copier les nouveaux fichiers, et le paramètre "-u" est utilisé pour copier les fichiers source uniquement s'ils sont plus récents que les fichiers de destination, ou s'ils manquent dans les fichiers de destination portant le même nom.

**Essayez-le vous-même** :

- Créez un dossier de test : mkdir Test
- Déplacez-vous dans ce dossier : cd Test/
- Créez un dossier de sauvegarde quotidienne : mkdir dbackup
- Créez un dossier de sauvegarde : mkdir backup
- Créez un dossier "jour 1" à l'intérieur du dossier de sauvegarde : mkdir backup/1
- Créez un dossier "jour 2" à l'intérieur du dossier de sauvegarde : mkdir backup/2
- Créez le fichier a.txt dans le dossier de sauvegarde quotidienne contenant "1" : echo 1 > dbackup/a.txt
- Créez le fichier b.txt dans le dossier de sauvegarde quotidienne contenant "2" : echo 2 > dbackup/b.txt
- Copiez le contenu de la sauvegarde quotidienne dans le dossier "jour 1" : cp dbackup/* backup/1/
- Créez tous les liens symboliques des éléments du dossier "jour 1" vers le dossier "jour 2" : cp -al backup/1/* backup/2/
- Affichez la structure complète du contenu : ls -alR

Sortie :
```
.:
total 16
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 .
drwxr-xr-x 28 luka luka 4096 12 mai 15:20 ..
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 backup
drwxrwxr-x 2 luka luka 4096 12 mai 15:21 dbackup

./backup:
total 16
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 .
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 ..
drwxrwxr-x 2 luka luka 4096 12 mai 15:21 1
drwxrwxr-x 2 luka luka 4096 12 mai 15:21 2

./backup/1:
total 16
drwxrwxr-x 2 luka luka 4096 12 mai 15:21 .
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 ..
-rw-rw-r-- 2 luka luka 2 12 mai 15:21 a.txt
-rw-rw-r-- 2 luka luka 2 12 mai 15:21 b.txt

./backup/2:
total 16
drwxrwxr-x 2 luka luka 4096 12 mai 15:21 .
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 ..
-rw-rw-r-- 2 luka luka 2 12 mai 15:21 a.txt
-rw-rw-r-- 2 luka luka 2 12 mai 15:21 b.txt

./dbackup:
total 16
drwxrwxr-x 2 luka luka 4096 12 mai 15:21 .
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 ..
-rw-rw-r-- 1 luka luka 2 12 mai 15:21 a.txt
-rw-rw-r-- 1 luka luka 2 12 mai 15:21 b.txt
```

Nous pouvons voir deux emplacements pour a.txt et b.txt à l'intérieur du dossier de sauvegarde.

- Mettez à jour a.txt dans le dossier de sauvegarde quotidienne : touch dbackup/a.txt => cp -u fonctionne avec les horodatages et ne compare pas les deux fichiers s'ils ont le même nom.
- Copiez le contenu mis à jour de la sauvegarde quotidienne (avec touch) dans le dossier "jour 2" : cp --remove-destination -u dbackup/* backup/2/
- Affichez à nouveau la structure complète du contenu : ls -alR

Sortie :

```
.:
total 16
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 .
drwxr-xr-x 28 luka luka 4096 12 mai 15:20 ..
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 backup
drwxrwxr-x 2 luka luka 4096 12 mai 15:21 dbackup

./backup:
total 16
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 .
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 ..
drwxrwxr-x 2 luka luka 4096 12 mai 15:21 1
drwxrwxr-x 2 luka luka 4096 12 mai 15:22 2

./backup/1:
total 16
drwxrwxr-x 2 luka luka 4096 12 mai 15:21 .
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 ..
-rw-rw-r-- 1 luka luka 2 12 mai 15:21 a.txt
-rw-rw-r-- 2 luka luka 2 12 mai 15:21 b.txt

./backup/2:
total 16
drwxrwxr-x 2 luka luka 4096 12 mai 15:22 .
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 ..
-rw-rw-r-- 1 luka luka 2 12 mai 15:22 a.txt
-rw-rw-r-- 2 luka luka 2 12 mai 15:21 b.txt

./dbackup:
total 16
drwxrwxr-x 2 luka luka 4096 12 mai 15:21 .
drwxrwxr-x 4 luka luka 4096 12 mai 15:21 ..
-rw-rw-r-- 1 luka luka 2 12 mai 15:22 a.txt
-rw-rw-r-- 1 luka luka 2 12 mai 15:21 b.txt
```

Nous pouvons voir que les fichiers a.txt et b.txt dans le dossier "jour 2" ont été mis à jour avec les versions les plus récentes du dossier de sauvegarde quotidienne.

Cela montre comment les liens physiques sont utilisés pour économiser de l'espace et éviter de stocker plusieurs copies des mêmes fichiers, tout en maintenant un processus de sauvegarde efficace avec SafeSync.