# docker-volume-data-loss
# Project 3 – Data Loss in Docker (Volume Issue)

## Problem
Running a MySQL container without a volume causes all data to be lost when the container is stopped and removed.

## Bug Reproduction
Run MySQL without a volume:
```bash
docker run -d --name mysql-no-vol -e MYSQL_ROOT_PASSWORD=root mysql
```

Insert data:
```sql
CREATE DATABASE testdb;
USE testdb;
CREATE TABLE users (id INT, name VARCHAR(50));
INSERT INTO users VALUES (1, 'Hans');
```

Stop and remove the container:
```bash
docker stop mysql-no-vol
docker rm mysql-no-vol
```

Restart and check — testdb is gone. Data lost.

## Fix
Run MySQL with a named volume:
```bash
docker run -d --name mysql-with-vol \
  -e MYSQL_ROOT_PASSWORD=root \
  -v mydata:/var/lib/mysql \
  mysql
```

The `-v mydata:/var/lib/mysql` flag maps a Docker volume to where MySQL stores data. The volume persists on the host even after the container is removed.

## Result
After stopping and removing the container and restarting with the same volume, all data survived.

## What I Learned
- Containers are stateless by default — data inside them is temporary
- Docker volumes store data outside the container on the host machine
- Always use volumes for any container running a database
