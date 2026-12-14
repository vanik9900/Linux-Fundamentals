Permission Management 

In Linux, permissions are like keys that control access to files and directories.These permissions are assigned to both users and groups, much like keys being distributed to specific individuals and teams within an organization.

Each users can belong to multiple groups, and being part of a group grants additional access rights, allowing users to perform specific actions on files and directories,

In essence, Linux permissions act like a set of rules or keys that dictate who can access or modify certain resources, ensuring security and proper collaboration across the system.

To execute files within the directory, a user needs execute permissions on the corresponding file.

The whole permission system on Linux system is based on the octal number system, and basically, there are three different types of permissions a file or directory can be assigned : 

* ( r ) \- Read  
* ( w ) \- Write  
* ( x ) \- Execute

The permission can be set for the owner, group, and others like presented in the next example with their corresponding permissions.

EX : 

```
ls -l /etc/passwd

- rwx rw- r--   1 root root 1641 May  4 23:42 /etc/passwd
- --- --- ---   |  |    |    |   |__________|
|  |   |   |    |  |    |    |        |_ Date
|  |   |   |    |  |    |    |__________ File Size
|  |   |   |    |  |    |_______________ Group
|  |   |   |    |  |____________________ User
|  |   |   |    |_______________________ Number of hard links
|  |   |   |_ Permission of others (read)
|  |   |_____ Permissions of the group (read, write)
|  |_________ Permissions of the owner (read, write, execute)
|____________ File type (- = File, d = Directory, l = Link, ... )


```

**Change Permissions :** 

We can modify permissions using the **chmod** command, permission group references ( u \-owner, g \- Group, o \- others, a \- All users), and either a \+ or \- to add or remove the designated permissions.

EX : let we create a file called shell and we want to change permission for it so this script is owned by that user, becomes executable by all the users.  
┌──(kali㉿kali)-\[\~/temp\]  
└─\$ ls \-l shell   
\-rw-rw-r-- 1 kali kali 0 Dec 14 14:16 shell  
                                                                                   
┌──(kali㉿kali)-\[\~/temp\]  
└─\$ chmod a+x shell && ls \-l shell   
\-rwxrwxr-x 1 kali kali 0 Dec 14 14:16 shell  
**Numeric Method :**   
The numeric method is in my experience, the best way to learn and practice permissions. It is based on the following syntax.

Syntax : chmod \#\#\# file \| directory  
Here char \# represents an access level. There are three access levels which we discussed before: user, group,and  others. To determine what each digit is, we use the following : 

* Start at 0  
* If the read permission should be set, add 4  
* If the write permission should be set, add 2  
* If the execute permission should be set, add 1

This is calculated on a per access level basis.   
EX : The permissions are represented as 650\. How did I arrive at those numbers?

* The user’s permission are : rw- or 4+2=6  
* The group’s permission are : 4+1 \= 5  
* The other’s permission are : — or 0

**Change Owner :**   
To change the owner and/or the group assignments of a file or directory, we can use the chown command.  
Syntax : chown \<user\>:\<group\> \<file/directory\>  
EX :   
┌──(kali㉿kali)-\[\~/temp\]  
└─\$ ls \-l  
total 0  
\-rw-r--r-- 1 kali kali 0 Dec 14 14:16 shell  
                                                                                   
┌──(kali㉿kali)-\[\~/temp\]  
└─\$ sudo chown root:root shell && ls \-l shell   
\[sudo\] password for kali:   
\-rw-r--r-- 1 root root 0 Dec 14 14:16 shell

Check this here in the first command we see file owner user  and group name is kali kali but after changing ownership then now it’s a root user and group file.

**SUID & SGID :** 

Linux allows us to configure special permissions on files through the Set User ID (SUID) and Set Group ID (SGID) bits. 

SUID and SGID are special Linux/Unix file permissions that change how executables run and how group ownership works in shared folders.

SUID makes an executable run with the file owner’s privileges, while SGID runs an executable with the file’s group privileges or forces new files in a directory to inherit the directory’s group.

SUID (4 ) : runs an executable file as the user who owns it, rather than the user running it.  
EX : we know that **usr/bin/passwd** runs as root so normal users can update their password in **/etc/shadow**.  
Shows an s in the owner's execute slot (e.g., \-rwsr-xr-x). 

SGID (2) :   
On files runs an executable as the group that owns it.  
On directories : New files and subdirectories created inside automatically inherit the directory’s group, making team folders easier to share.  
Shows an s in the group's execute slot (e.g., drwxrws--- or \-rwxr-sr-x). 

**STICKY BIT :** 

Sticky bits in linux are like locks on files within shared spaces.When set on directory, the sticky bit adds an extra layer of security , ensuring that only certain individuals can modify or delete files, even if others have access to the directory.

Imagine a communal workspace where many people can enter and use the same tools, but each person has their own drawer that only they (or the manager) can open. The sticky bit acts like a lock on these drawers, preventing anyone else from tampering with the contents. In a shared directory, this means only the file's owner, the directory's owner, or the root user (the system administrator) can delete or rename files. Other users can still access the directory but can’t modify files they don’t own. 

```
ls -l

drw-rw-r-t 3 cry0l1t3 cry0l1t3   4096 Jan 12 12:30 scripts
drw-rw-r-T 3 cry0l1t3 cry0l1t3   4096 Jan 12 12:32 reports
```

In this example, we see that both directories have the sticky bit set. However, the `reports` folder has an uppercase `T`, and the `scripts` folder has a lowercase `t`. 

If the sticky bit is capitalized (`T`), then this means that all other users do not have `execute` (`x`) permissions and, therefore, cannot see the contents of the folder nor run any programs from it. The lowercase sticky bit (`t`) is the sticky bit where the `execute` (`x`) permissions have been set.   
