# Demo Oracle to EDB AS migration

## Summary:
Data Flow:

oracle (source) --> xdb publisher --> xdb replication server -->  xdb subscriber  --> edb database (target)

Target: minimize downtime

Using xdb replication server, use MTK (migration tool kit) to import all other schema's objects 


## Preparation:

### install required pkgs:
<pre>
dnf install -y libaio-devel sysstat wget elinks bzip2 perl compat-openssl10 policycoreutils-python-utils ksh libnsl make gcc bzip2 unzip java-1.8.0-openjdk
</pre> 


### disable fw
<pre>
systemctl stop firewalld
systemctl disable firewalld
</pre>


### download oracle pkgs:
<pre>
wget https://yum.oracle.com/repo/OracleLinux/OL8/appstream/x86_64/getPackage/oracle-database-preinstall-21c-1.0-1.el8.x86_64.rpm
wget https://download.oracle.com/otn-pub/otn_software/db-express/oracle-database-xe-21c-1.0-1.ol8.x86_64.rpm
</pre>

### download hr sample schema:
see ERD at: https://i.stack.imgur.com/RbULW.png

<pre>
su - oracle
cd /home/oracle
wget https://github.com/bbrumm/oracle_sample/archive/refs/heads/main.zip
</pre>

### install oracle XE
<pre>
rpm -ivh oracle-database-preinstall-21c-1.0-1.el8.x86_64.rpm
rpm -ivh oracle-database-xe-21c-1.0-1.ol8.x86_64.rpm
</pre>

### Create oracle database
#### create oradata dir
<pre>
mkdir /home/oracle/oradata
chown -R oracle:oinstall /home/oracle/oradata
</pre>

#### modify oracle config
<pre>
cp /etc/sysconfig/oracle-xe-21c.conf /etc/sysconfig/oracle-xe-21c.conf.ori
sed -i 's/LISTENER_PORT=/LISTENER_PORT=1521/g' /etc/sysconfig/oracle-xe-21c.conf
sed -i 's/DBFILE_DEST=/DBFILE_DEST=\/home\/oracle\/oradata/g' /etc/sysconfig/oracle-xe-21c.conf
sed -i 's/DB_DOMAIN=/DB_DOMAIN=demo/g' /etc/sysconfig/oracle-xe-21c.conf
diff /etc/sysconfig/oracle-xe-21c.conf /etc/sysconfig/oracle-xe-21c.conf.ori
</pre>

#### configure oracle as root:
<pre>
/etc/init.d/oracle-xe-21c configure
</pre>

#### output something like this, password is oracle_4U
<pre>
be used for SYS, SYSTEM and PDBADMIN accounts: oracle_4U
Confirm the password: oracle_4U
Database Information:
-------------------------
Global Database Name:XE.demo
System Identifier(SID):XE
Pluggable database: pgdev/XEPDB1
Multitenant container database: pgdev
Use https://localhost:5500/em to access Oracle Enterprise Manager for Oracle Database XE
</pre>


#### create oracle profile
<pre>
su - oracle
echo "export ORACLE_HOME=/opt/oracle/product/21c/dbhomeXE" >> .xe
echo "export ORACLE_SID=XE" >> .xe
echo "export PDB_NAME=XEPDB1" >> .xe
echo "export PATH=$ORACLE_HOME/bin:$PATH" >> .xe
echo "alias sq='sqlplus / as sysdba'" >> .xe
</pre>

### Deploy sample schema
#### Prepare sample schema script
<pre>
. .xe
unzip main.zip
mv '01 account.sql' 01.sql
mv '02 create tables.sql' 02.sql
mv '03 populate tables.sql' 03.sql
mv '04 others.sql' 04.sql
sed -i 's/ORCLPDB1/XEPDB1/g' 01.sql
</pre>

#### Deploy sample schema
<pre>
sq
alter session set container=XEPDB1;
@01.sql
exit

sqlplus hr/hrpass@//localhost:1521/XEPDB1.demo
@02.sql
@03.sql
@04.sql
exit
</pre>

#### Grant privileges needed by xdb replication server
<pre>
sq
show pdbs
alter session set container=XEPDB1;
grant connect,resource,create trigger,create job to hr;
exit
</pre>


### Install, configure, prepare edb :
#### login to EDB portal, get token to enable dnf/yum
<pre>
curl -1sLf 'https://downloads.enterprisedb.com/XYZXYZTOKEN/enterprise/setup.rpm.sh' | sudo -E bash
sudo dnf -y install edb-jdbc.x86_64 edb-migrationtoolkit edb-as14-server edb-xdb edb-livecompare
</pre>

