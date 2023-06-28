# Server configuration

## Installation of requirements

- Update and upgrade your apt package repository cache
```
$ sudo apt-get update
$ sudo apt-get upgrade
```

- Install rsync
```
$ sudo apt-get install rsync
```

- Install OpenSSH server package
```
$ sudo apt-get install openssh-server
```

The default behavior for OpenSSH server is that it starts automatically as soon as it is installed. Check if OpenSSH is running with: systemctl status ssh. If OpenSSH server is not running, you can run the following command to start it: systemctl start ssh.

Finally, update your apt package repository with apt-get udpdate.

## Server Setup

- Create a bash script used to handle the DailyBackup folder content
Run nano $HOME/safesync.sh or use another CLI text editor to create the file. Paste the following content and save with ctrl+x y enter.

```bash
#! /bin/bash
BACKUP=/home/user/BACKUP # You have to edit this path
DAILY_BACKUP=/home/user/DAILY_BACKUP # You have to edit this path

YEAR=$(date +"%Y")
NB_WEEKS=52
NB_DAYS=7

if [ ! -d ${BACKUP} ]; then
mkdir -p "$BACKUP"
fi

if [ ! -d ${DAILY_BACKUP} ]; then
mkdir -p "$DAILY_BACKUP"
fi

if [ ! -d ${BACKUP}/${YEAR} ]; then
  mkdir ${BACKUP}/${YEAR}
  cd ${BACKUP}/${YEAR}
  for numWeek in `seq -w 1 ${NB_WEEKS}`; do mkdir Week${numWeek}; cd Week${numWeek}; for numDay in `seq 1 ${NB_DAYS}`; do mkdir Day${numDay}; done; cd ..; done; mkdir Week53; cd Week53; mkdir Day1;
fi

if [ $(date --date "31 December ${YEAR}" +"%U") == 53 ]; then
  mkdir Day2
fi

yesterdayDate=`date +%Y/Week%V/Day%u -d "yesterday"`
currentDate=`date +%Y/Week%V/Day%u`
cp -al ${BACKUP}/${yesterdayDate}/ /${BACKUP}/${currentDate}/
cp --remove-destination -u ${DAILY_BACKUP}/${yesterdayDate}/* ${BACKUP}/${currentDate}`
```

Finally, change the script file permissions so that it can be executed later on by running: chmod u+x $HOME/safesync.sh

- Create the systemd timer and service files to execute the script every day at 3 AM:
Run sudo nano /etc/systemd/system/safesync.service to create the systemd service. Paste the following content and save with ctrl+x y enter. Make sure to change YOUR-USERNAME.

```
[Unit]
Description=SafeSync Daily Backup Service

[Service]
Type=simple
ExecStart=/bin/bash /home/YOUR-USERNAME/safesync.sh

[Install]
WantedBy=multi-user.target
```

Run sudo nano /etc/systemd/system/safesync.timer to create the systemd timer. Paste the following content and save with ctrl+x y enter.

```
[Unit]
Description=SafeSync Daily Backup Timer

[Timer]
OnCalendar=*-*-* 03:00:00
Unit=safesync.service

[Install]
WantedBy=multi-user.target
```

Finally, activate the timer on boot and start it with sudo systemctl enable safesync.timer && sudo systemctl start safesync.timer

- Create SSH folder and make sure that your home directory permissions are correctly setup
```
$ mkdir ~/.ssh
$ chmod 700 ~/.ssh
$ touch ~/.ssh/authorized_keys
$ chmod 600 ~/.ssh/authorized_keys
$ sudo chown $USER:$USER ~/ -R; sudo chmod o-rwx ~/ -R
$ reboot
```
