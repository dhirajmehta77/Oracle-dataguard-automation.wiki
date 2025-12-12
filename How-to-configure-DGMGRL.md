# How to configure DGMGRL

## Primary Database

<pre>[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl 
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ lsnrctl start

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 12-DEC-2025 17:59:09

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.56.100)(PORT=1521)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.56.100)(PORT=1521)))
STATUS of the LISTENER
------------------------
Alias                     LISTENER
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                12-DEC-2025 17:59:09
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.56.100)(PORT=1521)))
Services Summary...
Service "orcl" has 1 instance(s).
  Instance "orcl", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Fri Dec 12 17:59:46 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		 1258291200 bytes
Database Buffers	  268435456 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> 
SQL> select status,instance_name,database_role,protection_mode from v$database,v$instance;

STATUS	     INSTANCE_NAME    DATABASE_ROLE    PROTECTION_MODE
------------ ---------------- ---------------- --------------------
OPEN	     orcl	      PRIMARY	       MAXIMUM PERFORMANCE

SQL> select max(sequence#) from v$archived_log;

MAX(SEQUENCE#)
--------------
	    13

SQL> select name,open_mode,database_role,protection_mode from v$database;

NAME	  OPEN_MODE	       DATABASE_ROLE	PROTECTION_MODE
--------- -------------------- ---------------- --------------------
ORCL	  READ WRITE	       PRIMARY		MAXIMUM PERFORMANCE

SQL> show parameter DG_BROKER_START;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
dg_broker_start 		     boolean	 FALSE
SQL> 
SQL> alter system set dg_broker_start=true;

System altered.

SQL> show parameter DG_BROKER_START;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
dg_broker_start 		     boolean	 TRUE
SQL>  alter system set log_archive_dest_state_2=ENABLE;

System altered.

SQL> ALTER SYSTEM RESET log_archive_dest_2 SCOPE=BOTH;

System altered.

SQL> select max(sequence#) from v$archived_log;

MAX(SEQUENCE#)
--------------
	    14

SQL></pre>

>  Tab -  2 

<pre>[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/
[oracle@localhost admin]$ ll
total 12
-rw-r--r--. 1 oracle oinstall  469 Dec  4 21:48 listener.ora
drwxr-xr-x. 2 oracle oinstall   64 Apr 17  2019 samples
-rwxr-xr-x. 1 oracle oinstall 1536 Feb 14  2018 shrept.lst
-rw-r--r--. 1 oracle oinstall  516 Dec  4 22:47 tnsnames.ora
[oracle@localhost admin]$ vi listener.ora
[oracle@localhost admin]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost admin]$ dgmgrl
DGMGRL for Linux: Release 19.0.0.0.0 - Production on Fri Dec 12 18:30:13 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Welcome to DGMGRL, type "help" for information.
DGMGRL> connect sys/oracle@orcl
Connected to "orcl"
Connected as SYSDBA.
DGMGRL> create configuration orcl as primary database is orcl connect identifier is orcl;
Configuration "orcl" created with primary database "orcl"
DGMGRL>  show configuration;

Configuration - orcl

  Protection Mode: MaxPerformance
  Members:
  orcl - Primary database

Fast-Start Failover:  Disabled

Configuration Status:
DISABLED

DGMGRL> add database orcls as connect identifier is orcls maintained as physical;
Error: ORA-16698: member has a LOG_ARCHIVE_DEST_n parameter with SERVICE attribute set

Failed.
DGMGRL> add database orcls as connect identifier is orcls maintained as physical;
Database "orcls" added
DGMGRL> enable configuration;
Enabled.
DGMGRL>  show  configuration;

Configuration - orcl

  Protection Mode: MaxPerformance
  Members:
  orcl  - Primary database
    orcls - Physical standby database 
      Warning: ORA-16853: apply lag has exceeded specified threshold

Fast-Start Failover:  Disabled

Configuration Status:
WARNING   (status updated 34 seconds ago)

DGMGRL>  show database orcl;

Database - orcl

  Role:               PRIMARY
  Intended State:     TRANSPORT-ON
  Instance(s):
    orcl

Database Status:
SUCCESS

DGMGRL> show database orcls;

Database - orcls

  Role:               PHYSICAL STANDBY
  Intended State:     APPLY-ON
  Transport Lag:      0 seconds (computed 0 seconds ago)
  Apply Lag:          0 seconds (computed 0 seconds ago)
  Average Apply Rate: 2.00 KByte/s
  Real Time Query:    ON
  Instance(s):
    orcls

Database Status:
SUCCESS

DGMGRL></pre>

## Standby Database 

<pre>[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcls
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ lsnrctl start

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 12-DEC-2025 18:00:57

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.56.101)(PORT=1521)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.56.101)(PORT=1521)))
STATUS of the LISTENER
------------------------
Alias                     LISTENER
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                12-DEC-2025 18:00:57
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.56.101)(PORT=1521)))
Services Summary...
Service "orcls" has 1 instance(s).
  Instance "orcls", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Fri Dec 12 18:16:17 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> select name,open_mode,database_role,protection_mode from v$database;

