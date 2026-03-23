FROM ubuntu:20.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y mysql-server

RUN sed -i 's/bind-address.*/bind-address = 0.0.0.0/' /etc/mysql/mysql.conf.d/mysqld.cnf

ENV MYSQL_ROOT_PASSWORD=root
ENV MYSQL_DATABASE=laravel_db

EXPOSE 3306

CMD ["mysqld"]