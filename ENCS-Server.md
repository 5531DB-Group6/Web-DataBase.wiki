You have been given the "group account" doc55311 to do your project work
for this course. "group accounts" are needed so that you can share files
with your partners easily.

2 email aliases have been setup for your group. Sending email to either
doc55311@encs.concordia.ca or do_comp5531_1@encs.concordia.ca will send email
to each one of you.

Though you have a group account you do not have to login to it. You have
been added to the "doc55311" unix group and you can write in the following
directories:


   /groups/d/do_comp5531_1       This directory is where you should cd into
                                and use while working on the project.
                                It is *NOT* available on the web server!


   /www/groups/d/do_comp5531_1   This is the directory where you should place
                                *ALL* the files to be viewable on the web.


You as a user do not have any disk quota on the above directories but the
unix group "doc55311" does. The above directories have the sgid bit set
(the 's' in 'rws' below) which means that any files or directories created
below these ones will automatically belong to the "doc55311" group

  permissions     owner       group        location
   drwxrws---    doc55311   doc55311      /groups/d/do_comp5531_1
   dr-xrws---    nul-web    doc55311      /www/groups/d/do_comp5531_1

(The web server runs as "nul-web".)


If you change the permissions of any directory under these make sure that
the 's' bit is on (use "chmod g+s name_of_subdirectory" to do so). If you
ever get a message that you are over quota please check the permissions of
the directory you are trying to write into.

You can run the command "mysql" on any linux machine in the faculty.

Your MYSQL username is doc55311
The name of the MYSQL server is doc55311.encs.concordia.ca
The name of the database you can use is also doc55311
The password for your database is XXXXXXXXX(case sensitive)
You cannot change this password.


To run mysql use the following:

[login] 101 => mysql -h doc55311.encs.concordia.ca -u doc55311 -p doc55311
Enter password: 5531Grou

Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 350
Server version: 5.6.17 Source distribution

Copyright (c) 2000, 2014, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> create table employees(SIN dec(9));
Query OK, 0 rows affected (0.03 sec)

mysql> show tables;
+--------------------+
| Tables_in_doc55311 |
+--------------------+
| employees          |
+--------------------+
1 row in set (0.01 sec)

mysql> alter table employees add Name char(25);
Query OK, 0 rows affected (0.03 sec)
Records: 0  Duplicates: 0  Warnings: 0

mysql> desc employees;
+-------+--------------+------+-----+---------+-------+
| Field | Type         | Null | Key | Default | Extra |
+-------+--------------+------+-----+---------+-------+
| SIN   | decimal(9,0) | YES  |     | NULL    |       |
| Name  | char(25)     | YES  |     | NULL    |       |
+-------+--------------+------+-----+---------+-------+
2 rows in set (0.00 sec)

mysql> drop table employees;
Query OK, 0 rows affected (0.02 sec)

mysql> show tables;
Empty set (0.00 sec)

mysql> exit
Bye


The User ID  for web access is doc55311
The password for web access is 5531Grou

The base URL for your web pages is

   https://doc55311.encs.concordia.ca/

Note: it is https not http! The web server will automatically redirect
      to https if the URL starts with http.

Note: that by default files create in the web directory will not have
      world read permission that is required by the web server to see the
      files. You must explicitly make any file you want viewable on the web
      world readable:

          chmod o+r file_to_be_made_world_readable


As an example you can create a foo.php in /www/groups/d/do_comp5531_1
that contains:

<HTML>
<HEAD>
  <TITLE>Date/Time Functions Demo</TITLE>
</HEAD>
<BODY>
<H1>Date/Time Functions Demo</H1>
<P>The current date and time is
<EM><?echo date("D M d, Y H:i:s", time())?></EM>
</BODY>
</HTML>

Using the URL https://doc55311.encs.concordia.ca/foo.php
you will see something like

    Date/Time Functions Demo
