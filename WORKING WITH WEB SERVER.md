WORKING WITH WEB SERVER

Another crucial element in web development is the communication between browsers and web servers.  
We can set up a web server on linux using some popular options including Nginx, IIS, and Apache. 

Apache is the engine that powers our website, ensuring smooth communication between your website and visitors.

We can also think of Apache like the foundation and framework of a house.Just like we can add different rooms or customize features in a house, Apache can be extended with modules, each designed for a specific purpose, whether it’s securing communication, rerouting traffic, or dynamic shaping content like an interior designer rearranging rooms to fit your needs.

We can download apache through this command :   
syntax  : sudo apt install apache2 \-y  
This will download apache.

Now, we can start  the server using the **apche2ctl, systemctl or service** command.  
There also exists an apache2 binary, but it’s generally not used to directly to start the server.  
For stating apache2 server : 

**sudo systemctl start apache2**

After apache has been started, we navigate using our browser to the default page([http\://localhost](http://localhost)). By default, Apache will serve on HTTP port 80, and your browser will default to this port as well whenever you enter an HTTP  URI.

If we want to change the port we can edit the /etc/apache2/ports.conf file.  
Here we set the port to 8080:

```
GNU nano 2.9.3                                             /etc/apache2/ports.conf                                     

# If you just change the port or add more ports here, you will likely also
# have to change the VirtualHost statement in
# /etc/apache2/sites-enabled/000-default.conf

Listen 8080

<IfModule ssl_module>
Listen 443
</IfModule>

<IfModule mod_gnutls.c>
Listen 443
</IfModule>
```

We can now start Apache and open [http\://localhost:8080](http://localhost:8080).

**CURL :**   
cURL is a tool that allows us to transfer files from the shell over protocols like HTTP, HTTPS, FTP, SFTP, or SCP, and in general, gives us the possibility to control and test websites remotely via command line.  
cURL is already installed on most Linux systems.

We can simply use curl command like this : 

```
curl http://localhost

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
  <!--
    Modified from the Debian original for Ubuntu
    Last updated: 2016-11-16
    See: https://launchpad.net/bugs/1288690
  -->
  <head>

    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
    <title>Apache2 Ubuntu Default Page: It works</title>
    <style type="text/css" media="screen">
```

In the title tag, we can see that it is the same text as from our browser. This allows us to inspect the source code of the website and get information from it.  
More Specifically, curl returns the website’s page source as STDOUT.

**WGET :**   
An alternative to curl is the tool wget.  
Using this tool we can download files from FTP or HTTP servers directly from the terminal, and it serves as a solid download manager.  
The difference to curl is that the website content is downloaded and stored locally, as shown in the following example : 

```
 wget http://localhost

--2020-05-15 17:43:52--  http://localhost/
Resolving localhost (localhost)... 127.0.0.1
Connecting to localhost (localhost)|127.0.0.1|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 10918 (11K) [text/html]
Saving to: 'index.html'

index.html                 100%[=======================================>]  10,66K  --.-KB/s    in 0s      

2020-05-15 17:43:52 (33,0 MB/s) - ‘index.html’ saved [10918/10918]
```

**PYTHON3 :**   
 Another option that is often used when it comes to data transfer is the use of Python3 . In this case, the web server’s root directory is where the command is executed to start the server.  
For example, we are in a directory where WordPress is installed and contains a “readme.html” Now, let us start the Python 3 web server and see if we can access it using the browser.

```
python3 -m http.server

Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) 

```

