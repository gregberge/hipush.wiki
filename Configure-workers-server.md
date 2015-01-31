### Edit hosts

- Add the following entries in /etc/hosts:

```
127.0.0.1 workers.hipush.net
10.133.201.5 database.hipush.net
```

### Create deploy environment

- Create user using `adduser deploy`
- Add these entries using `visudo`:

```
deploy ALL=(ALL) NOPASSWD: ALL
```

- Create deploy directory and add permission:

```
mkdir -p /opt/hipush
chown deploy:deploy /opt/hipush
```

- Login as hipush (`su - hipush`) and authorize key

```
mkdir ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

### Install nodejs

```
curl -sL https://deb.nodesource.com/setup | sudo bash -
apt-get install nodejs build-essential
```

### Create send worker daemon

In /etc/init/hipush-send-worker.conf

```
description "Start hipush send worker."

env NODE_ENV=production
env HIPUSH_DATABASE_PASSWORD=xx
env HIPUSH_DATABASE_HOSTNAME=database.hipush.net
env HIPUSH_SPN_AUTH_TOKEN_SALT=xx
env HIPUSH_SPN_KEY_PASSWORD=xx
env HIPUSH_INTERNAL_AUTH_SECRET=xx
env AWS_ACCESS_KEY=xx
env AWS_SECRET=xx

# Start on boot/reboot
start on runlevel [2345]

# Stop on shutdown/reboot
stop on runlevel [016]

respawn

setuid deploy

limit nofile 1000000 1000000


# Enable core dumps:
limit core unlimited unlimited

script
  cd /opt/hipush/current
  ./bin/send-worker >> /var/log/hipush-send-worker.log 2>&1
end script
```

- create log file:

```
touch /var/log/hipush-send-worker.log
chown deploy:deploy /var/log/hipush-send-worker.log
```

### Create apn worker daemon

In /etc/init/hipush-apn-worker.conf

```
description "Start hipush apn worker."

env NODE_ENV=production
env HIPUSH_DATABASE_PASSWORD=xx
env HIPUSH_DATABASE_HOSTNAME=database.hipush.net
env HIPUSH_SPN_AUTH_TOKEN_SALT=xx
env HIPUSH_SPN_KEY_PASSWORD=xx
env HIPUSH_INTERNAL_AUTH_SECRET=xx
env AWS_ACCESS_KEY=xx
env AWS_SECRET=xx

# Start on boot/reboot
start on runlevel [2345]

# Stop on shutdown/reboot
stop on runlevel [016]

respawn

setuid deploy

limit nofile 1000000 1000000


# Enable core dumps:
limit core unlimited unlimited

script
  cd /opt/hipush/current
  ./bin/apn-worker >> /var/log/hipush-apn-worker.log 2>&1
end script
```

- create log file:

```
touch /var/log/hipush-apn-worker.log
chown deploy:deploy /var/log/hipush-apn-worker.log
```

### Install bunyan

```
npm i -g bunyan
```

### Add spn config

Put hipush.crt and hipush.key in `/etc/hipush/spn/`. Change chown to "deploy:deploy".