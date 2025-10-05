USER MANAGEMNET:

_**TO FIND OUT IN WHICH TABLESPACE WHAT AMOUNT OF TABLESPACE IS USED AND HOW MUCH SPACE IS FREE:**_

SQL> select e.tablespace_name,e.totalspace-d.freespace "used in MB",d.freespace "Free in MB",e.totalspace "Total in MB" from (select tablespace_name,sum(bytes)/1024/1024 Totalspace from dba_data_files group
  2  by tablespace_name) e,(select tablespace_name,sum(bytes)/1024/1024 freespace from dba_free_space
  3  group by tablespace_name) d where e.tablespace_name=d.tablespace_name;

TABLESPACE_NAME used in MB Free in MB Total in MB
--------------- ---------- ---------- -----------
SYSTEM		    906.25	 3.75	      910
SYSAUX		   562.375     37.625	      600
UNDOTBS1	     41.25     298.75	      340
STOCK		   67.9375   132.0625	      200
DEV			 3	   57	       60
USERS			 3	    2		5

6 rows selected.

FOR CREATING USER LETS CREATE A TABLESPACE FISRT:

SQL> create tablespace udoy datafile '/u01/app/oracle/oradata/PROD/udoy01.dbf' size 30M;

Tablespace created.

_**NOW TO CREATE USER:**_

SQL> create user anirban identified by oracle;

User created.

TO CHECK AND VERIFY:

SQL> select username ,default_tablespace from dba_users;

USERNAME	DEFAULT_TABLESPACE
--------------- ------------------------------
SYS		SYSTEM
SYSTEM		SYSTEM
XS$NULL 	SYSTEM
OJVMSYS 	SYSTEM
LBACSYS 	SYSTEM
OUTLN		SYSTEM
SYS$UMF 	SYSTEM
DBSNMP		SYSAUX
APPQOSSYS	SYSAUX
DBSFWUSER	SYSAUX
GGSYS		SYSAUX
ANONYMOUS	SYSAUX
HR		SYSAUX
CTXSYS		SYSAUX
DVSYS		SYSAUX
DVF		SYSAUX
GSMADMIN_INTERN SYSAUX
AL

MDSYS		SYSAUX
OLAPSYS 	SYSAUX
XDB		SYSAUX
WMSYS		SYSAUX
GSMCATUSER	USERS
MDDATA		USERS
SYSBACKUP	USERS
REMOTE_SCHEDULE USERS
R_AGENT

GSMUSER 	USERS
SYSRAC		USERS
GSMROOTUSER	USERS
SI_INFORMTN_SCH USERS
EMA

AUDSYS		USERS
DIP		USERS
ORDPLUGINS	USERS
_**ANIRBAN 	USERS**_
SYSKM		USERS
ORDDATA 	USERS
ORACLE_OCM	USERS
SCOTT		USERS
SYSDG		USERS
ORDSYS		USERS

39 rows selected.

SQL> desc dba_users
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 USERNAME												   NOT NULL VARCHAR2(128)
 USER_ID												   NOT NULL NUMBER
 PASSWORD												    VARCHAR2(4000)
 ACCOUNT_STATUS 											   NOT NULL VARCHAR2(32)
 LOCK_DATE												    DATE
 EXPIRY_DATE												    DATE
 DEFAULT_TABLESPACE											   NOT NULL VARCHAR2(30)
 TEMPORARY_TABLESPACE											   NOT NULL VARCHAR2(30)
 LOCAL_TEMP_TABLESPACE											    VARCHAR2(30)
 CREATED												   NOT NULL DATE
 PROFILE												   NOT NULL VARCHAR2(128)
 INITIAL_RSRC_CONSUMER_GROUP										    VARCHAR2(128)
 EXTERNAL_NAME												    VARCHAR2(4000)
 PASSWORD_VERSIONS											    VARCHAR2(17)
 EDITIONS_ENABLED											    VARCHAR2(1)
 AUTHENTICATION_TYPE											    VARCHAR2(8)
 PROXY_ONLY_CONNECT											    VARCHAR2(1)
 COMMON 												    VARCHAR2(3)
 LAST_LOGIN												    TIMESTAMP(9) WITH TIME ZONE
 ORACLE_MAINTAINED											    VARCHAR2(1)
 INHERITED												    VARCHAR2(3)
 DEFAULT_COLLATION											    VARCHAR2(100)
 IMPLICIT												    VARCHAR2(3)
 ALL_SHARD												    VARCHAR2(3)
 PASSWORD_CHANGE_DATE											    DATE

