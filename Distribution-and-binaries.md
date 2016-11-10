# Distribution

You can find the latest versions of DBforBIX locations listed below:
* https://github.com/smartmarmot/DBforBIX/tree/master/dist
* http://www.smartmarmot.com/product/dbforbix/download/
or
* https://sourceforge.net/projects/dbforbix/ (deprecated)

# Technical Details
DBforBIX has been made to monitor and control every kind of principal database with just one daemon.

Points of force of this daemon are:
* Apache DBCP connection pool
* logging realized by Log4J
* Daemon implemented via Apache JSVC in order to guarantee compatibility across all the platforms
* Hyper Threading
* Superscalar (you can monitor a huge amount of databases of different kind)
* Refresh parameter while running (you don't need to restart the daemon)
* unlimited support of Zabbix servers (send the retrieved items to all Zabbix server)
* Items collision free

Pros:
You can customize connection pooling for each database with different parameters. 
This means  that  connections are reused (constantly making a new connection introduces an overhead for all databases) and when idle or dropped.
You can customize your logfile format as you see fit, so it can be parsed to/from your own software to maintain control of information gathered by DBforBIX logging and assist in error troubleshooting.
Hyper Threading: If a database is slow, it won’t impact your other databases as every job is a thread and all generated threads run independently.
DBforBIX can scale on multiple processors and is really lightweight.
You can definitively use it in your mission critical environment, since the architecture allows you to send all retrieved items to any number of Zabbix servers, without limitations.
All the Items retrieved are collision free.
e.g. Alive is a true ''common'' item that can have collision with another Item with the same name.

Here is an example of the collision problem, solved by DBforBIX automatically introducing a prefix that is always in the form of:

'''`<db type>.itemkey`'''

`<dbtype>` can be Oracle, MySQL, PostgreSQL, DB2, MSSQL and are predefined (you don't need to configure  or modify anything)

# Requirements
To use DBforBIX, you will require the following on your Zabbix Server:
* Zabbix 1.8.x Server or newer
* Java Runtime Environment 7
* DBforBIX distribution binaries

Current known successfully tested DBforBIX host platforms:
* RHEL5.X (CentOS 5.x CentOS 6 & CentOS 7)
* Windows 2008/2012 (with Java SE 1.7 & 1.8)
* HP-UX 11.31
* AIX 5.3

Currently known tested Oracle Versions:
* 9i
* 10g
* 10.2
* 11G

Currently known tested PostgreSQL Versions:
* 8.3
* 8.4
* 9.0

Currently known tested MySQL Versions:
* 5.x

Currently known tested SQLServer Versions:
* 2005
* 2000


'''IMPORTANT'''
You do NOT need to install any client of any kind for DBforBIX to work.
You need to download and place under /lib/ directory the following library:
* db2jcc_license_cu.jar (DB2)
* db2jcc.jar (DB2)
* ojdbc6.jar (Oracle)
* jconn4d.jar (Sybase Anywhere)
* mbfjdbc2.jar (HP Allbase)

 
DBforBIX uses Java objects and connection strings to connect to the Oracle Database, and as such doesn’t require any database client to be installed on your Zabbix Server.
