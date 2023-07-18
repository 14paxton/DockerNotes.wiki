# Use Java 7, SDKMAN, and Tomcat to build and run Grails app in a Dockerfile
  <a href="https://gist.github.com/14paxton/c9fba71cd90ec3716974a48e386b3e1f"> Docker File for building Grails 2.0.3 app </a>

# Partial Code example for building Grails app and running in docker container
  https://github.com/14paxton/run_grails_in_docker_container

# MySQL
```shell
docker pull mysql
```

## Run Container
```shell
docker run --detach --name=jspmysql --env="MYSQL_ROOT_PASSWORD=jsppassword" --publish 6603:3306 mysql
```

###  Exposing MySQL Container to Host

> Expose the MySQL container to the outside world by mapping the container’s MySQL port to the host machine port using the publish flag. Now, we can connect to the MySQL container through port 6703. Notice, the IP address comes from docker machine. For my docker machine, it is 192.168.99.100.

```shell
 docker rm -f jspmysql
 docker run --detach --name=jspmysql --env="MYSQL_ROOT_PASSWORD=jsppassword" --publish 6703:3306 mysql
'''
