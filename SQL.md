# Kommandon
Kom ihåg att starta upp eller om servicen.

    sudo service mysql restart

## Skapa en ny user
    grant all privileges on *.* to 'username'@'localhost' identified by 'password';

## Databases
    show databases;
    create database name;

    create table test (id int unsigned auto_increment, primary key (id)) engine=innodb;
    alter table test add body varchar(255) not null;
    describe test;
