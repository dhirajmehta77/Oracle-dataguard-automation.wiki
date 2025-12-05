# Defination

Oracle Data Guard provides high availability, data protection and disaster recovery for Oracle databases by maintaining one or more standby databases (physical or logical) that receive and apply redo from the primary. 


##  Typical objects:

* Primary — the production DB.
* Physical Standby — exact block-for-block copy; applies redo.
* Logical Standby — open read/write with SQL apply (logical changes).
* Snapshot Standby — read/write for testing; can convert back.
* Broker (DGMGRL) — optional manager for configuration & failover.

## PHYSICAL STANDBY:
A physical standby database is an exact, block-for-block copy of a primary database. A physical standby is maintained as an exact copy through a process called REDO APPLY, in which redo data received from a primary database is continuously applied to a physical standby database using the database recovery mechanisms. So it will be always in sync with primary.
 This Standby database can be opened in read only mode (known as ACTIVE DATA GUARD), for reporting purpose. Most of the corporations use physical standby for dataguard configuration.

## LOGICAL STANDBY:
The logical standby database is kept synchronized with the primary database through SQL APPLY, which transforms the data in the redo received from the primary database into SQL statements and then executes the SQL statements on the standby database. So it contains same logical information as that of production, but physical structure of data can be different.

## SNAPSHOT STANDBY:
A snapshot standby database is a fully update-able standby database that is created by converting a physical standby database into a snapshot standby database. During this setup though it will receive logs from primary, but those redo won’t be applied to snapshot standby. Redo data received from the primary database is applied when a snapshot standby database is converted back into a physical standby database, after discarding all updates to the snapshot standby database. 
It provides an exact replica of a production database for development and testing purposes, while maintaining data protection all the times.

# Physical Standby vs Logical Standby 
| Feature | Physical Standby | Logical Standby |
|---------|------------------|-----------------|
| Type | Block copy | SQL apply |
| Open Read/Write | ❌ | ✔ |
| Compatible with all data types | ✔ | ❌ |
| Best for DR | ✔ | ❌ |


#  Protection Modes 

* Maximum Protection — zero data loss, primary waits for redo to be written to at least one standby (can affect primary if standby unreachable).
* Maximum Availability — like max protection but primary doesn't hang if standby temporarily unreachable (prefers sync but can switch to async).
* Maximum Performance — default, redo sent asynchronously (best performance, some data loss possible).
<pre>| Mode | Sync | Data Loss |
|------|------|-----------|
| **Maximum Protection**   | SYNC | Zero |
| **Maximum Availability** | SYNC | Zero (if standby reachable) |
| **Maximum Performance**  | ASYNC | Possible loss (default) |</pre>

# Data guard Architecture 

<img width="1105" height="800" alt="image" src="https://github.com/user-attachments/assets/c5908e47-b5ea-44e3-bbc8-e8439a56b813" />


# How to configure Dataguard 


> terminal - 1 
* configure listener
* configure TNSnames with primary db name 
* configure TNSnames with stanby db name 

<pre>[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Dec 4 20:52:07 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  905969664 bytes
Database Buffers	  620756992 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> !lsnrctl start

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 05-DEC-2025 15:36:54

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
Start Date                05-DEC-2025 15:36:54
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
SQL> !tnsping orcl

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 05-DEC-2025 15:37:14

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.100)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = orcl)))
OK (0 msec)

SQL> !tnsping orcls

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 05-DEC-2025 15:37:21

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.101)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = orcls)))
OK (0 msec)

SQL> select name,open_mode,database_role from v$database;

NAME	  OPEN_MODE	       DATABASE_ROLE
--------- -------------------- ----------------
ORCL	  READ WRITE	       PRIMARY

SQL> archive log list;
Database log mode	       Archive Mode
Automatic archival	       Enabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     4
Next log sequence to archive   6
Current log sequence	       6
SQL> select FORCE_LOGGING from v$database;

FORCE_LOGGING
---------------------------------------
NO

SQL> alter database FORCE LOGGING;

