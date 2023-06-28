# Client configuration

## Installation of tools

### Debian based distributions

- Update and upgrade your apt package repository cache
```
$ sudo apt-get update
$ sudo apt-get upgrade
```

- Install rsync
```
$ sudo apt-get install rsync
```

- Install ssh
```
$ sudo apt-get install ssh

```

- Install Nautilus
```
$ sudo apt-get install nautilus
```

- Install Qt
```
$ sudo apt-get install build-essential qt5-default qt5-qmake
```

- Install Mousepad
```
$ sudo apt-get install mousepad
```

### Mac OS

- Install rsync
```
$ brew tap homebrew/dupes
$ brew install rsync
```

- Install ssh
```
$ brew install openssh
$ systemsetup -setremotelogin on
```

- Install Cyberduck
Head over to [https://cyberduck.io](https://web.archive.org/web/20201121043522/https://cyberduck.io/) and download the mac version. Run the installer and copy the cyberduck app in the Applications folder using Finder.

- Install Qt
```
brew install qt
```

## Setting up an SSH key (Mac OS and Debian based distributions)

Create the key: [Github Documentation](https://web.archive.org/web/20201121043522/https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

Upload the id_rsa.pub content in authorized_keys by replacing username and hostname in the following command:

```
$ sudo cat $HOME/.ssh/id_rsa.pub | ssh username@hostname 'cat - >> ~/.ssh/authorized_keys'
```

Connect to the server without password

```
$ ssh username@hostname
$ logout
```

## Install SafeSync client's software

1. Download the latest [release](https://web.archive.org/web/20201121043522/https://github.com/aeternesatiatus/SafeSync/releases) and extract.
2. Open up a terminal and create a new folder in Documents
3. Run qmake /path/to/src/safesync.pro
4. Edit the created Makefile and change the line CXXFLAGS = -m64 -pipe -O2 -Wall -W -D_REENTRANT -fPIC $(DEFINES) to CXXFLAGS = -std=c++11 -m64 -pipe -O2 -Wall -W -D_REENTRANT -fPIC $(DEFINES)
5. Run make
6. Run chmod +x safesync
7. Double click the safesyncexecutable to launch the app

## Configuration of SafeSync Software

When running the software, you will be asked to fill some data.

### Server

- Username and Hostname

The username and hostname you used to ssh the server when running.

```
ssh username@hostname
```

- DailyBackup Path and Backup Path
The paths you used in the bash script:

```
BACKUP=/home/user/BACKUP # You have to edit this path
DAILY_BACKUP=/home/user/DAILY_BACKUP # You have to edit this path
```

See [Server Configuration](https://github.com/lukalafaye/SafeSync/wiki/Server-configuration) for more details.

> Note that a '/' is required at the beginning and end of path.

### Client

- ClientBackup

Create the ClientBackup folder using your system file manager and open it after clicking the search icon.

- SSH Key

Open the SSH Key from /home/yourusername/.ssh/id_rsa(not the .pub file) after clicking the search icon.
You will need to show hidden folders / files in your file manager. Look it up or right click and find the option in the manager if you're lucky.
Save everything by clicking OK and you're good to go.

## Mac OS users only

- Configure Cyberduck

Open the application (Finder->Applications->Cyberduck) and create a new bookmark using the action menu. Use these options:
```
Select SFTP
Server: hostname
Username: same as entered on SafeSync
No password
SSH Private Key: Search /Users/yourusername/.ssh/id_rsa
Path: /path/to/ServerBackup/
```

Save your bookmark and you're finished configuring everything!