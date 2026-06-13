                                                                        DATABASE LINK


                                                             FIRST MACHINE (SOHAIL_AGAIN) 

                                                 FIRST, WE NEED TO CONFIGURE THE NETWORK ON BOTH MACHINES
1. BRIDGE ADAPTER
2. INTERNAL ADAPTER

                                   THE SECOND STEP IS TO CREATE THE LISTENER AND TNS CONFIGURATION ON THE FIRST MACHINE

[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ netmgr

LISTENER (listener)(192.168.56.11)   

                        NOW CREATE THE TNS ENTRY ON THE SECOND MACHINE; FOR THIS, WE FIRST NEED TO SET THE ENVIRONMENT VARIABLES

[oracle@localhost ~]$ vi /etc/oratab

ADD CLONE DATABASE ADDRESS - 
prodc:/u01/app/oracle/product/19.0.0/dbhome_1:N

:WQ!

[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orclc
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ netmgr

TNS (192.168.56.11)

                                             PING EACH IP FROM BOTH MACHINES TO CHECK CONNECTION

[oracle@localhost ~]$ ping 192.168.56.10
PING 192.168.56.10 (192.168.56.10) 56(84) bytes of data.
64 bytes from 192.168.56.10: icmp_seq=1 ttl=64 time=0.029 ms
64 bytes from 192.168.56.10: icmp_seq=2 ttl=64 time=0.052 ms
^Z
[4]+  Stopped                 ping 192.168.56.10
[oracle@localhost ~]$ ping 192.168.56.11
PING 192.168.56.11 (192.168.56.11) 56(84) bytes of data.
64 bytes from 192.168.56.11: icmp_seq=1 ttl=64 time=0.366 ms
64 bytes from 192.168.56.11: icmp_seq=2 ttl=64 time=0.696 ms
64 bytes from 192.168.56.11: icmp_seq=3 ttl=64 time=0.407 ms
^Z
[5]+  Stopped                 ping 192.168.56.11


                                                                 NOW START THE LISTENER

[oracle@localhost ~]$ lsnrctl start listener

                                                          DISABLE FIREWALL ON BOTH MACHINES

[root@localhost oracle]# systemctl stop firewalld
[root@localhost oracle]# systemctl disable firewalld
Removed symlink /etc/systemd/system/multi-user.target.wants/firewalld.service.
Removed symlink /etc/systemd/system/dbus-org.fedoraproject.FirewallD1.service.

                                                     RELOAD LISTENER AND VERIFY TNS CONNECTIVITY

[oracle@localhost ~]$ lsnrctl reload listener

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 05-JUN-2026 12:43:51

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.56.10)(PORT=1521)))
The command completed successfully
[oracle@localhost ~]$ lsnrctl reload listener

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 05-JUN-2026 12:46:27

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.56.10)(PORT=1521)))
The command completed successfully

                                                                              TNS PING

[oracle@localhost ~]$ tnsping prod

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 10-JUN-2026 12:30:37

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.11)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = prod)))
OK (10 msec)


                                               CREATE A USER ON THE SOURCE DATABASE (FIRST MACHINE)

SQL> create user aroma identified by aroma quota 2G on users;

User created.

SQL> grant create session,create table to aroma;

Grant succeeded.

SQL> conn aroma
Enter password: 
Connected.

                                                    CREATE A TABLE IN THE NEW USER SCHEMA

SQL> @?/rdbms/admin/utlsampl.sql
Disconnected from Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> alter user scott identified by tiger account unlock;

User altered.

                                              GRANT SELECT PRIVILEGE ON SCOTT'S EMP TABLE TO THE NEW USER

SQL> grant select on emp to aroma;

Grant succeeded.

SQL> conn aroma
Enter password: 
Connected.
SQL> select * from scott.emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800
	20

      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300
	30

      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500
	30


                                                        CREATE A NEW TABLE USING DATA FROM SCOTT.EMP


SQL> create table fufu as select EMPNO,ENAME,SAL,DEPTNO from scott.emp where sal>2000;         

Table created.

SQL> select * from fufu;

     EMPNO ENAME	     SAL     DEPTNO
---------- ---------- ---------- ----------
      7566 JONES	    2975	 20
      7698 BLAKE	    2850	 30
      7782 CLARK	    2450	 10
      7788 SCOTT	    3000	 20
      7839 KING 	    5000	 10
      7902 FORD 	    3000	 20


                                    CREATE A USER ON THE TARGET DATABASE (SECOND MACHINE) AND GRANT DATABASE LINK PRIVILEGES

SQL> create user ayub identified by ayub;

User created.

SQL> grant create session, create public database link, create database link to AYUB;

Grant succeeded.


                                                    CREATE ANOTHER USER TO CREATE A PRIVATE DATABASE LINK

SQL> create user ayub1 identified by ayub1;

User created.

SQL> grant create session to ayub1;