Database altered.

SQL> select FORCE_LOGGING from v$database;

FORCE_LOGGING
---------------------------------------
YES

SQL> show parameter DB_NAME;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
db_name 			     string	 orcl
SQL> show parameter DB_UNIQUE_NAME;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
db_unique_name			     string	 orcl
SQL> show parameter LOG_ARCHIVE_CONFIG;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
log_archive_config		     string
SQL> alter system set LOG_ARCHIVE_CONFIG='DG_CONFIG=(orcl,orcls)'
  2  ;

System altered.

SQL> show parameter LOG_ARCHIVE_CONFIG;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
log_archive_config		     string	 DG_CONFIG=(orcl,orcls)
SQL> show parameter LOG_ARCHIVE_DEST_2;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
log_archive_dest_2		     string
log_archive_dest_20		     string
log_archive_dest_21		     string
log_archive_dest_22		     string
log_archive_dest_23		     string
log_archive_dest_24		     string
log_archive_dest_25		     string
log_archive_dest_26		     string
log_archive_dest_27		     string
log_archive_dest_28		     string
log_archive_dest_29		     string
SQL> alter system set LOG_ARCHIVE_DEST_2='SERVICE=orcls NOAFFIRM ASYNC VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=orcls';

System altered.

SQL> show parameter LOG_ARCHIVE_DEST_2;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
log_archive_dest_2		     string	 SERVICE=orcls NOAFFIRM ASYNC V
						 ALID_FOR=(ONLINE_LOGFILES,PRIM
						 ARY_ROLE) DB_UNIQUE_NAME=orcls
log_archive_dest_20		     string
log_archive_dest_21		     string
log_archive_dest_22		     string
log_archive_dest_23		     string
log_archive_dest_24		     string
log_archive_dest_25		     string
log_archive_dest_26		     string
log_archive_dest_27		     string

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
log_archive_dest_28		     string
log_archive_dest_29		     string
SQL> show parameter LOG_ARCHIVE_DEST_STATE_2;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
log_archive_dest_state_2	     string	 enable
log_archive_dest_state_20	     string	 enable
log_archive_dest_state_21	     string	 enable
log_archive_dest_state_22	     string	 enable
log_archive_dest_state_23	     string	 enable
log_archive_dest_state_24	     string	 enable
log_archive_dest_state_25	     string	 enable
log_archive_dest_state_26	     string	 enable
log_archive_dest_state_27	     string	 enable
log_archive_dest_state_28	     string	 enable
log_archive_dest_state_29	     string	 enable
SQL> alter system set LOG_ARCHIVE_DEST_STATE_2=enable;

System altered.

SQL> show parameter LOG_ARCHIVE_MAX_PROCESSES;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
log_archive_max_processes	     integer	 4
SQL> alter system set LOG_ARCHIVE_MAX_PROCESSES=30;

System altered.

SQL> show parameter REMOTE_LOGIN_PASSWORDFILE;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
remote_login_passwordfile	     string	 EXCLUSIVE
SQL> show parameter FAL;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
fal_client			     string
fal_server			     string
SQL> alter system set FAL_CLIENT=orcl;

System altered.

SQL> alter system set FAL_SERVER=orcls;

System altered.

SQL> show parameter STANDBY_FILE_MANAGEMENT;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
standby_file_management 	     string	 MANUAL
SQL> col member for a60
SQL> set lin 200 pages 200
SQL> select a.GROUP#, a.THREAD#, a.BYTES/1024/1024, a.MEMBERS, a.SEQUENCE#, a.STATUS, b.TYPE, b.MEMBER from
     v$log a, v$logfile b where a.GROUP# = b.GROUP#;
  2  
    GROUP#    THREAD# A.BYTES/1024/1024    MEMBERS  SEQUENCE# STATUS	       TYPE    MEMBER