NOW TO UNLOCK THE ACCOUNT OF USER ANIRBAN


SQL> alter user anirban identified by oracle account unlock;

User altered.

NOW HOW THE USER CAN LOGIN TO THE DATABASE:

[oracle@localhost PROD]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost PROD]$ sqlplus anirban/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Oct 5 17:51:32 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

ERROR:
ORA-01045: user ANIRBAN lacks CREATE SESSION privilege; logon denied


Enter user-name: 

_**IT IS NOT ALLOWING USER ANIRBAN TO LOG IN SINCE USER ANITBAN DOESNT HAVE THE PRIVILEGE TO CREATE SESSION AND LOGIN:**_

_**THERE ARE TWO TYPES OF PRIVILGES THAT ARE BEING GRANTED TO ANY END USER BY DBA S AS SYS USERS****

_**1.SYSTEM PRIVILEGE**_
_**2.OBJECT PRIVILEGE**_

_**ALL PRIVILEGES THAT ARSQL> grant create session,create table,create view to anirban;

SQL> grant create session,create table,create view to anirban;

Grant succeeded.

Enter user-name: anirban
Enter password: 

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

NOW USER ANIRBAN IS ABLE TO LOGIN TO THE TERMINAL TO CREATE SESSION


SQL> show user
USER is "ANIRBAN"

NOW TO SEE THE SYSTEM PRIVILEGES ASSIGENED TO USER ANIRBAN/OR ANY USER THERE IS A VIEW CALLED DBA_SYS_PRIVS:


SQL> desc dba_sys_privs
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 GRANTEE												    VARCHAR2(128)
 PRIVILEGE												    VARCHAR2(40)
 ADMIN_OPTION												    VARCHAR2(3)
 COMMON 												    VARCHAR2(3)
 INHERITED												    VARCHAR2(3)

SQL> col privilege for a20
SQL> col grantee for a20
SQL> select grantee,privilege from dba_sys_privs where grantee like 'ANIRBAN';

GRANTEE 	     PRIVILEGE
-------------------- --------------------
ANIRBAN 	     CREATE VIEW
ANIRBAN 	     CREATE SESSION
ANIRBAN 	     CREATE TABLE

_**TO REVOKE ANY PRIVILEGE FROM USER ANIRBAN/ANY USER**_:

SQL> revoke create view from anirban;

Revoke succeeded.

SQL> select grantee,privilege from dba_sys_privs where grantee like 'ANIRBAN';

GRANTEE 	     PRIVILEGE
-------------------- --------------------
ANIRBAN 	     CREATE SESSION
ANIRBAN 	     CREATE TABLE


SQL> show user
USER is "ANIRBAN"

SQL> create table tab1
  2  (
  3  id number(4),
  4  name varchar2(10)
  5  );

Table created.

SQL> col tname for a15
SQL> select * from tab;

TNAME		TABTYPE        CLUSTERID
--------------- ------------- ----------
TAB1		TABLE

SQL> alter user anirban quota 20M on users;

User altered.

SQL> insert into tab1(id,name)values(3,'babai');

1 row created.

SQL> select * from tab1;

	ID NAME
---------- ----------
	 3 babai

SQL> grant all privileges to anirban;

Grant succeeded.

SQL> select grantee,privilege from dba_sys_privs where grantee like 'ANIRBAN';

GRANTEE 	     PRIVILEGE
-------------------- --------------------
ANIRBAN 	     ALTER ANY CUBE BUILD
		      PROCESS

ANIRBAN 	     SELECT ANY MEASURE F
		     OLDER

ANIRBAN 	     USE ANY SQL TRANSLAT
		     ION PROFILE

ANIRBAN 	     UPDATE ANY CUBE BUIL
		     D PROCESS

ANIRBAN 	     SELECT ANY CUBE DIME
		     NSION

ANIRBAN 	     INSERT ANY CUBE DIME
		     NSION

ANIRBAN 	     CREATE ANY ASSEMBLY
ANIRBAN 	     CREATE ASSEMBLY
ANIRBAN 	     EXECUTE ANY PROGRAM
ANIRBAN 	     EXECUTE ANY RULE
ANIRBAN 	     CREATE ANY RULE
ANIRBAN 	     CREATE ANY OUTLINE
ANIRBAN 	     EXECUTE ANY OPERATOR
ANIRBAN 	     ALTER ANY TRIGGER
ANIRBAN 	     ALTER ANY ROLE
ANIRBAN 	     DROP ANY ROLE
ANIRBAN 	     DROP PUBLIC DATABASE
		      LINK

