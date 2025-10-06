    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.98                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Mon Oct  6 19:30:40 2025
[oracle@localhost ~]$ cat /etc/oratab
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
#
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@localhost ~]$ clear
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Oct 6 19:34:21 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1140849904 bytes
Fixed Size                  8895728 bytes
Variable Size             301989888 bytes
Database Buffers          822083584 bytes
Redo Buffers                7880704 bytes
Database mounted.
Database opened.
SQL> select name,open_mode from v$database;

NAME      OPEN_MODE
--------- --------------------
ORCL      READ WRITE

SQL> show parameter control_files;

NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
control_files                        string      /u01/app/oracle/oradata/ORCL/c
                                                 ontrol01.ctl, /u01/app/oracle/
                                                 fast_recovery_area/ORCL/contro
                                                 l02.ctl
SQL> show parameter spfile

NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
spfile                               string      /u01/app/oracle/product/19.0.0
                                                 /dbhome_1/dbs/spfileorcl.ora
SQL> desc v$tablespace
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 TS#                                                NUMBER
 NAME                                               VARCHAR2(30)
 INCLUDED_IN_DATABASE_BACKUP                        VARCHAR2(3)
 BIGFILE                                            VARCHAR2(3)
 FLASHBACK_ON                                       VARCHAR2(3)
 ENCRYPT_IN_BACKUP                                  VARCHAR2(3)
 CON_ID                                             NUMBER

SQL> select TS#,NAME, BIGFILE from v$tablespace;

       TS# NAME                           BIG
---------- ------------------------------ ---
         1 SYSAUX                         NO
         0 SYSTEM                         NO
         2 UNDOTBS1                       NO
         4 USERS                          NO
         3 TEMP                           NO
         6 SHA                            NO
         7 DEV                            NO

7 rows selected.

SQL> desc dba_users
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 USERNAME                                  NOT NULL VARCHAR2(128)
 USER_ID                                   NOT NULL NUMBER
 PASSWORD                                           VARCHAR2(4000)
 ACCOUNT_STATUS                            NOT NULL VARCHAR2(32)
 LOCK_DATE                                          DATE
 EXPIRY_DATE                                        DATE
 DEFAULT_TABLESPACE                        NOT NULL VARCHAR2(30)
 TEMPORARY_TABLESPACE                      NOT NULL VARCHAR2(30)
 LOCAL_TEMP_TABLESPACE                              VARCHAR2(30)
 CREATED                                   NOT NULL DATE
 PROFILE                                   NOT NULL VARCHAR2(128)
 INITIAL_RSRC_CONSUMER_GROUP                        VARCHAR2(128)
 EXTERNAL_NAME                                      VARCHAR2(4000)
 PASSWORD_VERSIONS                                  VARCHAR2(17)
 EDITIONS_ENABLED                                   VARCHAR2(1)
 AUTHENTICATION_TYPE                                VARCHAR2(8)
 PROXY_ONLY_CONNECT                                 VARCHAR2(1)
 COMMON                                             VARCHAR2(3)
 LAST_LOGIN                                         TIMESTAMP(9) WITH TIME ZONE
 ORACLE_MAINTAINED                                  VARCHAR2(1)
 INHERITED                                          VARCHAR2(3)
 DEFAULT_COLLATION                                  VARCHAR2(100)
 IMPLICIT                                           VARCHAR2(3)
 ALL_SHARD                                          VARCHAR2(3)
 PASSWORD_CHANGE_DATE                               DATE

SQL> select USERNAME,USER_ID,ACCOUNT_STATUS,DEFAULT_TABLESPACE from dba_users;

USERNAME
--------------------------------------------------------------------------------
   USER_ID ACCOUNT_STATUS                   DEFAULT_TABLESPACE
---------- -------------------------------- ------------------------------
SYS
         0 OPEN                             SYSTEM

SYSTEM
         9 OPEN                             SYSTEM

XS$NULL
2147483638 EXPIRED & LOCKED                 SYSTEM


USERNAME
--------------------------------------------------------------------------------
   USER_ID ACCOUNT_STATUS                   DEFAULT_TABLESPACE
---------- -------------------------------- ------------------------------
OJVMSYS
        85 LOCKED                           SYSTEM

LBACSYS
       101 LOCKED                           SYSTEM