---------- ---------- ----------------- ---------- ---------- ---------------- ------- ------------------------------------------------------------
	 3	    1		    200 	 1	    6 INACTIVE	       ONLINE  /u01/app/oracle/oradata/ORCL/redo03.log
	 2	    1		    200 	 1	    5 INACTIVE	       ONLINE  /u01/app/oracle/oradata/ORCL/redo02.log
	 1	    1		    200 	 1	    7 CURRENT	       ONLINE  /u01/app/oracle/oradata/ORCL/redo01.log

SQL> ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 4 ('/u01/app/oracle/oradata/ORCL/standby_redo04.log') SIZE 200M;

Database altered.

SQL> ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 5 ('/u01/app/oracle/oradata/ORCL/standby_redo05.log') SIZE 200M;

Database altered.

SQL> ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 6 ('/u01/app/oracle/oradata/ORCL/standby_redo06.log') SIZE 200M;

Database altered.

SQL> SELECT GROUP#,THREAD#,SEQUENCE#,ARCHIVED,STATUS FROM V$STANDBY_LOG;

    GROUP#    THREAD#  SEQUENCE# ARC STATUS
---------- ---------- ---------- --- ----------
	 4	    1	       0 YES UNASSIGNED
	 5	    1	       0 YES UNASSIGNED
	 6	    1	       0 YES UNASSIGNED

SQL> alter system set STANDBY_FILE_MANAGEMENT=AUTO;

System altered.

SQL> 
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 20
-rw-rw----. 1 oracle oinstall 1544 Dec  4 20:52 hc_orcl.dat
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall   24 Dec  4 09:15 lkORCL
-rw-r-----. 1 oracle oinstall 2048 Dec  4 09:17 orapworcl
-rw-r-----. 1 oracle oinstall 3584 Dec  4 21:07 spfileorcl.ora
[oracle@localhost dbs]$ scp orapworcl oracle@192.168.56.101:/u01/app/oracle/product/19.0.0/dbhome_1/dbs
The authenticity of host '192.168.56.101 (192.168.56.101)' can't be established.
ECDSA key fingerprint is SHA256:7VcyC0ZHTazp0/ep2oHh7R0TzYkkX9B1GOD9a3g/ovA.
ECDSA key fingerprint is MD5:39:de:38:51:dc:49:44:31:45:03:a0:a0:35:68:72:0f.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '192.168.56.101' (ECDSA) to the list of known hosts.
oracle@192.168.56.101's password: 
orapworcl                                                                                                           100% 2048     1.7MB/s   00:00    
SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Thu Dec 4 21:14:39 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL (DBID=1746745349)

RMAN> backup database plus archivelog;


Starting backup at 04-DEC-25
current log archived
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=95 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1219006345
input archived log thread=1 sequence=6 RECID=2 STAMP=1219006727
input archived log thread=1 sequence=7 RECID=3 STAMP=1219007713
channel ORA_DISK_1: starting piece 1 at 04-DEC-25
channel ORA_DISK_1: finished piece 1 at 04-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_12_04/o1_mf_annnn_TAG20251204T211514_nm3c4bnp_.bkp tag=TAG20251204T211514 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:03
Finished backup at 04-DEC-25

Starting backup at 04-DEC-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/ORCL/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 04-DEC-25
channel ORA_DISK_1: finished piece 1 at 04-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_12_04/o1_mf_nnndf_TAG20251204T211517_nm3c4g9n_.bkp tag=TAG20251204T211517 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:25
Finished backup at 04-DEC-25

Starting backup at 04-DEC-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=8 RECID=4 STAMP=1219007743
channel ORA_DISK_1: starting piece 1 at 04-DEC-25
channel ORA_DISK_1: finished piece 1 at 04-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_12_04/o1_mf_annnn_TAG20251204T211544_nm3c5892_.bkp tag=TAG20251204T211544 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 04-DEC-25

Starting Control File and SPFILE Autobackup at 04-DEC-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_12_04/o1_mf_s_1219007745_nm3c59sn_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 04-DEC-25

RMAN>