ANIRBAN 	     DROP ANY VIEW
ANIRBAN 	     DROP ANY CLUSTER
ANIRBAN 	     REDEFINE ANY TABLE
ANIRBAN 	     DROP USER
ANIRBAN 	     ALTER USER
ANIRBAN 	     ALTER ANY MEASURE FO
		     LDER

ANIRBAN 	     ALTER ANY SQL TRANSL
		     ATION PROFILE

ANIRBAN 	     CREATE CUBE BUILD PR
		     OCESS

ANIRBAN 	     DROP ANY MEASURE FOL
		     DER

ANIRBAN 	     DROP ANY CUBE
ANIRBAN 	     SELECT ANY MINING MO
		     DEL

ANIRBAN 	     CREATE ANY EDITION
ANIRBAN 	     CHANGE NOTIFICATION
ANIRBAN 	     READ ANY FILE GROUP
ANIRBAN 	     EXECUTE ANY CLASS
ANIRBAN 	     DROP ANY RULE SET
ANIRBAN 	     EXECUTE ANY EVALUATI
		     ON CONTEXT

ANIRBAN 	     DEBUG CONNECT ANY
ANIRBAN 	     CREATE ANY INDEXTYPE
ANIRBAN 	     DROP ANY LIBRARY
ANIRBAN 	     CREATE ANY LIBRARY
ANIRBAN 	     EXECUTE ANY TYPE
ANIRBAN 	     ALTER ANY MATERIALIZ
		     ED VIEW

ANIRBAN 	     CREATE PROFILE
ANIRBAN 	     DROP ANY TRIGGER
ANIRBAN 	     DROP ANY PROCEDURE
ANIRBAN 	     FORCE ANY TRANSACTIO
		     N

ANIRBAN 	     CREATE DATABASE LINK
ANIRBAN 	     CREATE VIEW
ANIRBAN 	     DROP PUBLIC SYNONYM
ANIRBAN 	     CREATE PUBLIC SYNONY
		     M

ANIRBAN 	     COMMENT ANY TABLE
ANIRBAN 	     CREATE TABLESPACE
ANIRBAN 	     CREATE SESSION
ANIRBAN 	     CREATE ANY SQL TRANS
		     LATION PROFILE

ANIRBAN 	     CREATE ANY CUBE BUIL
		     D PROCESS

ANIRBAN 	     CREATE MEASURE FOLDE
		     R

ANIRBAN 	     UPDATE ANY CUBE
ANIRBAN 	     SELECT ANY CUBE
ANIRBAN 	     ALTER ANY EDITION
ANIRBAN 	     SELECT ANY TRANSACTI
		     ON

ANIRBAN 	     EXPORT FULL DATABASE
ANIRBAN 	     CREATE EVALUATION CO
		     NTEXT

ANIRBAN 	     ON COMMIT REFRESH
ANIRBAN 	     DROP ANY CONTEXT
ANIRBAN 	     CREATE ANY CONTEXT
ANIRBAN 	     ALTER ANY DIMENSION
ANIRBAN 	     GLOBAL QUERY REWRITE
ANIRBAN 	     QUERY REWRITE
ANIRBAN 	     DROP ANY INDEXTYPE
ANIRBAN 	     EXECUTE ANY LIBRARY
ANIRBAN 	     CREATE LIBRARY
ANIRBAN 	     ALTER ANY TYPE
ANIRBAN 	     CREATE ANY TYPE
ANIRBAN 	     CREATE TYPE
ANIRBAN 	     AUDIT ANY
ANIRBAN 	     GRANT ANY ROLE
ANIRBAN 	     CREATE ANY SYNONYM
ANIRBAN 	     CREATE ANY INDEX
ANIRBAN 	     DELETE ANY TABLE
ANIRBAN 	     INSERT ANY TABLE
ANIRBAN 	     SELECT ANY TABLE
ANIRBAN 	     DROP ANY TABLE
ANIRBAN 	     DROP TABLESPACE
ANIRBAN 	     CREATE ANALYTIC VIEW
ANIRBAN 	     CREATE HIERARCHY
ANIRBAN 	     DROP ANY ATTRIBUTE D
		     IMENSION

ANIRBAN 	     ALTER ANY ATTRIBUTE
		     DIMENSION

ANIRBAN 	     ALTER LOCKDOWN PROFI
		     LE

