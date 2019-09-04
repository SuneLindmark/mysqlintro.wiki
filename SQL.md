# Kommandon
Kom ihåg att starta upp eller om servicen.

    sudo service mysql restart

## Skapa en ny user
    grant all privileges on *.* to 'username'@'localhost' identified by 'password';

## Databases & Tables
    create database name;

    show databases;
    +--------------------+
    | Database           |
    +--------------------+
    | information_schema |
    | mysql              |
    | performance_schema |
    | phpmyadmin         |
    | name               |
    | sys                |
    +--------------------+

    create table test (id int unsigned auto_increment, primary key (id)) engine=innodb;
    alter table test add body varchar(255) not null;
   
    describe test;
    +-------+------------------+------+-----+---------+----------------+
    | Field | Type             | Null | Key | Default | Extra          |
    +-------+------------------+------+-----+---------+----------------+
    | id    | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
    | body  | varchar(255)     | NO   |     | NULL    |                |
    +-------+------------------+------+-----+---------+----------------+

    insert into test (body) values ("message");
    select * from test;
    +----+--------+
    | id | body   |
    +----+--------+
    |  1 | Hejsan |
    +----+--------+
    eller
    select body from test;
    +--------+
    | body   |
    +--------+
    | Hejsan |
    +--------+