SQL> select max(sequence#) from v$archived_log;

MAX(SEQUENCE#)
--------------
	    12</pre>

<img width="773" height="632" alt="d5" src="https://github.com/user-attachments/assets/1676bd1d-1985-45ed-be75-10c599c5f198" />
<img width="773" height="634" alt="d8" src="https://github.com/user-attachments/assets/21ad3391-a945-4ecf-be1f-36ad5bcc30e8" />
<img width="769" height="628" alt="d6" src="https://github.com/user-attachments/assets/185a8e2a-dfee-4a48-b53d-a934df855b11" />
<img width="767" height="636" alt="d7" src="https://github.com/user-attachments/assets/aabe4d4d-430d-450c-a7f4-65b36ef3bbb0" />


> Terminal - 2 

* configure listener
* configure TNSnames with primary db name 
* configure TNSnames with stanby db name 

<pre>[oracle@standby ~]$ vi /etc/oratab
[oracle@standby ~]$ cat /etc/oratab
#
# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
orcls:/u01/app/oracle/product/19.0.0/dbhome_1:N

[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcls
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Fri Dec 5 15:27:18 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> !netmgr

SQL> !lsnrctl start

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 05-DEC-2025 15:34:17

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
Start Date                05-DEC-2025 15:34:17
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

SQL> !tnsping orcl

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 05-DEC-2025 15:40:24

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.100)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = orcl)))
OK (0 msec)

SQL> !tnsping orcls

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 05-DEC-2025 15:40:31

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.56.101)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = orcls)))
OK (0 msec)

SQL> !
[oracle@localhost ~]$ rman target sys/oracle@orcl auxiliary sys/oracle@orcls

Recovery Manager: Release 19.0.0.0.0 - Production on Fri Dec 5 15:41:24 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL (DBID=1746745349)
connected to auxiliary database: ORCL (not mounted)


RMAN> run
{
DUPLICATE TARGET DATABASE FOR STANDBY FROM ACTIVE DATABASE
SPFILE
PARAMETER_VALUE_CONVERT='orcl','orcls'
SET DB_NAME='orcl'
SET DB_UNIQUE_NAME='orcls'
SET STANDBY_FILE_MANAGEMENT='AUTO'
set audit_file_dest ='/u01/app/oracle/admin/orcl/adump'
set db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
set fal_server='orcl'
set control_files='/u01/app/oracle/oradata/ORCL/control01.ctl','/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl'
NOFILENAMECHECK;
}2> 3> 4> 5> 6> 7> 8> 9> 10> 11> 12> 13> 14> 

Starting Duplicate Db at 05-DEC-25
using target database control file instead of recovery catalog
allocated channel: ORA_AUX_DISK_1
channel ORA_AUX_DISK_1: SID=38 device type=DISK

contents of Memory Script:
{
   backup as copy reuse
   passwordfile auxiliary format  '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/orapworcls'   ;
   restore clone from service  'orcl' spfile to 
 '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorcls.ora';
   sql clone "alter system set spfile= ''/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorcls.ora''";
}
executing Memory Script

Starting backup at 05-DEC-25
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=118 device type=DISK
Finished backup at 05-DEC-25

Starting restore at 05-DEC-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: restoring SPFILE
output file name=/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorcls.ora
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
Finished restore at 05-DEC-25

sql statement: alter system set spfile= ''/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorcls.ora''

contents of Memory Script:
{
   sql clone "alter system set  dispatchers = 
 ''(PROTOCOL=TCP) (SERVICE=orclsXDB)'' comment=
 '''' scope=spfile";
   sql clone "alter system set  db_name = 
 ''orcl'' comment=
 '''' scope=spfile";
   sql clone "alter system set  db_unique_name = 
 ''orcls'' comment=
 '''' scope=spfile";
   sql clone "alter system set  STANDBY_FILE_MANAGEMENT = 
 ''AUTO'' comment=
 '''' scope=spfile";
   sql clone "alter system set  audit_file_dest = 
 ''/u01/app/oracle/admin/orcl/adump'' comment=
 '''' scope=spfile";
   sql clone "alter system set  db_recovery_file_dest = 
 ''/u01/app/oracle/fast_recovery_area'' comment=
 '''' scope=spfile";
   sql clone "alter system set  fal_server = 
 ''orcl'' comment=
 '''' scope=spfile";
   sql clone "alter system set  control_files = 
 ''/u01/app/oracle/oradata/ORCL/control01.ctl'', ''/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl'' comment=
 '''' scope=spfile";
   shutdown clone immediate;
   startup clone nomount;
}
executing Memory Script

