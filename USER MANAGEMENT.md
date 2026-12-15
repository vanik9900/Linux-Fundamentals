USER MANAGEMENT

User management is a fundamental aspect of Linux system administration.  
EX : Imagine a new employee named John joins your company and is provided with a Linux based workstation to perform their tasks. As a system administrator, you need to create a user account for John and add them to the appropriate groups that grant access to necessary resources, such as project files or development tools. Additionally, there may be situations where john needs to execute commands with elevated privileges or as a different user to complete certain tasks.

**Execution as a user :** 

```
cat /etc/shadow

cat: /etc/shadow: Permission denied
```

The **/etc/shadow** file is a critical system file that stores encrypted password information for all user accounts. For security reasons, it is readable and writable only by the root user to prevent unauthorized access to sensitive authentication data.

To perform tasks that require elevated privileges, users can utilize the **sudo** command.   
The **sudo** command, short for “superuser do”, allows permitted users to execute commands with the security privileges of another user, typically the superuser or root.  
**Execution as root :** 

```
sudo cat /etc/shadow

root:<SNIP>:18395:0:99999:7:::
daemon:*:17737:0:99999:7:::
bin:*:17737:0:99999:7:::
```

Here is a list to understand user management : 

| Command  | Description |
| :---- | :---- |
| sudo  | Execute command as a different user. |
| su | The su utility requests appropriate user credentials via PAM and switches to that user ID. A shell is then executed. |
| useradd | Create a new user or update default new user information |
| userdel | Deletes a user account and related files. |
| usermod | Modifies a user account. |
| addgroup | Adds a group to the system. |
| delgroup | Removes a group from the system. |
| passwd | Changes user password. |

We can run a command as different user using : su –command “who” alex  
Using how user accounts, permissions, and authentication operate enable me to identify vulnerability, exploit misconfigurations, and assess the security posture of a system effectively.  