ANIRBAN 	     CREATE SQL TRANSLATI
		     ON PROFILE

ANIRBAN 	     UPDATE ANY CUBE DIME
		     NSION

ANIRBAN 	     CREATE ANY MEASURE F
		     OLDER

ANIRBAN 	     DROP ANY CUBE DIMENS
		     ION

ANIRBAN 	     ALTER ANY CUBE DIMEN
		     SION

ANIRBAN 	     ALTER ANY ASSEMBLY
ANIRBAN 	     MANAGE ANY FILE GROU
		     P

ANIRBAN 	     CREATE ANY SQL PROFI
		     LE

ANIRBAN 	     ADMINISTER ANY SQL T
		     UNING SET

ANIRBAN 	     ALTER ANY SQL PROFIL
		     E

ANIRBAN 	     ALTER ANY RULE
ANIRBAN 	     CREATE RULE
ANIRBAN 	     GRANT ANY OBJECT PRI
		     VILEGE

ANIRBAN 	     DROP ANY OUTLINE
ANIRBAN 	     DROP ANY DIMENSION
ANIRBAN 	     CREATE ANY DIRECTORY
ANIRBAN 	     CREATE ROLE
ANIRBAN 	     SELECT ANY SEQUENCE
ANIRBAN 	     ALTER ANY SEQUENCE
ANIRBAN 	     CREATE ANY VIEW
ANIRBAN 	     CREATE SYNONYM
ANIRBAN 	     DROP ANY INDEX
ANIRBAN 	     DROP ROLLBACK SEGMEN
		     T

ANIRBAN 	     ALTER ROLLBACK SEGME
		     NT

ANIRBAN 	     CREATE ROLLBACK SEGM
		     ENT

ANIRBAN 	     MANAGE TABLESPACE
ANIRBAN 	     RESTRICTED SESSION
ANIRBAN 	     AUDIT SYSTEM
ANIRBAN 	     CREATE ATTRIBUTE DIM
		     ENSION

ANIRBAN 	     SELECT ANY CUBE BUIL
		     D PROCESS

ANIRBAN 	     USE ANY JOB RESOURCE
ANIRBAN 	     CREATE ANY CREDENTIA
		     L

GRANTEE 	     PRIVILEGE
-------------------- --------------------

ANIRBAN 	     SET CONTAINER
ANIRBAN 	     DROP ANY SQL TRANSLA
		     TION PROFILE

ANIRBAN 	     INSERT ANY MEASURE F
		     OLDER

ANIRBAN 	     CREATE CUBE
ANIRBAN 	     EXECUTE ASSEMBLY
ANIRBAN 	     DROP ANY ASSEMBLY
ANIRBAN 	     DROP ANY EDITION
ANIRBAN 	     CREATE EXTERNAL JOB
ANIRBAN 	     DROP ANY SQL PROFILE
ANIRBAN 	     ALTER ANY RULE SET
ANIRBAN 	     ALTER ANY EVALUATION
		      CONTEXT

ANIRBAN 	     DEBUG ANY PROCEDURE
ANIRBAN 	     DEBUG CONNECT SESSIO
		     N

ANIRBAN 	     RESUMABLE
ANIRBAN 	     ADMINISTER DATABASE
		     TRIGGER

ANIRBAN 	     ALTER ANY INDEXTYPE
ANIRBAN 	     CREATE INDEXTYPE
ANIRBAN 	     CREATE OPERATOR
ANIRBAN 	     ALTER ANY LIBRARY
ANIRBAN 	     ALTER RESOURCE COST
ANIRBAN 	     DROP PROFILE
ANIRBAN 	     EXECUTE ANY PROCEDUR
		     E

ANIRBAN 	     CREATE PROCEDURE
ANIRBAN 	     FORCE TRANSACTION
ANIRBAN 	     CREATE PUBLIC DATABA
		     SE LINK

ANIRBAN 	     CREATE ANY CLUSTER
ANIRBAN 	     LOCK ANY TABLE
ANIRBAN 	     BACKUP ANY TABLE
ANIRBAN 	     CREATE TABLE
ANIRBAN 	     BECOME USER
ANIRBAN 	     ALTER TABLESPACE
ANIRBAN 	     ALTER SESSION
ANIRBAN 	     ALTER SYSTEM
ANIRBAN 	     DROP ANY ANALYTIC VI
		     EW

ANIRBAN 	     CREATE ANY ATTRIBUTE
		      DIMENSION

