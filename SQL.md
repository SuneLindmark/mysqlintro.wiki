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

## Making a "Tweet"
    create table tweet (id int unsigned auto_increment, body varchar(140) not null, primary key(id)) engine=innodb;

    alter table tweet add created_at timestamp NULL, add updated_at timestamp NULL;
    +------------+------------------+------+-----+---------+----------------+
    | Field      | Type             | Null | Key | Default | Extra          |
    +------------+------------------+------+-----+---------+----------------+
    | id         | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
    | body       | varchar(140)     | NO   |     | NULL    |                |
    | created_at | timestamp        | YES  |     | NULL    |                |
    | updated_at | timestamp        | YES  |     | NULL    |                |
    +------------+------------------+------+-----+---------+----------------+

    alter table tweet add author varchar(100) not null;
    +------------+------------------+------+-----+---------+----------------+
    | Field      | Type             | Null | Key | Default | Extra          |
    +------------+------------------+------+-----+---------+----------------+
    | id         | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
    | body       | varchar(140)     | NO   |     | NULL    |                |
    | created_at | timestamp        | YES  |     | NULL    |                |
    | updated_at | timestamp        | YES  |     | NULL    |                |
    | author     | varchar(100)     | NO   |     | NULL    |                |
    +------------+------------------+------+-----+---------+----------------+

    create table users (id int unsigned auto_increment, name varchar(32) not null, primary key(id)) engine=innodb;
    alter table users add password varchar(255) not null, add email(255) not null unique;
    +----------+------------------+------+-----+---------+----------------+
    | Field    | Type             | Null | Key | Default | Extra          |
    +----------+------------------+------+-----+---------+----------------+
    | id       | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
    | name     | varchar(32)      | NO   |     | NULL    |                |
    | password | varchar(255)     | NO   |     | NULL    |                |
    | email    | varchar(255)     | NO   | UNI | NULL    |                |
    +----------+------------------+------+-----+---------+----------------+
    