OUTLN
        13 LOCKED                           SYSTEM


USERNAME
--------------------------------------------------------------------------------
   USER_ID ACCOUNT_STATUS                   DEFAULT_TABLESPACE
---------- -------------------------------- ------------------------------
SYS$UMF
        50 LOCKED                           SYSTEM

DBSNMP
        58 LOCKED                           SYSAUX

APPQOSSYS
        59 LOCKED                           SYSAUX


USERNAME
--------------------------------------------------------------------------------
   USER_ID ACCOUNT_STATUS                   DEFAULT_TABLESPACE
---------- -------------------------------- ------------------------------
DBSFWUSER
        37 LOCKED                           SYSAUX

GGSYS
        64 LOCKED                           SYSAUX

ANONYMOUS
        67 EXPIRED & LOCKED                 SYSAUX


USERNAME
--------------------------------------------------------------------------------
   USER_ID ACCOUNT_STATUS                   DEFAULT_TABLESPACE
---------- -------------------------------- ------------------------------
HR
       106 OPEN                             SYSAUX

CTXSYS
        87 EXPIRED & LOCKED                 SYSAUX

DVSYS
   1279990 LOCKED                           SYSAUX


USERNAME
--------------------------------------------------------------------------------
   USER_ID ACCOUNT_STATUS                   DEFAULT_TABLESPACE
---------- -------------------------------- ------------------------------
DVF
       103 LOCKED                           SYSAUX

GSMADMIN_INTERNAL
        22 LOCKED                           SYSAUX

MDSYS
        93 LOCKED                           SYSAUX


USERNAME
--------------------------------------------------------------------------------
   USER_ID ACCOUNT_STATUS                   DEFAULT_TABLESPACE
---------- -------------------------------- ------------------------------
OLAPSYS
        96 LOCKED                           SYSAUX

XDB
        66 LOCKED                           SYSAUX

WMSYS
        76 LOCKED                           SYSAUX


USERNAME
--------------------------------------------------------------------------------
   USER_ID ACCOUNT_STATUS                   DEFAULT_TABLESPACE
---------- -------------------------------- ------------------------------
GSMCATUSER
        63 LOCKED                           USERS

MDDATA
        99 LOCKED                           USERS

SYSBACKUP
2147483617 LOCKED                           USERS


USERNAME
--------------------------------------------------------------------------------
   USER_ID ACCOUNT_STATUS                   DEFAULT_TABLESPACE
---------- -------------------------------- ------------------------------
REMOTE_SCHEDULER_AGENT
        36 LOCKED                           USERS

GSMUSER
        23 LOCKED                           USERS

SYSRAC
2147483620 LOCKED                           USERS


USERNAME
--------------------------------------------------------------------------------
   USER_ID ACCOUNT_STATUS                   DEFAULT_TABLESPACE
---------- -------------------------------- ------------------------------
GSMROOTUSER
        24 LOCKED                           USERS

SI_INFORMTN_SCHEMA
        92 LOCKED                           USERS

AUDSYS
         8 LOCKED                           USERS


USERNAME
--------------------------------------------------------------------------------
   USER_ID ACCOUNT_STATUS                   DEFAULT_TABLESPACE
---------- -------------------------------- ------------------------------
DIP
        25 LOCKED                           USERS

ORDPLUGINS
        91 LOCKED                           USERS

SYSKM
2147483619 LOCKED                           USERS


USERNAME
--------------------------------------------------------------------------------
   USER_ID ACCOUNT_STATUS                   DEFAULT_TABLESPACE
---------- -------------------------------- ------------------------------
ORDDATA
        90 LOCKED                           USERS

ORACLE_OCM
        41 LOCKED                           USERS

SCOTT
       107 OPEN                             USERS


USERNAME
--------------------------------------------------------------------------------
   USER_ID ACCOUNT_STATUS                   DEFAULT_TABLESPACE
---------- -------------------------------- ------------------------------
SYSDG
2147483618 LOCKED                           USERS

ORDSYS
        89 LOCKED                           USERS

JONNY
       108 OPEN                             SHA


39 rows selected.

SQL> col USERNAME for a15
SQL> col user_is for 9999
SQL> col  DEFAULT_TABLESPACE for a20
SQL> col ACCOUNT_STATUS for a20
SQL> /