#### Initialize the database cluster
<pre>
PGSETUP_INITDB_OPTIONS="-E UTF-8" /usr/edb/as14/bin/edb-as-14-setup initdb
</pre>

#### Start the database cluster
<pre>
systemctl start edb-as-14
systemctl enable edb-as-14
</pre>

#### prepare database
<pre>
su - enterprisedb
psql edb
create user output ENCRYPTED PASSWORD  'outputpg';
create database output owner output;
create user hr ENCRYPTED PASSWORD  'hrpasspg';
create database hr owner hr;
\q
</pre>


#### Edit pg_hba.conf file
<pre>
vi /var/lib/edb/as14/data/pg_hba.conf

host    all             all             127.0.0.1/32            scram-sha-256
host    all             all             0.0.0.0/0            scram-sha-256
#host    all             all             127.0.0.1/32            ident

</pre>


#### Apply new pg_hba
<pre>
psql edb
select pg_reload_conf();
select * from pg_hba_file_rules ;
\q
</pre> 


#### Create hr schema, ensure schema hr in search path on user hr
<pre>
psql "host=127.0.0.1 port=5444 user=hr dbname=hr password=hrpasspg"
create schema hr;
ALTER ROLE hr SET search_path TO hr, public;
\q
</pre>

### prepare migration toolkit config
<pre>
su -
cp /opt/oracle/product/21c/dbhomeXE/jdbc/lib/ojdbc8.jar /usr/edb/migrationtoolkit/lib/
chmod 644 /usr/edb/migrationtoolkit/lib/ojdbc8.jar


vi /usr/edb/migrationtoolkit/etc/toolkit.properties

SRC_DB_URL=jdbc:oracle:thin:@localhost:1521/XEPDB1.demo
SRC_DB_USER=hr
SRC_DB_PASSWORD=hrpass

TARGET_DB_URL=jdbc:edb://localhost:5444/hr
TARGET_DB_USER=hr
TARGET_DB_PASSWORD=hrpasspg
</pre>


### prepare xdb replication server
<pre>
cp /opt/oracle/product/21c/dbhomeXE/jdbc/lib/ojdbc8.jar /usr/edb/xdb/lib/jdbc/
cp /opt/oracle/product/21c/dbhomeXE/jdbc/lib/ojdbc8.jar /usr/lib/jvm/jre/lib/ext
chmod 644 /usr/edb/xdb/lib/jdbc/ojdbc8.jar
chmod 644 /usr/lib/jvm/jre/lib/ext/ojdbc8.jar

cd /home
java -jar /usr/edb/xdb/bin/edb-repcli.jar -version
</pre>

#### create new password
<pre>
echo "oracle" > passfile
java -jar /usr/edb/xdb/bin/edb-repcli.jar -encrypt -input passfile -output passfile-encrypted
cat passfile-encrypted
deIuKoLKPi4=
</pre>

#### modify config file, using new password
<pre>
vi /etc/edb-repl.conf

admin_user=admin
admin_password=deIuKoLKPi4=
</pre>


### prepare livecompare:
<pre>
su -
pip3 install --user cx_Oracle --upgrade
cp /etc/livecompare/template_basic.ini /home/my_project.ini

vi /home/my_project.ini

[General Settings]
logical_replication_mode = off
max_parallel_workers = 4
oracle_user_tables_only = on
oracle_ignore_unsortable = on
column_intersection = on
force_collate = C
difference_tie_breakers = oracle
schema_qualified_table_names = off


[Oracle Connection]
technology = oracle
host = localhost
port = 1521
service = XEPDB1.demo
user = hr
password = hrpass


[Postgres Connection]
technology = postgresql
dsn = host=127.0.0.1 port=5444 user=hr dbname=hr password=hrpasspg
start_query = SET search_path = hr, public


[Output Connection]
dsn = host=127.0.0.1 port=5444 user=output dbname=output password=outputpg


[Table Filter]
schemas = schema_name = 'hr'

</pre>

### Create required .sql scripts 
#### Create .sql script to check trigger
<pre>
vi check_trigger.sql

SELECT pg_namespace.nspname, pg_class.relname, pg_trigger.tgname, pg_trigger.tgenabled, pg_trigger.tgctype, pg_trigger.tgdeferrable 
FROM pg_trigger
JOIN pg_class ON pg_trigger.tgrelid = pg_class.oid
JOIN pg_namespace ON pg_namespace.oid = pg_class.relnamespace
where pg_trigger.tgisinternal='f';
</pre>

