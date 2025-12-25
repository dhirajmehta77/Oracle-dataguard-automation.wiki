# How to perform failover activity 

* first of all we have to enable the flashback on both side 
* check weather MRP process is running or not 

> PRIMARY


<pre>SQL> SELECT flashback_on FROM v$database;

FLASHBACK_ON
------------------
NO

SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup mount
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		 1308622848 bytes
Database Buffers	  218103808 bytes
Redo Buffers		    7876608 bytes
Database mounted.
SQL> 
SQL> ALTER DATABASE FLASHBACK ON;

Database altered.

SQL> ALTER DATABASE OPEN;


Database altered.

SQL> 
SQL> SELECT flashback_on FROM v$database;

FLASHBACK_ON
------------------
YES

SQL> SELECT PROCESS, STATUS, THREAD#, SEQUENCE#
FROM V$MANAGED_STANDBY;
  2  
PROCESS   STATUS	  THREAD#  SEQUENCE#
--------- ------------ ---------- ----------
ARCH	  CLOSING		1	  29
DGRD	  ALLOCATED		0	   0
DGRD	  ALLOCATED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CLOSING		1	  30
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CLOSING		1	  31

PROCESS   STATUS	  THREAD#  SEQUENCE#
--------- ------------ ---------- ----------
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0

PROCESS   STATUS	  THREAD#  SEQUENCE#
--------- ------------ ---------- ----------
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CLOSING		1	  29
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
LNS	  WRITING		1	  32

PROCESS   STATUS	  THREAD#  SEQUENCE#
--------- ------------ ---------- ----------
DGRD	  ALLOCATED		0	   0
DGRD	  ALLOCATED		0	   0

35 rows selected.

SQL> 
SQL> 
SQL> archive log list;
Database log mode	       Archive Mode
Automatic archival	       Enabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     30
Next log sequence to archive   32
Current log sequence	       32
SQL> alter system switch logfile;

System altered.

SQL> /

System altered.

SQL> /

System altered.

SQL> archive log list;
Database log mode	       Archive Mode
Automatic archival	       Enabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     33
Next log sequence to archive   35
Current log sequence	       35
SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL><pre>








> STANDBY 

<pre>SQL> select status,open_mode,database_role,protection_mode from v$database,v$instance;

STATUS	     OPEN_MODE		  DATABASE_ROLE    PROTECTION_MODE
------------ -------------------- ---------------- --------------------
OPEN	     READ ONLY		  PHYSICAL STANDBY MAXIMUM PERFORMANCE

SQL> 
SQL> 
SQL> 
SQL> 
SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup mount
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		 1258291200 bytes
Database Buffers	  268435456 bytes
Redo Buffers		    7876608 bytes
Database mounted.
SQL> ALTER DATABASE FLASHBACK ON;

Database altered.

SQL> ALTER DATABASE OPEN;

Database altered.

SQL> SELECT flashback_on FROM v$database;

FLASHBACK_ON
------------------
YES

SQL> SELECT PROCESS, STATUS, THREAD#, SEQUENCE#
FROM V$MANAGED_STANDBY;
  2  
PROCESS   STATUS	  THREAD#  SEQUENCE#
--------- ------------ ---------- ----------
ARCH	  CLOSING		1	  31
DGRD	  ALLOCATED		0	   0
DGRD	  ALLOCATED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0

PROCESS   STATUS	  THREAD#  SEQUENCE#
--------- ------------ ---------- ----------
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0

PROCESS   STATUS	  THREAD#  SEQUENCE#
--------- ------------ ---------- ----------
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
ARCH	  CONNECTED		0	   0
RFS	  IDLE			1	   0

PROCESS   STATUS	  THREAD#  SEQUENCE#
--------- ------------ ---------- ----------
RFS	  IDLE			1	  32
MRP0	  APPLYING_LOG		1	  32

35 rows selected.

SQL> 
SQL> select sequence#,process,status from v$managed_standby;

 SEQUENCE# PROCESS   STATUS
---------- --------- ------------
	31 ARCH      CLOSING
	 0 DGRD      ALLOCATED
	 0 DGRD      ALLOCATED
	 0 ARCH      CONNECTED
	32 ARCH      CLOSING
	 0 ARCH      CONNECTED
	33 ARCH      CLOSING
	 0 ARCH      CONNECTED
	34 ARCH      CLOSING
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED

 SEQUENCE# PROCESS   STATUS
---------- --------- ------------
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED

 SEQUENCE# PROCESS   STATUS
---------- --------- ------------
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	 0 ARCH      CONNECTED
	35 MRP0      APPLYING_LOG

33 rows selected.

SQL> !
[oracle@localhost ~]$ dgmgrl sys/oracle
DGMGRL for Linux: Release 19.0.0.0.0 - Production on Thu Dec 25 15:37:02 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Welcome to DGMGRL, type "help" for information.
Connected to "orcls"
Connected as SYSDBA.
Connected as SYSDBA.
DGMGRL> show configuration

Configuration - orcl

  Protection Mode: MaxPerformance
  Members:
  orcl  - Primary database
    Error: ORA-12514: TNS:listener does not currently know of service requested in connect descriptor

    orcls - Physical standby database 

Fast-Start Failover:  Disabled

Configuration Status:
ERROR   (status updated 0 seconds ago)
DGMGRL> failover to orcls;
Performing failover NOW, please wait...
Failover succeeded, new primary is "orcls"
DGMGRL> show configuration

Configuration - orcl

  Protection Mode: MaxPerformance
  Members:
  orcls - Primary database
    orcl  - Physical standby database (disabled)
      ORA-16661: the standby database needs to be reinstated

Fast-Start Failover:  Disabled

Configuration Status:
SUCCESS   (status updated 49 seconds ago)

DGMGRL> !
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Dec 25 15:44:20 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> select status,open_mode,database_role,protection_mode from v$database,v$instance;

STATUS	     OPEN_MODE		  DATABASE_ROLE    PROTECTION_MODE
------------ -------------------- ---------------- --------------------
OPEN	     READ WRITE 	  PRIMARY	   MAXIMUM PERFORMANCE

SQL><pre>




