USERNAME           USER_ID ACCOUNT_STATUS       DEFAULT_TABLESPACE
--------------- ---------- -------------------- --------------------
SYS                      0 OPEN                 SYSTEM
SYSTEM                   9 OPEN                 SYSTEM
XS$NULL         2147483638 EXPIRED & LOCKED     SYSTEM
OJVMSYS                 85 LOCKED               SYSTEM
LBACSYS                101 LOCKED               SYSTEM
OUTLN                   13 LOCKED               SYSTEM
SYS$UMF                 50 LOCKED               SYSTEM
DBSNMP                  58 LOCKED               SYSAUX
APPQOSSYS               59 LOCKED               SYSAUX
DBSFWUSER               37 LOCKED               SYSAUX
GGSYS                   64 LOCKED               SYSAUX

USERNAME           USER_ID ACCOUNT_STATUS       DEFAULT_TABLESPACE
--------------- ---------- -------------------- --------------------
ANONYMOUS               67 EXPIRED & LOCKED     SYSAUX
HR                     106 OPEN                 SYSAUX
CTXSYS                  87 EXPIRED & LOCKED     SYSAUX
DVSYS              1279990 LOCKED               SYSAUX
DVF                    103 LOCKED               SYSAUX
GSMADMIN_INTERN         22 LOCKED               SYSAUX
AL

MDSYS                   93 LOCKED               SYSAUX
OLAPSYS                 96 LOCKED               SYSAUX
XDB                     66 LOCKED               SYSAUX

USERNAME           USER_ID ACCOUNT_STATUS       DEFAULT_TABLESPACE
--------------- ---------- -------------------- --------------------
WMSYS                   76 LOCKED               SYSAUX
GSMCATUSER              63 LOCKED               USERS
MDDATA                  99 LOCKED               USERS
SYSBACKUP       2147483617 LOCKED               USERS
REMOTE_SCHEDULE         36 LOCKED               USERS
R_AGENT

GSMUSER                 23 LOCKED               USERS
SYSRAC          2147483620 LOCKED               USERS
GSMROOTUSER             24 LOCKED               USERS
SI_INFORMTN_SCH         92 LOCKED               USERS

USERNAME           USER_ID ACCOUNT_STATUS       DEFAULT_TABLESPACE
--------------- ---------- -------------------- --------------------
EMA

AUDSYS                   8 LOCKED               USERS
DIP                     25 LOCKED               USERS
ORDPLUGINS              91 LOCKED               USERS
SYSKM           2147483619 LOCKED               USERS
ORDDATA                 90 LOCKED               USERS
ORACLE_OCM              41 LOCKED               USERS
SCOTT                  107 OPEN                 USERS
SYSDG           2147483618 LOCKED               USERS
ORDSYS                  89 LOCKED               USERS

USERNAME           USER_ID ACCOUNT_STATUS       DEFAULT_TABLESPACE
--------------- ---------- -------------------- --------------------
JONNY                  108 OPEN                 SHA

39 rows selected.

SQL> create tablespace udoy datafile '/u01/app/oracle/oradata/ORCL/udoy01.dbf' size 50M;

Tablespace created.

SQL> select ts#,name,bigfile from v$tablespace;

       TS# NAME                           BIG
---------- ------------------------------ ---
         1 SYSAUX                         NO
         0 SYSTEM                         NO
         2 UNDOTBS1                       NO
         4 USERS                          NO
         3 TEMP                           NO
         6 SHA                            NO
         7 DEV                            NO
         8 UDOY                           NO

8 rows selected.

SQL> create bigfile tablespace stock datafile 'u01/app/oracle/oradata/ORCL/stock01.dbf'size 300M;
create bigfile tablespace stock datafile 'u01/app/oracle/oradata/ORCL/stock01.dbf'size 300M
*
ERROR at line 1:
ORA-01119: error in creating database file
'u01/app/oracle/oradata/ORCL/stock01.dbf'
ORA-27040: file create error, unable to create file
Linux-x86_64 Error: 2: No such file or directory
Additional information: 1


SQL> create bigfile tablespace stock datafile '/u01/app/oracle/oradata/ORCL/stock01.dbf'size 300M;

Tablespace created.

SQL> select ts#,name,bigfile from v$tablespace;

       TS# NAME                           BIG
