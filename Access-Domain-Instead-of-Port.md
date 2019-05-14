This wiki will little bit explain how can you access your docker project via domain **example.test** instead of port **localhost:port**.

### 1. Install Docker Compose

You have to install docker on your machine, follow official steps by docker here: [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/). Docker supports for all desktop operating systems at the moment MacOS, Windows, and Linux.

### 2. Install Nginx

Then install Nginx to serve reverse proxy, and run it!. You can install it by following this tutorial: [Install Nginx MacOS, Windows, Linux](https://www.vasos-koupparis.com/nginx-getting-started-install/)

### 3. Active Local Hosts

Example if you want to have domain **example.test**. copy this at the end of file of `hosts file`:  
```
127.0.0.1    example.test
```  
Where can you find your hosts file? You can follow [this instruction](https://www.mgt-commerce.com/documentation/mgt-development-environment-usage-host-file)

### 4. Add Nginx Configuration

Create a new file calls `example.conf` at `/etc/nginx/conf.d/` directory. This is the configuration:  
```
server {
        listen 80;
        server_name example.test;

        location / {
                proxy_pass http://localhost:14002;
                proxy_set_header Host $host;
        }
}
```  
And then restart your nginx!

### 5. Edit Docker Configuration file

Open `docker-compose.yml` file, find this text:

```
        ports:
            - 80:80
            #- 443:443
        volumes:
            - ./public_html/:/var/www/html/
            - ./nginx/logs/:/var/log/nginx/
            - ./nginx/conf.d/:/etc/nginx/conf.d/
        links:
            - mysql
        # You can change this virtual host to something else which you prefer such as project.test etc...
        environment:
            VIRTUAL_HOST: localhost
```  

Replace it with this configuration:
```
        ports:
            - 14002:80
            #- 443:443
        volumes:
            - ./public_html/:/var/www/html/
            - ./nginx/logs/:/var/log/nginx/
            - ./nginx/conf.d/:/etc/nginx/conf.d/
        links:
            - mysql
        # You can change this virtual host to something else which you prefer such as project.test etc...
        environment:
            VIRTUAL_HOST: example.test
```

### 6. Edit Nginx Configuration file

Open `/nginx/conf.d/default.conf` file, find this text:

```
...
server_name localhost;
...
```  

Replace it with this configuration:
```
...
server_name example.test;
...
```

### ~~~The last, run Docker~~~