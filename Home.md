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
