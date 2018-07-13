## Getting Started

>> **NOTE:** Make sure your Docker Engine is `17.09.0+` to offer support to the **3.4 compose file format**.

Start by copying the `docker` folder and the `docker-compose.yml` file into your project.

### Docker Project Configuration

Modify the following files:

 * `./docker-compose.yml`
 * `./docker/config/nginx/sites/adminer.conf`
 * `./docker/config/nginx/sites/default.conf`
 * `./docker/config/workspace/box-name`
   
#### docker-compose.yml

For most of the projects, all the modification in the `docker-compose.yml` file will occur in this section:

```yml
x-variables:
  # Container names
  - &nginx blog_nginx
  - &php-fpm blog_php-fpm
  - &adminer blog_adminer
  - &postgres blog_postgres
  - &workspace blog_workspace
  - &php-worker blog_php-worker

  # Domain
  - &default-domain blog.vcap.me
  - &adminer-domain adminer.blog.vcap.me

  # Database
  - &db-name blog
  - &db-username blog
  - &db-password secret

  # Versions
  - &php-version PHP_VERSION=7.2
  - &node-version NODE_VERSION=9.11.2
  - &yarn-version YARN_VERSION=latest
  - &chrome-driver-version CHROME_DRIVER_VERSION=2.32
```

Replacing the word `blog` by the name of your project.

### adminer.conf

Change the line `server_name adminer.blog.vcap.me` replacing the word `blog` by the name of your project.

### default.conf

Change the line `server_name blog.vcap.me;` replacing the word blog by the name of your project.

### box-name

Change the line `Docker Blog` replacing by the name you want the **zsh** theme to refer to the workspace machine name.

Ex:

```bash
devsquad at Docker Blog in /var/www on git:master
```

### Docker Developer Configuration

Some of the configuration will vary according to the environment. Probably the most 

The `.env-example` file indicates the available variables that you can use to modify some of 
the default values used to create the containers.

These are the default configuration values:

```bash
HTTP_PORT=80
HTTPS_PORT=443
POSTGRES_PORT=5433
XDEBUG_PORT=9000
YOUR_IP_ADDRESS=172.16.0.100
```