---------- ------------------------------ ---
         1 SYSAUX                         NO
         0 SYSTEM                         NO
         2 UNDOTBS1                       NO
         4 USERS                          NO
         3 TEMP                           NO
         6 SHA                            NO
         7 DEV                            NO
         8 UDOY                           NO
         9 STOCK                          YES

9 rows selected.

SQL> conn scott/oracle
Connected.
SQL> show user
USER is "SCOTT"
SQL> select * from tab;

TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
DEPT
TABLE

EMP
TABLE

BONUS
TABLE


TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
SALGRADE
TABLE


SQL> col tname for a20
SQL> col tabtype for a20
SQL> /

TNAME                TABTYPE               CLUSTERID
-------------------- -------------------- ----------
DEPT                 TABLE
EMP                  TABLE
BONUS                TABLE
SALGRADE             TABLE

SQL> desc dept
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 DEPTNO                                    NOT NULL NUMBER(2)
 DNAME                                              VARCHAR2(14)
 LOC                                                VARCHAR2(13)

SQL> desc emp
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPNO                                     NOT NULL NUMBER(4)
 ENAME                                              VARCHAR2(10)
 JOB                                                VARCHAR2(9)
 MGR                                                NUMBER(4)
 HIREDATE                                           DATE
 SAL                                                NUMBER(7,2)
 COMM                                               NUMBER(7,2)
 DEPTNO                                             NUMBER(2)

SQL> select * from emp
  2  ;

     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7369 SMITH      CLERK           7902 17-DEC-80        800
        20

      7499 ALLEN      SALESMAN        7698 20-FEB-81       1600        300
        30

      7521 WARD       SALESMAN        7698 22-FEB-81       1250        500
        30


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7566 JONES      MANAGER         7839 02-APR-81       2975
        20

      7654 MARTIN     SALESMAN        7698 28-SEP-81       1250       1400
        30

      7698 BLAKE      MANAGER         7839 01-MAY-81       2850
        30


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7782 CLARK      MANAGER         7839 09-JUN-81       2450
        10

      7788 SCOTT      ANALYST         7566 19-APR-87       3000
        20

      7839 KING       PRESIDENT            17-NOV-81       5000
        10


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7844 TURNER     SALESMAN        7698 08-SEP-81       1500          0
        30

      7876 ADAMS      CLERK           7788 23-MAY-87       1100
        20

      7900 JAMES      CLERK           7698 03-DEC-81        950
        30


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7902 FORD       ANALYST         7566 03-DEC-81       3000
        20

      7934 MILLER     CLERK           7782 23-JAN-82       1300
        10


14 rows selected.

SQL> conn / as sysdba
Connected.
SQL> show user
USER is "SYS"
SQL> create table Paranoid
  2  (
  3  empno numner(4),
  4  empname varachar(2) not null,
  5  job varachar2(30),
  6  mgr_id number(4),
  7  hiredate date,
  8  salary number(10),
  9  comm_pct number(4),
 10  constraint prm_ky primary key (empno)
 11  );
empno numner(4),
            *
ERROR at line 3:
ORA-00907: missing right parenthesis


SQL>  create table Paranoid
  2  (
  3  empno number(4),
  4  empname varachar(2) not null,
  5  job varachar2(30),
  6  mgr_id number(4),
  7  hiredate date,
  8  salary number(10),
  9  comm_pct number(4),
 10  constraint prm_ky primary key (empno)
 11  );
empname varachar(2) not null,
                *
ERROR at line 4:
ORA-00907: missing right parenthesis


SQL>  create table Paranoid
  2  (
  3  empno number(4),
  4  empname varchar2(30) not null,
  5  job varchar2(25),
  6  mgr_id number(4),
  7  hiredate date,
  8  salary number(10),
  9  comm_pct number(4),
 10  constraint prm_ky primary key (empno)
 11  );

Table created.

SQL> desc paranoid
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPNO                                     NOT NULL NUMBER(4)
 EMPNAME                                   NOT NULL VARCHAR2(30)
 JOB                                                VARCHAR2(25)
 MGR_ID                                             NUMBER(4)
 HIREDATE                                           DATE
 SALARY                                             NUMBER(10)
 COMM_PCT                                           NUMBER(4)

