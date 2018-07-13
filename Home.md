- [Getting Started](#getting-started)
  - [Project Configuration](#docker-project-configuration)
    - [docker-compose.yml file](#docker-compose.yml)
    - [adminer.conf file](#adminer.conf)
    - [default.conf file](#default.conf)
    - [box-name file](#box-name)
  - [Developer Configuration](#docker-developer-configuration)
    - [.env file](#.env)
    - [.ssh folder](#.ssh)
    - [.aliases file](#.aliases)
    - [crontab file](#crontab)


<a id="getting-started"></a>
## Getting Started

>:boom: 
> Make sure your Docker Engine is `17.09.0+` to offer support to the **3.4 compose file format**.

Start by copying the `docker` folder and the `docker-compose.yml` file into your project.

```bash
cp -R docker /project/path
cp docker-compose.yml /project/path/docker-compose.yml
```

<a id="docker-project-configuration"></a>
### Project Configuration

Modify the following files:

 * `./docker-compose.yml`
 * `./docker/config/nginx/sites/adminer.conf`
 * `./docker/config/nginx/sites/default.conf`
 * `./docker/config/workspace/box-name`

<a id="docker-compose.yml"></a>
#### docker-compose.yml file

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

<a id="adminer.conf"></a>
### adminer.conf file

Change the line `server_name adminer.blog.vcap.me` replacing the word `blog` by the name of your project.

<a id="default.conf"></a>
### default.conf file

Change the line `server_name blog.vcap.me;` replacing the word `blog` by the name of your project.

<a id="box-name"></a>
### box-name file

Change the line `Docker Blog` replacing by the name you want the **zsh** theme to refer to the workspace machine name.

Ex:

```bash
devsquad at Docker Blog in /var/www on git:master
```

<a id="docker-developer-configuration"></a>
## Developer Configuration

Some of the configuration will vary according to the environment and are absolutely **optional**.

Modification will target following folders/files:

* `./.env`
* `./docker/data/.ssh`
* `./docker/config/workspace/.aliases`
* `./docker/config/workspace/crontab`

<a id=".env"></a>
### .env file

The `.env` file indicates the environment variables that you can use to modify some of 
the default values used to create the containers. See the `.env.example`.

These are the default configuration values:

```bash
HTTP_PORT=80
HTTPS_PORT=443
POSTGRES_PORT=5433
XDEBUG_PORT=9000
YOUR_IP_ADDRESS=172.16.0.100
```
 
> :bulb: 
> Consider creating a `IP Alias` for your network interface. This way, you **won't** need to change you configuration 
> on different networks (ie. when working from home). For mac users `sudo ifconfig en0 alias 172.16.0.100 255.255.255.0`.

<a id=".ssh"></a>
### .ssh folder

Place your own .ssh configuration into this folder (ie. `config`, `id_rsa`, and `id_rsa.pub`).

<a id=".aliases"></a>
### .aliases file

This file will create useful aliases to be used once logged into the container. See `.aliases.example` for
an example configuration.

<a id="crontab"></a>
### crontab file

This file can be used to setup cron jobs (ie. `php /var/www/artisan schedule:run`). 
