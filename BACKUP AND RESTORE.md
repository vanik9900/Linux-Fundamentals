BACKUP AND RESTORE

Linux has tools for backing up and restoring data.  
These tools help ensure that our data is not only protected from loss or corruption, but also easily accessible when we need it.

When backing up data on an Ubuntu system, we have several options, including:

* Rsync  
* Deja Dup  
* Duplicity

Rsync is an open-source tool that allows for fast and  secure backups, whether locally or to a remote location.  
One of its key advantages is that it only transfers the portions of files that have changed, making it highly efficient when dealing with large amounts of data.  
Rsync is particularly useful for network transfers, such as syncing files between servers or creating incremental backups over the internet.

Duplicity is another powerful tool that builds on Rsync, but adds encryption features to protect the backups.  
It allows you to encrypt your backup copies, ensuring that sensitive data remain secure even if stored on remote-servers, FTP sites, or cloud services like Amazon s3.

Rsync is like a fast-moving transport that only carries what's new or changed, making it the ideal way to send updates to a remote vault.   
Duplicity is a high-security safe that not only stores the treasure but also locks it with a complex code, ensuring no one else can access it.   
Deja Dup is a simple, accessible safe that anyone can operate, while still offering the same level of protection.  
For users who prefer a simpler, more user-friendly option, Deja Dup offers a graphical interface that makes the backup process straightforward. Behind the scenes, it also uses Rsync, and like Duplicity, it supports encrypted backups. Deja Dup is ideal for users who want quick, easy access to backup and restore options without needing to dive into the command line. 

In order to install Rsync on Linux, we can use the apt package manager: 

syntax : **sudo apt install rsync \-y**

This will install Rsync latest version on the system.Once the installation complete we can begin using the tool to back up and restore data.  
To backup an entire directory using rsync, we can use the following command:

**Rsync-Backup a local Directory to our Backup-Server :**   
syntax : **rsync \-av /path/to/mydirectory user@backup\_server:/path/to/backup/directory**

This command will copy the entire directory **(/path/to/mydirectory/**) to a remote host (**backup\_server)**, to the  directory **/path/to/backup/directory**.   
The option **archive (-a)** is used to preserve the origin file attributes, such as permissions, timestamps, timestamps, etc., and using the **verbose(-v)** option provides a detailed output of the progress of the **rsync** operation.

We can also add additional options to customize the backup process, such as using compression and incremental backups. We can do this like the following:

syntax : rsync \-avz –backup –backup-dir=/path/to/backup/folder –delete /path/to/mydirectory user@backup\_server:/path/to/backup/directory

With this, we back up the mydirectory to the remote backup\_server, preserving the original file attributes, timestamps, and permissions, and enabling compression (-z) for faster transfers. The \--backup option creates incremental backups in the directory /path/to/backup/folder, and the \--delete option removes files from the remote host that are no longer present in the source directory. 

Now, if we want to restore our directory from our backup server to our local directory. We can use the following command :   
syntax : rsync \-av user@remote\_host:/path/to/backup/directory /path/to/mydirectory

**ENCRYPTED Rsync :**   
To ensure the security of our rsync file transfer between our local host and our backup server, we can combine the use of SSH and other security measures.  
By using SSH, we are able to encrypt our data as it is being transferred, making it much more difficult for any unauthorized individual to access it.  
Additionally, we can also use firewalls and other security protocols to ensure that our data is kept safe and secure during the transfer.  
By taking these steps, we can be confident that our data is protected and our file transfer is secure. Therefore we tell rsync to use ssh like the following:

**Secure Transfer of our Backup :** 

**rsync \-avz \-e ssh /path/to/mydirectory user@backup\_server:/path/to/backup/directory**

The data transfer between our local host and the backup server occurs over the encrypted SSH connection, which provides confidentiality and integrity protection for the data being transferred.

**Auto-Synchronization :** 

To enable auto-synchronization using rsync, we can use a combination of cron and rsync to automate the synchronization process.  
Scheduling the cron job to run at regular intervals ensures that the contents of the two systems are kept in sync.

Therefore we create a new script called RSYNC\_Backup.sh, which will trigger the rsync command to sync our local directory with the remote one. However, because we are using a script to perform SSH for the rsync connection, we need to configure key-based authentication. This is to bypass the need to input our password when connecting with SSH.

First, we generate a key pair for our user.

Syntax : ssh-keygen \-t rsa \-b 2048

Follow the prompts to specify the location (default is \~/.ssh/id\_rsa) and optionally provide a passphrase (leave it empty for no passphrase). Then, we need to copy our public key to the remote server. 

ssh-copy \-id user@backup\_server  
.  
Now, we can create our script to automate the rsync backup.

RSYNC\_Backup.sh

```
#!/bin/bash

rsync -avz -e ssh /path/to/mydirectory user@backup_server:/path/to/backup/directory
```

Then, in order to ensure that the script is able to execute properly, we must provide the necessary permissions. Additionally, it's also important to make sure that the script is owned by the correct user, as this will ensure that only the correct user has access to the script and that the script is not tampered with by any other user. 

Chmod \+x RSYNC\_Backup.sh

After that, we can create a crontab that tells cron to run the script every hour at the 0th minute. 

Syntax : Crontab \-e  
We can adjust the timing to suit our needs. To do so, the crontab need the following context:

AUTO-Sync-Crontab

```
0 * * * * /path/to/RSYNC_Backup.sh
```

With this setup, cron will be responsible for executing the script at the desired interval, ensuring that the rsync command is run and the contents of the local directory are synchronized with the remote host.

We encourage you to try out rsync using Pwnbox. Instead of syncing files with a remote server, you can use Pwnbox as both your source and destination, which makes testing simpler. To do this, create two directories on Pwnbox:

1. to\_backup (where your original data is stored) and another called  
2. synced\_backup (where the synchronized data will be copied)

You will then transfer the data from the to\_backup directory to the synced\_backup directory using rsync. To automate this process, set up a cron job that runs every minute to ensure continuous synchronization. Remember, because we are testing this locally, we can use the loopback IP address 127.0.0.1 as the address for the "remote" host.