ANIRBAN 	     READ ANY TABLE
ANIRBAN 	     CREATE PLUGGABLE DAT
		     ABASE

ANIRBAN 	     FLASHBACK ARCHIVE AD
		     MINISTER

ANIRBAN 	     EM EXPRESS CONNECT
ANIRBAN 	     ADMINISTER SQL MANAG
		     EMENT OBJECT

ANIRBAN 	     DELETE ANY MEASURE F
		     OLDER

ANIRBAN 	     CREATE JOB
ANIRBAN 	     ADVISOR
ANIRBAN 	     FLASHBACK ANY TABLE
ANIRBAN 	     DEQUEUE ANY QUEUE
ANIRBAN 	     CREATE DIMENSION
ANIRBAN 	     UNDER ANY TABLE
ANIRBAN 	     UNDER ANY VIEW
ANIRBAN 	     CREATE ANY OPERATOR
ANIRBAN 	     CREATE ANY TRIGGER
ANIRBAN 	     CREATE TRIGGER
ANIRBAN 	     ALTER ANY PROCEDURE
ANIRBAN 	     ALTER DATABASE
ANIRBAN 	     CREATE ANY SEQUENCE
ANIRBAN 	     CREATE SEQUENCE
ANIRBAN 	     ALTER ANY INDEX
ANIRBAN 	     UPDATE ANY TABLE
ANIRBAN 	     ALTER ANY TABLE
ANIRBAN 	     UNLIMITED TABLESPACE
ANIRBAN 	     DROP ANY HIERARCHY
ANIRBAN 	     ALTER ANY HIERARCHY
ANIRBAN 	     CREATE ANY HIERARCHY
ANIRBAN 	     DROP LOCKDOWN PROFIL
		     E

ANIRBAN 	     DROP ANY CUBE BUILD
		     PROCESS

ANIRBAN 	     DELETE ANY CUBE DIME
		     NSION

ANIRBAN 	     COMMENT ANY MINING M
		     ODEL

ANIRBAN 	     ALTER ANY MINING MOD
		     EL

ANIRBAN 	     DROP ANY MINING MODE
		     L

ANIRBAN 	     CREATE ANY MINING MO
		     DEL

ANIRBAN 	     EXECUTE ANY ASSEMBLY
ANIRBAN 	     ADMINISTER SQL TUNIN
		     G SET

ANIRBAN 	     CREATE ANY JOB
ANIRBAN 	     DROP ANY RULE
ANIRBAN 	     IMPORT FULL DATABASE
ANIRBAN 	     CREATE ANY RULE SET
ANIRBAN 	     DROP ANY EVALUATION
		     CONTEXT

ANIRBAN 	     ADMINISTER RESOURCE
		     MANAGER

ANIRBAN 	     ALTER ANY OUTLINE
ANIRBAN 	     MANAGE ANY QUEUE
ANIRBAN 	     CREATE ANY DIMENSION
ANIRBAN 	     ALTER ANY OPERATOR
ANIRBAN 	     UNDER ANY TYPE
ANIRBAN 	     DROP ANY TYPE
ANIRBAN 	     CREATE MATERIALIZED
		     VIEW

ANIRBAN 	     ALTER PROFILE
ANIRBAN 	     ALTER ANY CLUSTER
ANIRBAN 	     CREATE CLUSTER
ANIRBAN 	     CREATE ANY TABLE
ANIRBAN 	     ALTER ANY ANALYTIC V
		     IEW

ANIRBAN 	     CREATE ANY ANALYTIC
		     VIEW

ANIRBAN 	     LOGMINING
ANIRBAN 	     CREATE CREDENTIAL
ANIRBAN 	     CREATE LOCKDOWN PROF
		     ILE

ANIRBAN 	     CREATE ANY CUBE
ANIRBAN 	     ALTER ANY CUBE
ANIRBAN 	     CREATE ANY CUBE DIME
		     NSION

ANIRBAN 	     CREATE CUBE DIMENSIO
		     N

ANIRBAN 	     CREATE MINING MODEL
ANIRBAN 	     MANAGE FILE GROUP
ANIRBAN 	     MANAGE SCHEDULER
ANIRBAN 	     EXECUTE ANY RULE SET
ANIRBAN 	     CREATE RULE SET
ANIRBAN 	     CREATE ANY EVALUATIO
		     N CONTEXT

ANIRBAN 	     MERGE ANY VIEW
ANIRBAN 	     ENQUEUE ANY QUEUE
ANIRBAN 	     EXECUTE ANY INDEXTYP
		     E

