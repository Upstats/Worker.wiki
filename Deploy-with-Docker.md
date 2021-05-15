**1. Install Docker**

Follow the official [Docker Installation Guide](https://docs.docker.com/engine/install/ubuntu/)

**2. Install Docker-Compose**

The easiest way to install docker-compose is:

```

$ sudo pip install docker-compose

```

OR also you can check other official methods of installing docker-compose [here](https://docs.docker.com/compose/install/)

**3. Run Worker**

Setup configs (Download the sample config file)

```

$ mkdir worker && cd worker
wget https://raw.githubusercontent.com/Upstats/Utils/main/config.env
vim config.env

```

**4.Config**
* Create Database in [MongoDb](https://mongodb.com)
```
db - Get DB URL from MongoDB.com
```

* If you want to enable Email Subscription set `mail_service_enabled` to true.Replace with your SMTP Details for the Functioning.

```
"mail_service_enabled": false,
"smtp_host": "smtp.gmail.com",
"smtp_port": 465,
"smtp_user": "example@gmail.com",
"smtp_pass": "---password---",
```

* If you want to enable Telegram Bots Support, Set your Own Credentials.
```

tg_session - Telegram Session String
api_id - Telegram App API ID, get it from my.telegram.org
api_hash - Telegram App API Hash, get it from my.telegram.org

```

Download the yml file for docker-compose
```

$ wget https://raw.githubusercontent.com/Upstats/Utils/main/docker-compose.yml

```

Finally, start the worker

```

$ docker-compose up -d

```

The worker should be running now. Check logs with

```

$ docker-compose logs -f

```


__Q. How to Stop the Worker?__

To stop the running worker in Docker use this Stop Command

```

$ docker-compose stop

```

This will just stop the containers. Built images won’t be removed. So next time you can start with this command

```

$ docker-compose start

```

It won’t take time for building from scratch.

To delete the built image of Worker. Use this Down command

```

$ docker-compose down

```


You can stop and delete the built images also. So next time you have to do this to start the worker.

```

$ docker-compose up -d

```


__Q. How to Update the Worker?__

```

$ docker-compose up -d

```

Changes will be fetched from git repo. You can change repo url from docker-compose.yml file.