Grant succeeded.


                                                     CREATE A PUBLIC DATABASE LINK USING THE USER ACCOUNT

SQL> conn ayub/ayub
Connected.
SQL> create public database link db_ayub connect to aroma identified by aroma using 'prod';

Database link created.


                                                                   PRIVATE DATABASE LINK

SQL> conn ayub/ayub
Connected.
SQL> create database link db_ayub_pri connect to aroma identified by aroma using 'prod';                

Database link created.


                                                      VERIFY DATABASE LINKS USING DATA DICTIONARY VIEWS

SQL> conn / as sysdba
Connected.
SQL> desc dba_db_links
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 OWNER					   NOT NULL VARCHAR2(128)
 DB_LINK				   NOT NULL VARCHAR2(128)
 USERNAME					    VARCHAR2(128)
 HOST						    VARCHAR2(2000)
 CREATED				   NOT NULL DATE
 HIDDEN 					    VARCHAR2(3)
 SHARD_INTERNAL 				    VARCHAR2(3)
 VALID						    VARCHAR2(3)
 INTRA_CDB					    VARCHAR2(3)

SQL> col OWNER for a20
SQL> col USERNAME for a20
SQL> col DB_LINK for a20
SQL> set line 200 pages 200

SQL> select OWNER,DB_LINK,USERNAME from dba_db_links;

OWNER		     DB_LINK		  USERNAME
-------------------- -------------------- --------------------
SYS		     SYS_HUB
PUBLIC		     DB_LINK1		  AROMA
PUBLIC		     DB_AYUB		  AROMA
SOHAIL		     DB_LINK2		  AROMA
AYUB		     DB_AYUB_PRI	  AROMA


SQL> conn / as sysdba
Connected.

SQL> select DB_LINK,USERNAME from user_db_links;

DB_LINK 	     USERNAME
-------------------- --------------------
SYS_HUB

SQL> conn ayub/ayub
Connected.

SQL> select DB_LINK,USERNAME from user_db_links;

DB_LINK 	     USERNAME
-------------------- -------------------------
DB_AYUB_PRI	     AROMA


SQL> conn ayub1/ayub1
Connected.

SQL> select DB_LINK,USERNAME from user_db_links;

no rows selected

SQL> desc all_db_links;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 OWNER					   NOT NULL VARCHAR2(128)
 DB_LINK				   NOT NULL VARCHAR2(128)
 USERNAME					    VARCHAR2(128)
 HOST						    VARCHAR2(2000)
 CREATED				   NOT NULL DATE
 HIDDEN 					    VARCHAR2(3)
 SHARD_INTERNAL 				    VARCHAR2(3)
 VALID						    VARCHAR2(3)
 INTRA_CDB					    VARCHAR2(3)

SQL> select owner,db_link,username from all_db_links;

OWNER		     DB_LINK		  USERNAME
-------------------- -------------------- --------------------
PUBLIC		     DB_LINK1		  AROMA
PUBLIC		     DB_AYUB		  AROMA
AYUB		     DB_AYUB_PRI	  AROMA


                                                    TEST THE PUBLIC DATABASE LINK FROM BOTH USERS

SQL> conn ayub/ayub
Connected.
SQL> 
SQL> select * from aroma.fufu@db_ayub;

     EMPNO ENAME	     SAL     DEPTNO
---------- ---------- ---------- ----------
      7566 JONES	    2975	 20
      7698 BLAKE	    2850	 30
      7782 CLARK	    2450	 10
      7788 SCOTT	    3000	 20
      7839 KING 	    5000	 10
      7902 FORD 	    3000	 20

6 rows selected.

SQL> conn ayub1/ayub1
Connected.
SQL> select * from aroma.fufu@db_ayub;

     EMPNO ENAME	     SAL     DEPTNO
---------- ---------- ---------- ----------
      7566 JONES	    2975	 20
      7698 BLAKE	    2850	 30
      7782 CLARK	    2450	 10
      7788 SCOTT	    3000	 20
      7839 KING 	    5000	 10
      7902 FORD 	    3000	 20

6 rows selected.


                                                        TEST THE PRIVATE DATABASE LINK FROM BOTH USER

SQL> conn ayub/ayub
Connected.

SQL> select * from aroma.fufu@db_ayub_pri;

     EMPNO ENAME	     SAL     DEPTNO
---------- ---------- ---------- ----------
      7566 JONES	    2975	 20
      7698 BLAKE	    2850	 30
      7782 CLARK	    2450	 10
      7788 SCOTT	    3000	 20
      7839 KING 	    5000	 10
      7902 FORD 	    3000	 20

6 rows selected.


SQL> conn ayub1/ayub1
Connected.

SQL> select * from aroma.fufu@db_ayub_pri;
select * from aroma.fufu@db_ayub_pri
                         *
ERROR at line 1:
ORA-02019: connection description for remote database not found