ANIRBAN 	     DROP ANY OPERATOR
ANIRBAN 	     DROP ANY DIRECTORY
ANIRBAN 	     DROP ANY MATERIALIZE
		     D VIEW

ANIRBAN 	     CREATE ANY MATERIALI
		     ZED VIEW

ANIRBAN 	     GRANT ANY PRIVILEGE
ANIRBAN 	     ANALYZE ANY
ANIRBAN 	     CREATE ANY PROCEDURE
ANIRBAN 	     DROP ANY SEQUENCE
ANIRBAN 	     DROP ANY SYNONYM
ANIRBAN 	     CREATE USER

234 rows selected.

_**NOW IF USER ANIRBAN SHOULD BE GIVEN THE PRIVILEGE OF VIEWING THE RECORDS FROM HR USER'S DEPARTMENT TABLE THEN**_

SQL> revoke all privileges from anirban;

Revoke succeeded.

SQL> grant create session,create table,create view to anirban;

Grant succeeded.

SQL> conn anirban/oracle
Connected.
SQL> show user
USER is "ANIRBAN"
SQL> 

NOW TO GIVE PERMISSION TO GRANT ACCESS ON DEPARTMENTS TABLE OF HR USER WE HAVE TO GRANT OBJECT PTIVILEGE TO USER ANIRBAN:

SQL> grant select on hr.departments to anirban;

Grant succeeded.

SQL> select * from hr.departments;           

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	   10 Administration			    200        1700
	   20 Marketing 			    201        1800
	   30 Purchasing			    114        1700
	   40 Human Resources			    203        2400
	   50 Shipping				    121        1500
	   60 IT				    103        1400
	   70 Public Relations			    204        2700
	   80 Sales				    145        2500
	   90 Executive 			    100        1700
	  100 Finance				    108        1700
	  110 Accounting			    205        1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  120 Treasury					       1700
	  130 Corporate Tax				       1700
	  140 Control And Credit			       1700
	  150 Shareholder Services			       1700
	  160 Benefits					       1700
	  170 Manufacturing				       1700
	  180 Construction				       1700
	  190 Contracting				       1700
	  200 Operations				       1700
	  210 IT Support				       1700
	  220 NOC					       1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  230 IT Helpdesk				       1700
	  240 Government Sales				       1700
	  250 Retail Sales				       1700
	  260 Recruiting				       1700
	  270 Payroll					       1700

27 rows selected.

USER ANIRBAN CAN ONLY ACCESS TO VIEW THE RECORDS OF HR TABLE AS PER THE OBJECT PRIVILEGE GRANTED

USER ANIRBAN WONT BE ABLE TO INSERT,UPDATE,DELETE ANY RECORDS INTO OR FROM HR.DEPARTMENTS TABLE 

SQL> insert into hr.departments values (271,'IT Consultation',106,1700);
insert into hr.departments values (271,'IT Consultation',106,1700)
               *
ERROR at line 1:
ORA-01031: insufficient privileges

_**AS A DBA TO SEE THE TABLES WHICH ARE OWNED BY HR USER WE HAVE TO SEE IT FROM A VIEW NAMED DBA_OBLECTS:**_

SQL> desc dba_objects
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 OWNER													    VARCHAR2(128)
 OBJECT_NAME												    VARCHAR2(128)
 SUBOBJECT_NAME 											    VARCHAR2(128)
 OBJECT_ID												    NUMBER
 DATA_OBJECT_ID 											    NUMBER
 OBJECT_TYPE												    VARCHAR2(23)
 CREATED												    DATE
 LAST_DDL_TIME												    DATE
 TIMESTAMP												    VARCHAR2(19)
 STATUS 												    VARCHAR2(7)
 TEMPORARY												    VARCHAR2(1)
 GENERATED												    VARCHAR2(1)
 SECONDARY												    VARCHAR2(1)
 NAMESPACE												    NUMBER
 EDITION_NAME												    VARCHAR2(128)
 SHARING												    VARCHAR2(18)
 EDITIONABLE												    VARCHAR2(1)
 ORACLE_MAINTAINED											    VARCHAR2(1)
 APPLICATION												    VARCHAR2(1)
 DEFAULT_COLLATION											    VARCHAR2(100)
 DUPLICATED												    VARCHAR2(1)
 SHARDED												    VARCHAR2(1)
 CREATED_APPID												    NUMBER
 CREATED_VSNID												    NUMBER
 MODIFIED_APPID 											    NUMBER
 MODIFIED_VSNID 											    NUMBER