#### Create .sql script to generate disable trigger
<pre>
vi gen_disable_trigger.sql

SELECT 'alter table '||pg_namespace.nspname||'.'||pg_class.relname||' disable trigger '||pg_trigger.tgname|| ';' 
FROM pg_trigger
JOIN pg_class ON pg_trigger.tgrelid = pg_class.oid
JOIN pg_namespace ON pg_namespace.oid = pg_class.relnamespace
WHERE pg_trigger.tgisinternal='f' and pg_trigger.tgenabled <> 'D'
;
</pre>

#### Create .sql script to generate enable trigger
<pre>
vi gen_enable_trigger.sql

SELECT 'alter table '||pg_namespace.nspname||'.'||pg_class.relname||' enable trigger '||pg_trigger.tgname|| ';' 
FROM pg_trigger
JOIN pg_class ON pg_trigger.tgrelid = pg_class.oid
JOIN pg_namespace ON pg_namespace.oid = pg_class.relnamespace
WHERE pg_trigger.tgisinternal='f' and pg_trigger.tgenabled <> 'D'
;
</pre>


## Migration steps:

### start publication and subscription daemon
<pre>
/usr/edb/xdb/bin/runPubServer.sh &
/usr/edb/xdb/bin/runSubServer.sh &
</pre>


### start xdb replication console GUI
<pre>
/usr/edb/xdb/bin/runRepConsole.sh 
</pre>

follow GUI wizards: create pub, sub, snapshot, sync

https://github.com/ujangja/demo_mig_oracle_to_edb/blob/main/xdb-gui.pdf


### execute MTK; add all other schema objects
<pre>
export JAVA_HOME=/usr/lib/jvm/jre-1.8.0-openjdk
export PATH=$JAVA_HOME/bin:$PATH
/usr/edb/migrationtoolkit/bin/runMTK.sh -help
</pre>

#### we use xdb replication to reduce downtime, so import all other schema objects 
<pre>
/usr/edb/migrationtoolkit/bin/runMTK.sh -verbose on -schemaOnly -dropSchema false \
-tables COUNTRIES,DEPARTMENTS,EMPLOYEES,JOBS,JOB_HISTORY,LOCATIONS,REGIONS \
-triggers -allViews -allProcs -allFuncs -allPackages -allSequences -allDBLinks \
-allSynonyms -allPublicSynonyms -allPrivateSynonyms -allQueues HR
</pre>

#### check, generate disable trigger .sql script on target postgresql
<pre> 
psql "host=127.0.0.1 port=5444 user=hr dbname=hr password=hrpasspg"
\i check_trigger.sql

\! rm -f disable_trigger.sql
\t
\o disable_trigger.sql
\i gen_disable_trigger.sql
\! cat disable_trigger.sql

\! rm -f enable_trigger.sql
\o enable_trigger.sql
\i gen_enable_trigger.sql
\! cat enable_trigger.sql\
\q
</pre>


#### disable trigger on target postgresql
<pre>
psql "host=127.0.0.1 port=5444 user=hr dbname=hr password=hrpasspg"
\i disable_trigger.sql
\q
</pre>


#### verify trigger has been disabled
<pre>
psql "host=127.0.0.1 port=5444 user=hr dbname=hr password=hrpasspg"
\i check_trigger.sql
</pre>


### simulate add new data
<pre>
su - oracle
. .xe
sqlplus hr/hrpass@//localhost:1521/XEPDB1.demo

delete from departments where DEPARTMENT_ID in (280,290);
commit;

insert into departments values(280,'zzz',null,1700);
insert into departments values(290,'yyyy',null,1700);
commit;
</pre>


#### check at oracle (source):
<pre>
SELECT * FROM hr.departments e order by 1 desc;
</pre>


#### validate, check exported data on target postgres
<pre>
psql "host=127.0.0.1 port=5444 user=hr dbname=hr password=hrpasspg"
select * from departments order by 1 desc;
\q
</pre>


### validate data with livecompare:
<pre>
cd /home
export ORACLE_HOME=/opt/oracle/product/21c/dbhomeXE
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:$LD_LIBRARY_PATH
livecompare my_project.ini --compare
</pre>


#### check livecompare result
<pre>
cat ./lc_session_1/summary_20221024.out

psql "host=127.0.0.1 port=5444 user=output dbname=output password=outputpg"
select * from livecompare.vw_table_summary where session_id = 1;
\q
</pre>
