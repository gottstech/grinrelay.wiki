RECENT CHANGES:

* (22 Jul 2019) Creation for Grin Relay v1.0.x

### 1. Docker Installation
Grin Relay use RabbitMQ, so before install that, the Docker service is needed. Please refer to the good tutorials of digitalocean about Docker installation:
- [In Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)
- [In Debian 9]( https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-debian-9)

### 2. RabbitMQ

Grin Relay use the RabbitMQ Stomp, so we need install the RabbitMQ docker.

```Bash
$ docker pull rabbitmq:3.7.15-management

$ docker run -d --hostname change-to-your-server-name --name rabbitmq  -p 3418:3418 -p 3419:3419 -p 4369:4369 -p 8080:8080 -p 25672:25672 -e RABBITMQ_DEFAULT_USER=admin -e RABBITMQ_DEFAULT_PASS=admin -e RABBITMQ_LOGS=/var/log/rabbitmq/rabbitmq.log -e RABBITMQ_SASL_LOGS=/var/log/rabbitmq/rabbitmq_sasl.log  -e RABBITMQ_USE_LONGNAME=true rabbitmq:3.7.15-management
```

And login to your container to enable the `rabbitmq_stomp` plugin:
```Bash
$ docker exec -it rabbitmq /bin/bash

# rabbitmq-plugins enable rabbitmq_stomp
```

### 3. To Be Continued...