SQL> 

SQL> select owner,object_name,object_type from dba_objects where owner like 'HR' and object_type like
  2  'TABLE';

OWNER													 OBJECT_NAME	 OBJECT_TYPE
-------------------------------------------------------------------------------------------------------------------------------- --------------- ---------------
HR													 REGIONS	 TABLE
HR													 COUNTRIES	 TABLE
HR													 LOCATIONS	 TABLE
HR													 DEPARTMENTS	 TABLE
HR													 JOBS		 TABLE
HR													 EMPLOYEES	 TABLE
HR													 JOB_HISTORY	 TABLE

7 rows selected.

SQL> 

TO INSESRT INTO HR.DEPARTMENTS TABLE WE HAVE TO GRANT PERMISSION TO USER ANIRBAN:

SQL> grant insert,update,delete on hr.departments to anirban;

Grant succeeded.

SQL> insert into hr.departments values (271,'IT Consultation',106,1700);

1 row created.

SQL> select * from hr.departments;

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  271 IT Consultation			    106        1700
	   10 Administration			    200        1700
	   20 Marketing 			    201        1800
	   30 Purchasing			    114        1700
	   40 Human Resources			    203        2400
	   50 Shipping				    121        1500
	   60 IT				    103        1400
	   70 Public Relations			    204        2700
	   80 Sales				    145        2500
	   90 Executive 			    100        1700
	  100 Finance				    108        1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  110 Accounting			    205        1700
	  120 Treasury					       1700
	  130 Corporate Tax				       1700
	  140 Control And Credit			       1700
	  150 Shareholder Services			       1700
	  160 Benefits					       1700
	  170 Manufacturing				       1700
	  180 Construction				       1700
	  190 Contracting				       1700
	  200 Operations				       1700
	  210 IT Support				       1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  220 NOC					       1700
	  230 IT Helpdesk				       1700
	  240 Government Sales				       1700
	  250 Retail Sales				       1700
	  260 Recruiting				       1700
	  270 Payroll					       1700

28 rows selected.

SQL> commit;

Commit complete.

NOW LOGGING IN BY HR USER WE GET

[oracle@localhost PROD]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost PROD]$ sqlplus hr/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Oct 5 18:55:37 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Last Successful login time: Wed Oct 01 2025 13:48:57 +05:30

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> show user
USER is "HR"
SQL> select * from departments;

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  271 IT Consultation			    106        1700
	   10 Administration			    200        1700
	   20 Marketing 			    201        1800
	   30 Purchasing			    114        1700
	   40 Human Resources			    203        2400
	   50 Shipping				    121        1500
	   60 IT				    103        1400
	   70 Public Relations			    204        2700
	   80 Sales				    145        2500
	   90 Executive 			    100        1700
	  100 Finance				    108        1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  110 Accounting			    205        1700
	  120 Treasury					       1700
	  130 Corporate Tax				       1700
	  140 Control And Credit			       1700
	  150 Shareholder Services			       1700
	  160 Benefits					       1700
	  170 Manufacturing				       1700
	  180 Construction				       1700
	  190 Contracting				       1700
	  200 Operations				       1700
	  210 IT Support				       1700

DEPARTMENT_ID DEPARTMENT_NAME		     MANAGER_ID LOCATION_ID
------------- ------------------------------ ---------- -----------
	  220 NOC					       1700
	  230 IT Helpdesk				       1700
	  240 Government Sales				       1700
	  250 Retail Sales				       1700
	  260 Recruiting				       1700
	  270 Payroll					       1700

28 rows selected.

_**TO SEE WHAT ARE THE OBJECT PRIVILEGES ASSIGNED TO USER ANIRBAN**_

SQL> col grantee for a15
SQL> col grantor for a15
SQL> col table_name for a15
SQL> col owner for a15
SQL> col privilege for a15
SQL> select grantee,grantor,table_name,owner,privilege from dba_tab_privs where grantee like 'ANIRBAN';

GRANTEE 	GRANTOR 	TABLE_NAME	OWNER		PRIVILEGE
--------------- --------------- --------------- --------------- ---------------
ANIRBAN 	HR		DEPARTMENTS	HR		DELETE
ANIRBAN 	HR		DEPARTMENTS	HR		INSERT
ANIRBAN 	HR		DEPARTMENTS	HR		SELECT
ANIRBAN 	HR		DEPARTMENTS	HR		UPDATE

