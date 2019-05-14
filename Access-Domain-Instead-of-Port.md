This wiki will little bit explain how can you access your docker project via domain **example.test** instead of port **localhost:port**.

### 1. Install Docker

You have to install docker on your machine, follow official steps by docker here: [https://docs.docker.com/install/](https://docs.docker.com/install/). Docker supports for all desktop operating systems at the moment MacOS, Windows, and Linux.

### 2. Install Nginx

Then install Nginx to serve reverse proxy, and run it!. You can install it by following this tutorial: [Install Nginx MacOS, Windows, Linux](https://www.vasos-koupparis.com/nginx-getting-started-install/)

### 3. Active Local Hosts

Example if you want to have domain **example.test**. copy this at the end of file of `hosts file`:  
```
127.0.0.1    example.test
```  
Where can you find your hosts file? You can follow [this instruction](https://www.mgt-commerce.com/documentation/mgt-development-environment-usage-host-file)