# User Guide

## Get me up and running
The following section will guide you through the installation steps of each module.

### Prerequisites
The following software is assumed as available on the target machine. At the end of this page you can find a set of download links.

* JDK 7 
* Apache Maven (3.1.x): this is needed only if you want to build modules on your own.
* MySQL 5.5.x: this is not a strict requirement since we are using JDBC and plain standard SQL. However, provided DDL scripts have been tested on MySQL so in case there's a bit of work to do for other databases;
* Virtuoso Open-Source Edition v7.1
* Apache Tomcat 6.x or 7.x: as with the database, this is not a strict requirement because ALIADA modules are plain and standard JEE 6 modules. That means you could use your favourite Servlet Engine or Application Server (compliant with that specs level). However this guide will refer to Apache Tomcat.  

### Step 1: create database tables
DDL and in general scripts needed for having a database schema ready can be found under 

https://github.com/agazzarini/aliada-tool/tree/master/aliada/src/site/database
 
Assuming you have a database user with the right grants, execute, in order the following scripts:

[00-aliada-admin.sql](https://github.com/agazzarini/aliada-tool/tree/master/aliada/src/site/database/00-aliada-admin.sql)   
[01-aliada-rdfizer.sql](https://github.com/agazzarini/aliada-tool/tree/master/aliada/src/site/database/01-aliada-rdfizer.sql)   
[02-aliada-linksdiscovery.sql](https://github.com/agazzarini/aliada-tool/tree/master/aliada/src/site/database/02-aliada-linksdiscovery.sql)   
[03-aliada-linkeddataserver.sql](https://github.com/agazzarini/aliada-tool/tree/master/aliada/src/site/database/03-aliada-linkeddataserver.sql) 	   

At the end you will have required tables for each module.

### Modules installation
With few exceptions, ALIADA module are web applications so the installation itself is quite easy and it's just a matter of deployment. 

#### RDFizer

##### Datasource
RDFizer needs a datasource with a JNDI name "jdbc/aliada" defined in the Servlet Engine / Application Server. This is how you can do that in Tomcat (either in server.xml or in context.xml)

        <Resource 
		name="**jdbc/aliada**"
		auth="Container"
		type="javax.sql.DataSource"
		username="USERNAME HERE" password="PASSWORD HERE"
		driverClassName="com.mysql.jdbc.Driver"
		url="jdbc:mysql://HOST:PORT/aliada"
		maxActive="2"
		maxIdle="2"/> 



### Download links

* JDK 7: http://java.com/en/download
* Apache Maven: http://maven.apache.org
* MySQL 5.5.x: http://dev.mysql.com/downloads/mysql
* Virtuoso Open-Source Edition: http://virtuoso.openlinksw.com/dataspace/doc/dav/wiki/Main
* Apache Tomcat: http://tomcat.apache.org