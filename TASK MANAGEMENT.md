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
![][image1]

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

[image1]: <data:image/png;base64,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cIqafVOBQn2x4Nq1a9m///1v/UUD9UryGc94Rq/Zove97316v6c97WnZ1atXdXn/+c9/sq985StlgHnHO97h7ddG7aeCmnpN+c9//jP773//qz9zZv7e2qVLl7x92nz0ox/NbrnlFv3ZNPX7//73v+wb3/hG+QUGNevn7tNGzSyqfU9OTvTf2FM/6ssVL37xi/Xy173udd4+nXnBpSI+vJ2HvBcUym12FOCK+v0ymssyxPZer+oql7V8eSFUjlRm1X7hFeoIAU7qr9c+4ZjIAa6+jf2a1+0fAGCeegU4RYUUFSwk6k+CuNt3ocKUW5bR9/Nf5nWuRIUiFZbcfbpwyzLUnyXp+weCzZc/lBtuuKH871e+8pX6m6ru9t3Is0SGH0DyB74VFmphQ/9ehICFExasz3J5dckhxK+/YQbN3SYUrkz7vD74wSU0LrliLNyAVv8SgzM7aY/BeAHOHad8H2cMvHBml1HvtylL/7fXRwDA3PUOcMoXvvAF6w/lqr+tpmbP3O1iqM+tqRBkynzVq16lZ8/c7WKoWcK77rqrDEXq79eZ2bO+1Gfh1N99e8xjHqPLvP322zt/5q+J+iaqeQWt/njxfffd520TRXhlVpcHIZsUauztVHl5MHBfP7rlecGhNcDJ5fqK8mp1ScGlWu+MQcu4hOsR9qkFWjtUjhfgvP6oMXNnEDsFuGqZKkdtq+snwAFAUgYFOMOELXf5ELso0/x9ur4zZBL1/5Kgyuzz/xIR8vznP1+XqT4b6K6L5QekuPVT814L7sjc+g0AQAwC3EDzDnDts1nzCjJdXmuOoX1cAACYMwLcQPMOcO3mFeAAAEAXBLiBUg9wAAAgPQS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABgagS4gQhwAABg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>