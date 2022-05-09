## Setting Up Cassandra With Docker
Download latest cassandra docker image:

`docker pull cassandra`

You should see docker when you type `docker images`.

Create and start a new cassandra container (`cassandra-docker` is the name of the container):

`docker run -d --name cassandra-docker -p 9842:9842 cassandra`

You can then start a new bash inside the newly created container.

`docker exec -it cassandra-docker bash`

You should be able to have access to cqlsh in there. Type `cqlsh --version` and you should be able to see a version. To start cqlsh simply type `cqlsh`.

Or run cqlsh directly using:

`docker exec -it cassandra-docker cqlsh`

You may have to input the username and password, both `cassandra` by default:

`cqlsh -u cassandra -p cassandra`

To list all keyspaces available, use `describe keyspaces`. 

Let's create a new keyspace:

`CREATE KEYSPACE IF NOT EXISTS shareblog WITH REPLICATION = { 'class' : 'SimpleStrategy', 'replication_factor' : '1' };`

Type `use shareblog` to use the newly created keyspace.

## How to set up `application.yml'
https://docs.spring.io/spring-boot/docs/current/reference/html/application-properties.html