SQL> insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct) values (&no,'&name',
  2  '&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct);
Enter value for no:
Enter value for name:
old   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct) values (&no,'&name',
new   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct) values (,'',
Enter value for job:
Enter value for mgr_id:
Enter value for dt:
Enter value for salary:
Enter value for comm_pct:
old   2: '&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct)
new   2: '',,to_date('','dd-mm-yyyy'),,)
insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct) values (,'',
                                                                                 *
ERROR at line 1:
ORA-00936: missing expression


SQL> alter table paranoid add deptno number(4);

Table altered.

SQL> desc paranoid
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPNO                                     NOT NULL NUMBER(4)
 EMPNAME                                   NOT NULL VARCHAR2(30)
 JOB                                                VARCHAR2(25)
 MGR_ID                                             NUMBER(4)
 HIREDATE                                           DATE
 SALARY                                             NUMBER(10)
 COMM_PCT                                           NUMBER(4)
 DEPTNO                                             NUMBER(4)

SQL> insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(&no,
  2  '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno);
Enter value for no: 100
old   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(&no,
new   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(100,
Enter value for name: Prakash
Enter value for job: Accountant
Enter value for mgr_id: 500
Enter value for dt: 12-5-2024
Enter value for salary: 5000
Enter value for comm_pct: 500
Enter value for deptno: 50
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: 'Prakash','Accountant',500,to_date('12-5-2024','dd-mm-yyyy'),5000,500,50)

1 row created.

SQL> /
Enter value for no: 101
old   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(&no,
new   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(101,
Enter value for name: Rajesh
Enter value for job: Clerk
Enter value for mgr_id: 550
Enter value for dt: 11-2-2023
Enter value for salary: 4500
Enter value for comm_pct: 450
Enter value for deptno: 55
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: 'Rajesh','Clerk',550,to_date('11-2-2023','dd-mm-yyyy'),4500,450,55)

1 row created.

SQL> /
Enter value for no: Samuel
old   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(&no,
new   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(Samuel,
Enter value for name: Samuel
Enter value for job: IT Consultant
Enter value for mgr_id: 560
Enter value for dt: 12-04-2024
Enter value for salary: 6500
Enter value for comm_pct: 650
Enter value for deptno: 60
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: 'Samuel','IT Consultant',560,to_date('12-04-2024','dd-mm-yyyy'),6500,650,60)
insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(Samuel,
                                                                                       *
ERROR at line 1:
ORA-00984: column not allowed here


SQL> /
Enter value for no: 102
old   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(&no,
new   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(102,
Enter value for name: Samuel
Enter value for job: IT Consultant
Enter value for mgr_id:  560
Enter value for dt: 12-04-2024
Enter value for salary: 6500
Enter value for comm_pct: 650
Enter value for deptno: 60
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: 'Samuel','IT Consultant', 560,to_date('12-04-2024','dd-mm-yyyy'),6500,650,60)

1 row created.

SQL> /
Enter value for no: 103
old   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(&no,
new   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(103,
Enter value for name: Ashoke
Enter value for job: Sales
Enter value for mgr_id: 565
Enter value for dt: 10-01-2022
Enter value for salary: 6000
Enter value for comm_pct: 600
Enter value for deptno: 65
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: 'Ashoke','Sales',565,to_date('10-01-2022','dd-mm-yyyy'),6000,600,65)

1 row created.

SQL> /
Enter value for no: Soumen
old   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(&no,
new   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(Soumen,
Enter value for name:
Enter value for job:
Enter value for mgr_id:
Enter value for dt:
Enter value for salary:
Enter value for comm_pct:
Enter value for deptno:
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: '','',,to_date('','dd-mm-yyyy'),,,)
'','',,to_date('','dd-mm-yyyy'),,,)
      *
ERROR at line 2:
ORA-00936: missing expression


SQL> alter table paranoid rename column empno to empid;

Table altered.

SQL> insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(&no
  2  '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno);
Enter value for no: 104
old   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(&no
new   1: insert into paranoid (empno,empname,job,mgr_id,hiredate,salary,comm_pct,deptno) values(104
Enter value for name: Soumen
Enter value for job: Marketing
Enter value for mgr_id: 562
Enter value for dt: 05-06-2024
Enter value for salary: 7000
Enter value for comm_pct: 700
Enter value for deptno: 62
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: 'Soumen','Marketing',562,to_date('05-06-2024','dd-mm-yyyy'),7000,700,62)
'Soumen','Marketing',562,to_date('05-06-2024','dd-mm-yyyy'),7000,700,62)
*
ERROR at line 2:
ORA-00917: missing comma


SQL> insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(&no,
  2  '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno);
Enter value for no: 104
old   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(&no,
new   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(104,
Enter value for name: Soumen
Enter value for job: Marketing
Enter value for mgr_id:  562
Enter value for dt: 05-06-2024
Enter value for salary:  7000
Enter value for comm_pct: 700
Enter value for deptno: 62
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: 'Soumen','Marketing', 562,to_date('05-06-2024','dd-mm-yyyy'), 7000,700,62)

1 row created.

SQL> insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(&id,
  2  '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno);
Enter value for id: 105
old   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(&id,
new   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(105,
Enter value for name: Amit
Enter value for job: Clerk
Enter value for mgr_id: 571
Enter value for dt: 22-06-2024
Enter value for salary: 5800
Enter value for comm_pct: 580
Enter value for deptno: 65
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: 'Amit','Clerk',571,to_date('22-06-2024','dd-mm-yyyy'),5800,580,65)

1 row created.

SQL> /
Enter value for id: 106
old   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(&id,
new   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(106,
Enter value for name: Aditya
Enter value for job: Sales
Enter value for mgr_id: 540
Enter value for dt: 20-10-2024
Enter value for salary: 5900
Enter value for comm_pct: 590
Enter value for deptno: 56
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: 'Aditya','Sales',540,to_date('20-10-2024','dd-mm-yyyy'),5900,590,56)

1 row created.

SQL> /
Enter value for id: 107
old   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(&id,
new   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(107,
Enter value for name: Matthew
Enter value for job: Senior Accountant
Enter value for mgr_id: 456
Enter value for dt: 21-05-2020
Enter value for salary: 9500
Enter value for comm_pct: 950
Enter value for deptno: 63
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: 'Matthew','Senior Accountant',456,to_date('21-05-2020','dd-mm-yyyy'),9500,950,63)

1 row created.

SQL> /
Enter value for id: 108
old   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(&id,
new   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(108,
Enter value for name: Stephen
Enter value for job: Data Entry
Enter value for mgr_id: 461
Enter value for dt: 21-03-2022
Enter value for salary: 5600
Enter value for comm_pct: 560
Enter value for deptno: 61
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: 'Stephen','Data Entry ',461,to_date('21-03-2022','dd-mm-yyyy'),5600,560,61)

1 row created.

SQL> 109
SP2-0226: Invalid line number
SQL> /
Enter value for id: 109
old   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(&id,
new   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(109,
Enter value for name: Arjun
Enter value for job: Manager
Enter value for mgr_id: 423
Enter value for dt: 16-08-2021
Enter value for salary: 10000
Enter value for comm_pct: 1000
Enter value for deptno: 72
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: 'Arjun','Manager',423,to_date('16-08-2021','dd-mm-yyyy'),10000,1000,72)

1 row created.

SQL> /
Enter value for id: 110
old   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(&id,
new   1: insert into paranoid (empid,empname,job,mgr_id,hiredate,salary,comm_pct,deptno)values(110,
Enter value for name: Prateek
Enter value for job: Reception
Enter value for mgr_id: 563
Enter value for dt: 12-12-2024
Enter value for salary: 4000
Enter value for comm_pct: 400
Enter value for deptno: 48
old   2: '&name','&job',&mgr_id,to_date('&dt','dd-mm-yyyy'),&salary,&comm_pct,&deptno)
new   2: 'Prateek','Reception',563,to_date('12-12-2024','dd-mm-yyyy'),4000,400,48)

1 row created.

SQL> select * from paranoid;

     EMPID EMPNAME                        JOB                           MGR_ID
---------- ------------------------------ ------------------------- ----------
HIREDATE      SALARY   COMM_PCT     DEPTNO
--------- ---------- ---------- ----------
       100 Prakash                        Accountant                       500
12-MAY-24       5000        500         50

       101 Rajesh                         Clerk                            550
11-FEB-23       4500        450         55

       102 Samuel                         IT Consultant                    560
12-APR-24       6500        650         60


     EMPID EMPNAME                        JOB                           MGR_ID
---------- ------------------------------ ------------------------- ----------
HIREDATE      SALARY   COMM_PCT     DEPTNO
--------- ---------- ---------- ----------
       103 Ashoke                         Sales                            565
10-JAN-22       6000        600         65

       104 Soumen                         Marketing                        562
05-JUN-24       7000        700         62

       105 Amit                           Clerk                            571
22-JUN-24       5800        580         65


     EMPID EMPNAME                        JOB                           MGR_ID
---------- ------------------------------ ------------------------- ----------
HIREDATE      SALARY   COMM_PCT     DEPTNO
--------- ---------- ---------- ----------
       106 Aditya                         Sales                            540
20-OCT-24       5900        590         56

       107 Matthew                        Senior Accountant                456
21-MAY-20       9500        950         63

       108 Stephen                        Data Entry                       461
21-MAR-22       5600        560         61


     EMPID EMPNAME                        JOB                           MGR_ID
---------- ------------------------------ ------------------------- ----------
HIREDATE      SALARY   COMM_PCT     DEPTNO
--------- ---------- ---------- ----------
       109 Arjun                          Manager                          423
16-AUG-21      10000       1000         72

       110 Prateek                        Reception                        563
12-DEC-24       4000        400         48


11 rows selected.

SQL> col empid for 9999
SQL> col empname for a15
SQL> col job for a15
SQL> col mgr_id for 9999
SQL> col hiredate for 999999
SQL> col salary for 99999
SQL> col comm_pct for 99999
SQL> col deptno for 99999
SQL> set line 200 pages 200
SQL> /

EMPID EMPNAME         JOB             MGR_ID HIREDATE  SALARY COMM_PCT DEPTNO
----- --------------- --------------- ------ --------- ------ -------- ------
  100 Prakash         Accountant         500 12-MAY-24   5000      500     50
  101 Rajesh          Clerk              550 11-FEB-23   4500      450     55
  102 Samuel          IT Consultant      560 12-APR-24   6500      650     60
  103 Ashoke          Sales              565 10-JAN-22   6000      600     65
  104 Soumen          Marketing          562 05-JUN-24   7000      700     62
  105 Amit            Clerk              571 22-JUN-24   5800      580     65
  106 Aditya          Sales              540 20-OCT-24   5900      590     56
  107 Matthew         Senior Accounta    456 21-MAY-20   9500      950     63
                      nt

  108 Stephen         Data Entry         461 21-MAR-22   5600      560     61
  109 Arjun           Manager            423 16-AUG-21  10000     1000     72
  110 Prateek         Reception          563 12-DEC-24   4000      400     48

11 rows selected.

SQL> select username from dba_users;

USERNAME
---------------
SYS
SYSTEM
XS$NULL
OJVMSYS
LBACSYS
OUTLN
SYS$UMF
DBSNMP
APPQOSSYS
DBSFWUSER
GGSYS
ANONYMOUS
HR
CTXSYS
DVSYS
DVF
GSMADMIN_INTERN
AL

MDSYS
OLAPSYS
XDB
WMSYS
GSMCATUSER
MDDATA
SYSBACKUP
REMOTE_SCHEDULE
R_AGENT

GSMUSER
SYSRAC
GSMROOTUSER
SI_INFORMTN_SCH
EMA

AUDSYS
DIP
ORDPLUGINS
SYSKM
ORDDATA
ORACLE_OCM
SCOTT
SYSDG
ORDSYS
JONNY

39 rows selected.

SQL> create user anirban identified by oracle;

User created.

SQL> grant create seesion,create table,create view to anirban;
grant create seesion,create table,create view to anirban
      *
ERROR at line 1:
ORA-00990: missing or invalid privilege


SQL> grant create session,create table,create view to anirban;

Grant succeeded.

SQL> grant select,update,insert,delete on paranoid to anirban;

Grant succeeded.


TERMINAL 2 

login as: oracle
oracle@192.168.31.98's password:
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.1 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.98                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Mon Oct  6 19:32:01 2025 from anirbanbasak.lan
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus anirban/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Oct 6 20:47:11 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> select * from sys.paranoid;

     EMPID EMPNAME                        JOB                           MGR_ID
---------- ------------------------------ ------------------------- ----------
HIREDATE      SALARY   COMM_PCT     DEPTNO
--------- ---------- ---------- ----------
       100 Prakash                        Accountant                       500
12-MAY-24       5000        500         50

       101 Rajesh                         Clerk                            550
11-FEB-23       4500        450         55

       102 Samuel                         IT Consultant                    560
12-APR-24       6500        650         60


     EMPID EMPNAME                        JOB                           MGR_ID
---------- ------------------------------ ------------------------- ----------
HIREDATE      SALARY   COMM_PCT     DEPTNO
--------- ---------- ---------- ----------
       103 Ashoke                         Sales                            565
10-JAN-22       6000        600         65

       104 Soumen                         Marketing                        562
05-JUN-24       7000        700         62

       105 Amit                           Clerk                            571
22-JUN-24       5800        580         65


     EMPID EMPNAME                        JOB                           MGR_ID
---------- ------------------------------ ------------------------- ----------
HIREDATE      SALARY   COMM_PCT     DEPTNO
--------- ---------- ---------- ----------
       106 Aditya                         Sales                            540
20-OCT-24       5900        590         56

       107 Matthew                        Senior Accountant                456
21-MAY-20       9500        950         63

       108 Stephen                        Data Entry                       461
21-MAR-22       5600        560         61


     EMPID EMPNAME                        JOB                           MGR_ID
---------- ------------------------------ ------------------------- ----------
HIREDATE      SALARY   COMM_PCT     DEPTNO
--------- ---------- ---------- ----------
       109 Arjun                          Manager                          423
16-AUG-21      10000       1000         72

       110 Prateek                        Reception                        563
12-DEC-24       4000        400         48


11 rows selected.

SQL> SQL> col empid for 9999
SQL> col empname for a15
SQL> col job for a15
SQL> col mgr_id for 9999
SQL> col hiredate for 999999
SQL> col salary for 99999
SQL> col comm_pct for 99999
SQL> col deptno for 99999
SQL> set line 200 pages 200
SQL> /
SP2-0734: unknown command beginning "SQL> col e..." - rest of line ignored.
SQL> SP2-0734: unknown command beginning "SQL> col e..." - rest of line ignored.
SQL> SP2-0734: unknown command beginning "SQL> col j..." - rest of line ignored.
SQL> SP2-0734: unknown command beginning "SQL> col m..." - rest of line ignored.
SP2-0044: For a list of known commands enter HELP
and to leave enter EXIT.
SQL> SP2-0734: unknown command beginning "SQL> col h..." - rest of line ignored.
SQL> SP2-0734: unknown command beginning "SQL> col s..." - rest of line ignored.
SQL> SP2-0734: unknown command beginning "SQL> col c..." - rest of line ignored.
SQL> SP2-0734: unknown command beginning "SQL> col d..." - rest of line ignored.
SP2-0044: For a list of known commands enter HELP
and to leave enter EXIT.
SQL> SP2-0734: unknown command beginning "SQL> set l..." - rest of line ignored.
SQL> SP2-0042: unknown command "SQL> /" - rest of line ignored.
SQL> col empid for 9999
SQL>  col empname for a15
SQL> col job for a15
SQL> col mgr_id for 9999
SQL> col hiredate for 999999
SQL> col salary for 99999
SQL> col comm_pct for 99999
SQL> col deptno for 99999
SQL> set line 200 pages 200
SQL> /

EMPID EMPNAME         JOB             MGR_ID HIREDATE  SALARY COMM_PCT DEPTNO
----- --------------- --------------- ------ --------- ------ -------- ------
  100 Prakash         Accountant         500 12-MAY-24   5000      500     50
  101 Rajesh          Clerk              550 11-FEB-23   4500      450     55
  102 Samuel          IT Consultant      560 12-APR-24   6500      650     60
  103 Ashoke          Sales              565 10-JAN-22   6000      600     65
  104 Soumen          Marketing          562 05-JUN-24   7000      700     62
  105 Amit            Clerk              571 22-JUN-24   5800      580     65
  106 Aditya          Sales              540 20-OCT-24   5900      590     56
  107 Matthew         Senior Accounta    456 21-MAY-20   9500      950     63
                      nt

  108 Stephen         Data Entry         461 21-MAR-22   5600      560     61
  109 Arjun           Manager            423 16-AUG-21  10000     1000     72
  110 Prateek         Reception          563 12-DEC-24   4000      400     48

11 rows selected.

SQL> show user
USER is "ANIRBAN"




