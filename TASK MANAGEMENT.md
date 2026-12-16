TASK MANAGEMENT

Task scheduling is a critical feature in linux systems that allows users and administrators to automate tasks by running them at specific times or regular intervals, eliminating the need for manual initiation.

This functionality manages a wide array of tasks such as automatic software updates, script execution, database maintenance, and backup automation.

Knowledge of how tasks are automated allows you to identify potential security risks, such as unauthorized cron jobs that execute harmful scripts or maintain persistent backdoors at scheduled intervals.

**systemd :** 

Systemd is a service used in linux systems to start processes and scripts at a specific time. With it , we can set up processes and scripts to run at a specific time or time interval and can also specify specific events and triggers that will trigger a specific task.  
To do this, we need to take some steps and precautions before our scripts or processes are automatically executed by the system.

1. Create a timer(schedules when your mytimer.service should run)  
2. Create a service (executes the commands or script)  
3. Activate the timer

**Create a Timer :**   
To create a timer for systems, we need to create a directory where the timer script will be stored.  
sudo mkdir /etc/systemd/system/mytimer.timer.d  
sudo vim /etc/systemd/system/mytimer.timer  
Here, the first command can create a dir in the system folder named mytimer.timer.d this .d inside a /etc/systemd/system/ is treated as drop-in directory.

Next, we need to create a script that configures the timer.   
The script must contain the following options : “Unit”, “Timer” and “Install”.  
The “Unit” option specifies a description for the timer.  
The “Timer” option specifies when to start the timer and when to activate it.  
Finally the “Install” option specifies where to install the timer.

Mytimer.timer : 

```
[Unit]
Description=My Timer

[Timer]
OnBootSec=3min
OnUnitActiveSec=1hour

[Install]
WantedBy=timers.target
```

Here it depends on how we want to use our script.  
EX : if we want to run our script only once after the system boot, we should use **OnBootSec** setting in Timer. However, if we want our script to run regularly, then we should use the OnUnitActiveSec to have the system run the script at regular intervals.

Next, we need to create our service : 

**CREATE A SERVICE :** 

**syntax : Sudo vim /etc/systemd/system/mytimer.timer.service**

Here we set a description and specify the full path to the script to run.  
The “multi-user.agent”  is the unit system that is activated when starting a normal multi-user mode.  
It defines the services that should be started on  a normal system startup.

```
[Unit]
Description=My Service

[Service]
ExecStart=/full/path/to/my/script.sh

[Install]
WantedBy=multi-user.target
```

After that, we have to let systems read the folders again to include the changes.

**RELOAD Systemd :** 

syntax : **sudo systemctl daemon-reload**

After that,we can use systemctl to start the service manually and enable the autostart

**START THE TIMER & SERVICE :**   
syntax : **sudo systemctl start mytimer.timer**  
	    **sudo systemctl enable mytimer.timer**  
This way, mytimer.service will be launched automatically according to the intervals(or delays) you set in mytimer.timer .

**CRON :** 

Cron is another tool that can be used in linux systems to schedule and automate processes.  
It allows users and administrators to execute tasks at a specific time or within specific intervals.  
For the above example, we can also use cron to automate the same tasks.  
We just create a script then tell the cron daemon to call it at a specific time.

To set up the cron daemon, we need to store the tasks in a file called crontab and then tell the daemon when to run the tasks.  
Then we can schedule and automate the task by configuring the cron daemon accordingly.   
The structure of the Cron consist of the following components: 

| Time Frame | Description |
| ----- | ----- |
| Minutes (0-59) | This specifies in which minute the task should be executed. |
| Hours (0-23) | This specifies in which hour the task should be executed. |
| Days of month (1-31) | This specifies on which day of the month the task should be executed. |
| Months (1-12) | This specifies in which month the task should be executed. |
| Days of the week (0-7) | This specifies on which day of the week the task should be executed. |

Each cron job is a single line in a crontab file consisting of five time fields followed by the command to execute: 

0  0  0  0  0   /path /to/command  
\|    \|   \|   \|   \|  
\|    \|   \|   \|   \|\_ \_ \_ \_ \_ \_  Day of the week (0-7, where both 0 and 7 are sunday)  
\|    \|   \|   \|\_ \_ \_ \_ \_ \_ \_ Month (1-12)  
\|    \|   \|\_ \_ \_ \_ \_ \_ \_  Day of the month (1-31)  
\|   \| \_ \_ \_ \_ \_ \_ \_ \_ \_ Hour (0-23)  
\| \_ \_ \_ \_ \_ \_ \_ \_ \_ \_  Minute (0-59)

**Special character and shortcut for cron :** 

* Asterisk (\*). Matches every possible value for that field (e.g., \* in the hour field means every hour).   
* Hyphen (-). Defines a range of values (e.g., 1-5 in the day-of-week field for Monday through Friday).   
* Slash (/). Sets step intervals (e.g., \*/10 in the minute field runs the job every 10 minutes) .  
* Comma (,). Specifies a list of values (e.g., 1,15,30 in the minute field).   
* Shortcut macros. Replace all five time fields with @reboot (runs once at startup), @hourly, @daily, @weekly, @monthly, or @yearly. 

**Common example :**   
30 2 \* \* \* /backup.sh   	means to run daily at 2:30 AM.  
0 \*/4 \* \* \* /sync.sh  	means to run daily every 4 hours on the hour.  
0 9 \* \* 1-5 /report.sh  	means to run at 9:00 AM Monday through Friday.   
@reboot /startup.sh 	means to run once whenever the system boots up. 

For Edit jobs :  run crontab \-e to open crontab file in text editor  
List jobs :  run crontab \-l to display all currently scheduled cron jobs.  
Remove all :  run crontab \-r to delete your entire crontab file.

## **Systemd vs. Cron**

Systemd and Cron are both tools that can be used in Linux systems to schedule and automate processes. The key difference between these two tools is how they are configured. With Systemd, you need to create a timer and services script that tells the operating system when to run the tasks. On the other hand, with Cron, you need to create a crontab file that tells the cron daemon when to run the tasks.