SQL> desc dba_tab_privs
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 GRANTEE												    VARCHAR2(128)
 OWNER													    VARCHAR2(128)
 TABLE_NAME												    VARCHAR2(128)
 GRANTOR												    VARCHAR2(128)
 PRIVILEGE												    VARCHAR2(40)
 GRANTABLE												    VARCHAR2(3)
 HIERARCHY												    VARCHAR2(3)
 COMMON 												    VARCHAR2(3)
 TYPE													    VARCHAR2(24)
 INHERITED												    VARCHAR2(3)


SQL> select * from dba_tab_privs where grantee like 'ANIRBAN';

GRANTEE 	OWNER		TABLE_NAME	GRANTOR 	PRIVILEGE	GRA HIE COM TYPE	     INH
--------------- --------------- --------------- --------------- --------------- --- --- --- ------------------------ ---
ANIRBAN 	HR		DEPARTMENTS	HR		DELETE		NO  NO	NO  TABLE	     NO
ANIRBAN 	HR		DEPARTMENTS	HR		INSERT		NO  NO	NO  TABLE	     NO
ANIRBAN 	HR		DEPARTMENTS	HR		SELECT		NO  NO	NO  TABLE	     NO
ANIRBAN 	HR		DEPARTMENTS	HR		UPDATE		NO  NO	NO  TABLE	     NO

_**TO CREATE AN USER UNDER THE TABLESPACE OF MY OWN CHOICE**_


SQL> create user pankaj identified by oracle default tablespace udoy quota unlimited on udoy;

User created.

TO CHECK AND VERIFY IT:

SQL> select username,default_tablespace from dba_users;

USERNAME	DEFAULT_TABLESPACE
--------------- ------------------------------
SYS		SYSTEM
SYSTEM		SYSTEM
XS$NULL 	SYSTEM
OJVMSYS 	SYSTEM
LBACSYS 	SYSTEM
OUTLN		SYSTEM
SYS$UMF 	SYSTEM
DBSNMP		SYSAUX
APPQOSSYS	SYSAUX
DBSFWUSER	SYSAUX
GGSYS		SYSAUX
ANONYMOUS	SYSAUX
HR		SYSAUX
CTXSYS		SYSAUX
DVSYS		SYSAUX
DVF		SYSAUX
GSMADMIN_INTERN SYSAUX
AL

MDSYS		SYSAUX
OLAPSYS 	SYSAUX
XDB		SYSAUX
WMSYS		SYSAUX
GSMCATUSER	USERS
MDDATA		USERS
SYSBACKUP	USERS
REMOTE_SCHEDULE USERS
R_AGENT

GSMUSER 	USERS
SYSRAC		USERS
GSMROOTUSER	USERS
SI_INFORMTN_SCH USERS
EMA

AUDSYS		USERS
DIP		USERS
ORDPLUGINS	USERS
ANIRBAN 	USERS
SYSKM		USERS
ORDDATA 	USERS
ORACLE_OCM	USERS
SCOTT		USERS
SYSDG		USERS
ORDSYS		USERS
_**PANKAJ		UDOY**_

40 rows selected.

TO GIVE PRIVILEGES TO USER PANKAJ:

SQL>  grant create session,create table,create view to pankaj;    

Grant succeeded.

[oracle@localhost PROD]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost PROD]$ sqlplus pankaj/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Oct 5 19:09:53 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

TO REVOKE PERMISSION FROM USER ANIRBAN ON HR.DEPARTMENTS TABLE

[oracle@localhost PROD]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost PROD]$ sqlplus pankaj/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Oct 5 19:09:53 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> revoke insert,update,select on hr.departments from anirban;

Revoke succeeded.


SQL> insert into hr.departments values (272,'HR ADMIN',123,1700);
insert into hr.departments values (272,'HR ADMIN',123,1700)
               *
ERROR at line 1:
ORA-01031: insufficient privileges

_**USER ANIRBAN IS UNABLE TO INSERT ANY RECORDS INTO HR.DEPARTMENTS TABLE:**_

SQL> select grantee,grantor,table_name,owner,privilege from dba_tab_privs where grantee like 'ANIRBAN';

GRANTEE 	GRANTOR 	TABLE_NAME	OWNER		PRIVILEGE
--------------- --------------- --------------- --------------- ---------------
ANIRBAN 	HR		DEPARTMENTS	HR		DELETE

SQL> revoke delete on hr.departments from anirban;

Revoke succeeded.

SQL> grant select on hr.departments to anirban;

Grant succeeded.


























































