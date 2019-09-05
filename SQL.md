# Kommandon
Kom ihåg att starta upp eller om servicen.

    sudo service mysql restart

    
## Skapa en ny user
    grant all privileges on *.* to 'username'@'localhost' identified by 'password';


##
    create tablename (id int unsigned auto_increment, body varchar(x) not null, primary key(id)) engine=innodb;
    describe tablename
    alter table tablename
    select * from tablename
    insert into tablename
    use databasename
    show databasename
    create index
    update

##
    timestamp
    varchar(x)
    int(x)
    not null
    unsigned
    auto_increment
    primary
    unique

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
    | **name**               |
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

    insert into test (body) values ("Hejsan");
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
    
    insert into tweet (body, created_at, updated_at, author) values ("Hello world", now(), now(), "name");
    +----+-------------------------------------+---------------------+---------------------+---------------------------+
    | id | body                                | created_at          | updated_at          | author                    |
    +----+-------------------------------------+---------------------+---------------------+---------------------------+
    |  1 | Hello world                         | 2019-09-04 10:45:00 | 2019-09-04 10:45:00 | name                      |
    |  2 | Itsa me!                            | 2019-09-04 10:46:16 | 2019-09-04 10:46:16 | Mario                     |
    |  3 | My god what are you doing?!         | 2019-09-04 10:50:03 | 2019-09-04 10:50:03 | Black mesa scientist #234 |
    |  4 | Catch me later, i'll buy you a beer | 2019-09-04 10:51:26 | 2019-09-04 10:51:26 | Barney the Security Guard |
    +----+-------------------------------------+---------------------+---------------------+---------------------------+

    update tweet set author = "Sven", updated_at = now() where id = 1;
    +----+-------------------------------------+---------------------+---------------------+---------------------------+
    | id | body                                | created_at          | updated_at          | author                    |
    +----+-------------------------------------+---------------------+---------------------+---------------------------+
    |  1 | Hello world                         | 2019-09-04 10:45:00 | 2019-09-04 10:55:05 | Sven                      |
    |  2 | Itsa me!                            | 2019-09-04 10:46:16 | 2019-09-04 10:46:16 | Mario                     |
    |  3 | My god what are you doing?!         | 2019-09-04 10:50:03 | 2019-09-04 10:50:03 | Black mesa scientist #234 |
    |  4 | Catch me later, i'll buy you a beer | 2019-09-04 10:51:26 | 2019-09-04 10:51:26 | Barney the Security Guard |
    +----+-------------------------------------+---------------------+---------------------+---------------------------+
