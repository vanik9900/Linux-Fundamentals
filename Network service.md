NETWORK SERVICE

When we are working with linux, managing various network services is essential.  
Network services are designed to perform specific tasks, many of which enable remote operations.

**NFS ( Network File System) :**   
Network file system (NFS) is a network protocol that allows us to store and manage files on remote systems as if they were stored on the local system.  
Ex : administrators use NFS to store and manage files centrally to enable easy collaboration and management of data.   
For Linux, there are several NFS servers, including NFS-UTILS (ubuntu), NFS-Ganesha(Solaris), and OpenNFS(Redhat Linux).

It can also be used to share and manage resources efficiently, e.g.,to replicate file systems between servers.  
It also offers features such as access controls, real-time file transfer, and support for multiple users accessing data simultaneously.

We can use this service just like FTP in case there is no FTP client installed on the target systems, or NFS is running instead of FTP.

We can install NFS on Linux with the following command.

syntax : sudo apt install nsf-kernel-server \-y

To check if the server is running, we can use the following command:

Syntax : Systemctl status nfs-kernel-server

We can configure NFS via the configuration file **/etc/exports** . This file specifies which directories should be shared and access rights for users and systems.  
It is also possible to configure settings such as the transfer speed and the use of encryption.  
NFS access rights determine which users and systems can access the shared directories and what actions they can perform.  
Here are some important access rights that can be configured in NFS : 

| Permissions  | Description |
| :---- | :---- |
| rw | Gives users and systems read and write permissions to the shared directory |
| ro | Gives users and systems read-only to the shared directory. |
| no\_root\_squash | Prevents the root user on the client from being restricted to the rights of a normal user. |
| root\_squash | Restricts the rights of the root user on the client from being restricted to the rights of a normal user. |
| sync | Synchronizes the transfer of data to ensure that changes are only transferred after they have been saved on the file system. |
| async | Transfers data asynchronously, which makes the transfer faster, but may cause inconsistencies in the file system if changes have not been fully committed . |

EX : we can create a new folder and share it temporarily in NFS. we would do this as follows:  
mkdir nfs\_sharing  
echo ‘/home/kali/nfs\_sharing hostname(rw,sync,no\_root\_squash)’ \>\> /etc/exports  
cat /etc/exports \| grep \-v “\#”

If we have created an NFS share and want to work with it on the target system, we have to mount it first. We can do this with the following command.

**Mount NFS Share :**   
mkdir \~/target\_nfs  
mount 10.129.12.17:/home/john/dev\_scripts \~/target\_nfs  
tree \~/target\_nfs

So we have mounted the NFS share(dev\_scripts) from our target (10.129.12.17) locally to our system in the mount point target\_nfs over the network and can view the contents just as if we were on the target system.

**WEB SERVER :**   
A web server is software that delivers data, documents, applications, and various functions over the internet.  
It utilizes the Hypertext transfer protocol(HTTP) to transmit data to clients such as web browsers and to receive requests from these clients.

For penetration testers, web servers offer various utilities. They can be employed to facilitate file transfers, enabling testers to log in and interact with target systems through HTTP or HTTPS ports.  
Additionally, web servers can be leveraged to conduct phishing attacks by hosting replicas of target pages, thereby attempting to capture user credentials.  
Beyond these applications, web servers provide numerous other opportunities for testing and exploiting vulnerabilities within a network.

Let’s learn through Apache web server:  
Apache web server has a variety of features that allow us to host a secure and efficient web application. Moreover, we can also configure logging to get information about the traffic on our server, which helps us analyze attacks. We can install Apache using the following command : 

**INSTALL APACHE WEB SERVER :**   
syntax : sudo apt install apache2 \-y 

For Apache2, to specify which folders can be accessed, we can edit the file /etc/apache2/apache2.conf with a text editor. This file contains the global settings. We can change the setting to specify which directory can be accessed and what action can be accessed and what actions can be performed on those directories.

**APACHE CONFIGURATION :**   
\<Directory /var/www/html\>  
	Options Indexes FollowSymLinks  
	AllowOverride All  
	Require all granted  
\</directory\>

This section specifies that the default **/var/www/html** folder is accessible, that users can use the Indexes and **FollowSynLinks** options, that changes to files in this directory can be overridden  with **AllowOverride All**, and that **Require all granted** grants all users access to this directory.

Ex : if we want to transfer files to one of our target systems using a web server, we can put the appropriate files in the /**var/www/html** folder and use **wget** or **curl** or other applications to download these files on the target system.

It is also possible to customize individual settings at the directory level by using the **.htaccess** file, which we can create in the directory in question.  
This file allows us to configure certain directory-level settings, such as access controls, without having to customize the Apache configuration file.  
We can also add modules to get features like mod\_rewrite, mod\_security, and mod\_ssl that help us improve the security of our web application.

Python Web Server is a simple, fast alternative to Apache and can be used to host a single folder with a single command to transfer files to another system.  
To install Python Web Server, we need to install Python3 on our system and then run the following command :   
**Install Python & Web Server :** 

syntax : sudo apt install python3 \-y  
syntax : python3 \-m http.server

When we run this command, our Python Web Server will be started on the TCP/8000 port, and we can access the folder we are currently in. We can also host another folder with the following command : 

syntax : python3 \-m http.server –directory /home/kali/target\_files

This will start a Python Web server on the TCP/8000 port, and we can access the   
/home/kali/target\_files folder from the browser, for example. When we access our Python web server, we can transfer files  to the other system by typing the link in our browser and downloading the files.  
We can also host our Python Web server on a port other than the default port:

syntax :  **python3 \-m http.server 443**

This will host our Python web server on port 443 instead of the default TCP/8000 port. We can access this web server by typing the link in our browser .

**VPN :** 

A virtual Private Network (VPN) functions like a secure, invisible tunnel that connects us to another network, allowing seamless and protected access as if we were physically present within it. This is achieved by establishing an encrypted tunnel between the client and the server, ensuring that all data transmitted through this connection remains confidential and safeguarded from unauthorized access.

Organizations primarily utilize VPNs to grant their employees secure access to the internal network without requiring them to be on-site. This flexibility enables employees to reach internal resources and application from any location, enhancing productivity and mobility.  
VPNs also serve to anonymize internet traffic and block external intrusions, further bolstering security.

For penetration testers, OpenVPN offers invaluable capabilities.  
It allows testers to securely connect to internal networks, especially when direct access is not feasible due to geographical constraints.  
The versatility of OpenVPN, with features such as encryption, tunneling, traffic shaping, network routing, and adaptability to dynamic network environments, makes it an essential tool in the arsenal of both network administrators and security professionals.

We can install the server and client with the following command .   
syntax : **sudo apt install openvpn \-y**  
   
OpenVPN can be customized and configured by editing the configuration file **/etc/openvpn/server.conf** .  
This file contains the settings for the OpenVPN server, we can change the setting to configure certain features such as encryption, tunneling, traffic shaping, etc.

If we want to connect to an openVPN server, we can use the **.ovpn** file we received from the server and save it on our system. We can do this with the following command on the command line :   
syntax : **sudo openvpn –config internal.ovpn**  
After that connection is established, we can communicate with the internal hosts on the internal network.  
