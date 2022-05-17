## Setting Up Cassandra With Docker
Download latest cassandra docker image:

`docker pull cassandra`

You should see docker when you type `docker images`.

Create and start a new cassandra container (`cassandra-docker` is the name of the container):

`docker run -d --name cassandra-docker -p 9042:9042 cassandra`

Cassandra's IP will take on the host IP by default. You can locally test the connection using `nc`.

`nc -zv 127.0.0.1 9042`

If you're trying to connect from an external server, make sure that the port 9042 is open. You can achieve this using the Uncomplicated Firewall, `ufw`. If it is not enabled, enable it first. You can check the ports open to public using, `sudo ufw status`.

Open the desired port:

`sudo ufw allow 9042/tcp`

## Executing cqlsh or bash inside the Cassandra container
You can start a new bash inside the newly created container.

`docker exec -it cassandra-docker bash`

You should be able to have access to cqlsh in there. Type `cqlsh --version` and you should be able to see a version. To start cqlsh simply type `cqlsh`.

Or run cqlsh directly using:

`docker exec -it cassandra-docker cqlsh`

You may have to input the username and password, both `cassandra` by default:

`cqlsh -u cassandra -p cassandra`

## CQLSH

To list all keyspaces available, use `describe keyspaces`. 

Let's create a new keyspace:

`CREATE KEYSPACE IF NOT EXISTS shareblog WITH REPLICATION = { 'class' : 'SimpleStrategy', 'replication_factor' : '1' };`

Type `use shareblog` to use the newly created keyspace.

## How to set up `application.yml'
```yaml
spring:
  data:
    cassandra:
      keyspace-name: shareblog
      port: 9042
      contact-points: 127.0.0.1      # server IP
      local-datacenter: datacenter1  # datacenter1 by default, or check with 'select data_center from system.local;'
      username: cassandra
      password: Cassandra

      # use this to automatically create cassandra tables based on the entity classes 
      # (not to be used in production)
#      schema-action: CREATE_IF_NOT_EXISTS   
```

### References
* https://docs.spring.io/spring-boot/docs/current/reference/html/application-properties.html
* https://dzone.com/articles/getting-started-with-spring-data-cassandra