sql statement: alter system set  dispatchers =  ''(PROTOCOL=TCP) (SERVICE=orclsXDB)'' comment= '''' scope=spfile

sql statement: alter system set  db_name =  ''orcl'' comment= '''' scope=spfile

sql statement: alter system set  db_unique_name =  ''orcls'' comment= '''' scope=spfile

sql statement: alter system set  STANDBY_FILE_MANAGEMENT =  ''AUTO'' comment= '''' scope=spfile

sql statement: alter system set  audit_file_dest =  ''/u01/app/oracle/admin/orcl/adump'' comment= '''' scope=spfile

sql statement: alter system set  db_recovery_file_dest =  ''/u01/app/oracle/fast_recovery_area'' comment= '''' scope=spfile

sql statement: alter system set  fal_server =  ''orcl'' comment= '''' scope=spfile

sql statement: alter system set  control_files =  ''/u01/app/oracle/oradata/ORCL/control01.ctl'', ''/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl'' comment= '''' scope=spfile

Oracle instance shut down

connected to auxiliary database (not started)
Oracle instance started

Total System Global Area    1543500144 bytes

Fixed Size                     8896880 bytes
Variable Size                889192448 bytes
Database Buffers             637534208 bytes
Redo Buffers                   7876608 bytes
duplicating Online logs to Oracle Managed File (OMF) location

contents of Memory Script:
{
   restore clone from service  'orcl' standby controlfile;
}
executing Memory Script

Starting restore at 05-DEC-25
allocated channel: ORA_AUX_DISK_1
channel ORA_AUX_DISK_1: SID=34 device type=DISK

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: restoring control file
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
output file name=/u01/app/oracle/oradata/ORCL/control01.ctl
output file name=/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl
Finished restore at 05-DEC-25

contents of Memory Script:
{
   sql clone 'alter database mount standby database';
}
executing Memory Script

sql statement: alter database mount standby database
RMAN-05538: warning: implicitly using DB_FILE_NAME_CONVERT
RMAN-05158: WARNING: auxiliary (datafile) file name /u01/app/oracle/oradata/ORCL/system01.dbf conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (datafile) file name /u01/app/oracle/oradata/ORCL/sysaux01.dbf conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (datafile) file name /u01/app/oracle/oradata/ORCL/undotbs01.dbf conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (datafile) file name /u01/app/oracle/oradata/ORCL/users01.dbf conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (tempfile) file name /u01/app/oracle/oradata/ORCL/temp01.dbf conflicts with a file used by the target database

contents of Memory Script:
{
   set newname for tempfile  1 to 
 "/u01/app/oracle/oradata/ORCL/temp01.dbf";
   switch clone tempfile all;
   set newname for datafile  1 to 
 "/u01/app/oracle/oradata/ORCL/system01.dbf";
   set newname for datafile  3 to 
 "/u01/app/oracle/oradata/ORCL/sysaux01.dbf";
   set newname for datafile  4 to 
 "/u01/app/oracle/oradata/ORCL/undotbs01.dbf";
   set newname for datafile  7 to 
 "/u01/app/oracle/oradata/ORCL/users01.dbf";
   restore
   from  nonsparse   from service 
 'orcl'   clone database
   ;
   sql 'alter system archive log current';
}
executing Memory Script

executing command: SET NEWNAME

renamed tempfile 1 to /u01/app/oracle/oradata/ORCL/temp01.dbf in control file

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

