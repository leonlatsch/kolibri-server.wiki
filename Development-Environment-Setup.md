You will need the following things to start developing :

- Java 8 SDK
- Maven
- IntelliJ IDEA
- Postman (optional)
- docker & docker-compose (optional)



In order to run the backend from the ide you need a **MySQL Database** and a **RabbitMQ** instance.

You can set these up manually or use the `docker-compose.yml` file.

Simply run `(sudo) docker-compose up -d database queue` to run both with docker.

Additionally your will have to change the configuration in `config/application.yml` to your development instances. E.g. `localhost`.