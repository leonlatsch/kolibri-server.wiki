In order to setup your server you will need the following steps:

- Preparation
- Configuration (automatic or manual)

> Note: You will need a linux machine in order to use automatic configuration



#### Preparation

1. Install and update your system
2. Install git, [docker](https://www.docker.com/) and [docker-compose](https://docs.docker.com/compose/)
3. For the automatic configuration you will need these packages:
   - pwgen
   - apache2-untils (htpasswd)
   - [yq](https://mikefarah.github.io/yq/)
4. Clone the repository (If you use an old version you will have to checkout it's tag).
5. I recommend setting up a firewall



#### Configuration



**Automatic configuration (recommended):**

Use `configure.sh` to configure the backend.

It has two options: `reset` and `init` passed as parameters.

- `reset` just does a git reset on all the configuration files.
- `init` leads you through a setup process where you can configure the following things:
- - DB user
  - MQ user
  - MQ broker port
  - Proxy domain
  - Proxy email address (for Let's Encrypt)
  - Proxy dashboard users



**Manual configuration (not recommended):**

> Warning: Using manual configuration is highly prone to errors

There are several files in this repository that need to be edited in order to configure the backend manually.



What to configure where:

- DB user: `docker-compose.yml` `config/application.yml`
- MQ user: `assets/rabbitmq/rabbitmq.conf` `config/application.yml`
- MQ broker port: `assets/rabbitmq/rabbitmq.conf` `config/application.yml`
- Proxy domain name: `assets/traefik/dynamic-config.yml`
- Proxy email address (For Let's Encrypt): `assets/traefik/config.yml`
- Proxy dashboard users: `assets/traefik/users` (Use htpasswd)



#### Starting the backend

After finishing the configuration you can start the backend with `(sudo) docker-compose up -d`

**Tips:**

- When you first start the backend, start the database first (`docker-compose up -d database`) and wait for it to create the database. Then start the rest of the backend
- If the certificate requested by Let's Encrypt doesn't apply restart the proxy with `docker-compose restart proxy`
- On a linux system the file `assets/traefik/acme.json` has to have file mode `600`. Sometimes it changes this and causes errors. Try `chmod 600 assets/traefik/acme.json` if any errors related to this file happen. [Further information about this](https://docs.traefik.io/https/acme/#storage)



If your find any problems feel free to create an issue or submit a pull request.

