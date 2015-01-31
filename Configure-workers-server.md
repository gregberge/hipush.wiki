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