Starting restore at 05-DEC-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/ORCL/system01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:15
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/ORCL/sysaux01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:07
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00004 to /u01/app/oracle/oradata/ORCL/undotbs01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:03
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
Finished restore at 05-DEC-25

sql statement: alter system archive log current

contents of Memory Script:
{
   switch clone datafile all;
}
executing Memory Script

datafile 1 switched to datafile copy
input datafile copy RECID=1 STAMP=1219074209 file name=/u01/app/oracle/oradata/ORCL/system01.dbf
datafile 3 switched to datafile copy
input datafile copy RECID=2 STAMP=1219074209 file name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
datafile 4 switched to datafile copy
input datafile copy RECID=3 STAMP=1219074209 file name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
datafile 7 switched to datafile copy
input datafile copy RECID=4 STAMP=1219074209 file name=/u01/app/oracle/oradata/ORCL/users01.dbf
Finished Duplicate Db at 05-DEC-25

RMAN> exit


Recovery Manager complete.
[oracle@localhost ~]$ sqlplus /   as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Fri Dec 5 15:43:51 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> select name,open_mode,database_role,protection_mode from v$database;

NAME	  OPEN_MODE	       DATABASE_ROLE	PROTECTION_MODE
--------- -------------------- ---------------- --------------------
ORCL	  MOUNTED	       PHYSICAL STANDBY MAXIMUM PERFORMANCE

SQL> recover managed  standby database disconnect from session;
Media recovery complete.
SQL>  recover managed  standby database cancel;
Media recovery complete.
SQL> alter database open
  2  ;

Database altered.

SQL> recover managed  standby database disconnect from session;
Media recovery complete.
SQL> select name,open_mode,database_role,protection_mode from v$database;

NAME	  OPEN_MODE	       DATABASE_ROLE	PROTECTION_MODE
--------- -------------------- ---------------- --------------------
ORCL	  READ ONLY WITH APPLY PHYSICAL STANDBY MAXIMUM PERFORMANCE

SQL> select max(sequence#) from v$archived_log;

MAX(SEQUENCE#)
--------------
	    12

SQL></pre>

<img width="770" height="637" alt="d1" src="https://github.com/user-attachments/assets/d162b1f2-144a-4846-9413-f1122df5e47b" />
<img width="769" height="629" alt="d2" src="https://github.com/user-attachments/assets/b287a70b-966e-46ff-8f22-5ff91347e812" />
<img width="772" height="633" alt="d3" src="https://github.com/user-attachments/assets/90d9ec6a-0c39-4f5a-89c5-7bff527c5e77" />
<img width="774" height="624" alt="d4" src="https://github.com/user-attachments/assets/6e3f8e93-917c-4376-bea3-2aa9f3bc4ad2" />


# how redo apply on standby db 

> primary db 
<pre>[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus scott/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Fri Dec 5 15:49:31 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Last Successful login time: Fri Dec 05 2025 15:48:05 +05:30

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> set lin 200 pages 200
SQL> select * from emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.

SQL> create table t1(ID number);

Table created.

SQL> desc t1;
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 ID															    NUMBER

SQL> insert into t1 values(1);

1 row created.

SQL> /

1 row created.

SQL> /

1 row created.

SQL> /

1 row created.

SQL> /

1 row created.

SQL> //

1 row created.

SQL> /

1 row created.

SQL> //

1 row created.

SQL> /

1 row created.

SQL> commit;

Commit complete.

SQL> select * from t1;

	ID
----------
	 1
	 1
	 1
	 1
	 1
	 1
	 1
	 1
	 1

9 rows selected.

SQL></pre>


> standby db 

<pre>[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcls
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus scott/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Fri Dec 5 15:50:24 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Last Successful login time: Fri Dec 05 2025 15:49:31 +05:30

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> set lin 200 pages 200
SQL> select * from emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.

SQL> desc t1;
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 ID															    NUMBER

SQL> select * from t1;

	ID
----------
	 1
	 1
	 1
	 1
	 1
	 1
	 1
	 1
	 1

9 rows selected.

SQL></pre>


