NAME	  OPEN_MODE	       DATABASE_ROLE	PROTECTION_MODE
--------- -------------------- ---------------- --------------------
ORCL	  READ ONLY WITH APPLY PHYSICAL STANDBY MAXIMUM PERFORMANCE

SQL> select max(sequence#) from v$archived_log;

MAX(SEQUENCE#)
--------------
	    13

SQL> recover managed standby database cancel;
Media recovery complete.
SQL> alter system set dg_broker_start=true;

System altered.

SQL> show parameter DG_BROKER_START;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
dg_broker_start 		     boolean	 TRUE
SQL>  alter system set log_archive_dest_state_2=ENABLE;

System altered.

SQL> ALTER SYSTEM RESET log_archive_dest_2 SCOPE=BOTH;

System altered.

SQL> select max(sequence#) from v$archived_log;

MAX(SEQUENCE#)
--------------
	    14

SQL><pre>


> Tab - 2 

<pre>[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/
[oracle@localhost admin]$ ll
total 12
-rw-r--r--. 1 oracle oinstall  471 Dec  4 22:01 listener.ora
drwxr-xr-x. 2 oracle oinstall   64 Apr 17  2019 samples
-rwxr-xr-x. 1 oracle oinstall 1536 Feb 14  2018 shrept.lst
-rw-r--r--. 1 oracle oinstall  516 Dec  4 22:39 tnsnames.ora
[oracle@localhost admin]$ vi listener.ora
[oracle@localhost admin]$ .oraenv
bash: .oraenv: command not found...
[oracle@localhost admin]$ . oraenv
ORACLE_SID = [oracle] ? orcls
The Oracle base has been set to /u01/app/oracle
[oracle@localhost admin]$ dgmgrl
DGMGRL for Linux: Release 19.0.0.0.0 - Production on Fri Dec 12 18:31:59 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Welcome to DGMGRL, type "help" for information.
DGMGRL> connect sys/oracle@orcls
Connected to "orcls"
Connected as SYSDBA.
DGMGRL> enable configuration;
Enabled.
DGMGRL> show  configuration;

Configuration - orcl

  Protection Mode: MaxPerformance
  Members:
  orcl  - Primary database
    orcls - Physical standby database 

Fast-Start Failover:  Disabled

Configuration Status:
SUCCESS   (status updated 24 seconds ago)

DGMGRL>  show database orcl;

Database - orcl

  Role:               PRIMARY
  Intended State:     TRANSPORT-ON
  Instance(s):
    orcl

Database Status:
SUCCESS

DGMGRL>  show database orcls;

Database - orcls

  Role:               PHYSICAL STANDBY
  Intended State:     APPLY-ON
  Transport Lag:      0 seconds (computed 0 seconds ago)
  Apply Lag:          0 seconds (computed 0 seconds ago)
  Average Apply Rate: 2.00 KByte/s
  Real Time Query:    ON
  Instance(s):
    orcls

Database Status:
SUCCESS

DGMGRL></pre>






