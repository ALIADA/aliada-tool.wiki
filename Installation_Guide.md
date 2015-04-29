# Installation Guide
The following section will guide you through the installation steps of each module.

## Prerequisites
The following software is assumed as available on the target machine. At the end of this page you can find a set of download links.

* JDK 8 
* MySQL 5.5.x: this is not a strict requirement since we are using JDBC and plain standard SQL. However, provided DDL scripts have been tested on MySQL so in case there's a bit of work to do for other databases;
* Virtuoso Open-Source Edition v7.1
* Apache Tomcat 6.x or 7.x: as with the database, this is not a strict requirement because ALIADA modules are plain and standard JEE 6 modules. That means you could use your favourite Servlet Engine or Application Server (compliant with that specs level). However this guide will refer to Apache Tomcat.  

## Step 1: install and configure Open Link Virtuoso
After installing Virtuoso Open-Source Edition v7.1, it must be configured executing the following ISQL commands from Virtuoso´s ISQL command interface:

     isql localhost:1111 dba dba aliada_config_virtuoso.sql -i VIRTUOSO_DIRS_ALLOWED

where `VIRTUOSO_DIRS_ALLOWED` will be a folder name included in the `DirsAllowed` parameter of `virtuoso.ini` file, and the `aliada_config_virtuoso.sql` file content will be:

      --------------------------------
      --Install Faceted Browser VAD Package
      --------------------------------
      vad_install('$ARGV[6]/fct_dav.vad', 0);
      --------------------------------
      --Upload Aliada ontology and MARC Codes List
      --------------------------------
      delete from db.dba.load_list;
      SPARQL CLEAR GRAPH  <http://aliada-project.eu/2014/aliada-ontology#>; 
      ld_dir ('$ARGV[6]', 'aliada-ontology.owl', 'http://aliada-project.eu/2014/aliada-ontology#');
      ld_dir ('$ARGV[6]', 'languages.rdf', 'http://id.loc.gov/vocabulary/languages');
      ld_dir ('$ARGV[6]', 'countries.rdf', 'http://id.loc.gov/vocabulary/countries');
      ld_dir ('$ARGV[6]', 'gacs.rdf', 'http://id.loc.gov/vocabulary/geographicAreas');
      rdf_loader_run ();
      DB.DBA.RDF_LOAD_RDFXML (http_get ('http://www.w3.org/2002/07/owl.rdf'),'no', 'http://aliada-project.eu/2014/aliada-ontology#');
      DB.DBA.RDF_LOAD_RDFXML (http_get ('http://erlangen-crm.org/current/'),'no', 'http://aliada-project.eu/2014/aliada-ontology#');
      DB.DBA.RDF_LOAD_RDFXML (http_get ('http://erlangen-crm.org/efrbroo/'),'no', 'http://aliada-project.eu/2014/aliada-ontology#');
      --------------------------------
      --Create user aliada_dev for SPARQL_UPDATE point
      --------------------------------
      DB.DBA.USER_CREATE ("SPARQL-AUTH USERNAME", "SPARQL-AUTH PASSWORD", vector('SQL_ENABLE', 1, 'DAV_ENABLE', 1));
      GRANT SPARQL_UPDATE TO "SPARQL-AUTH USERNAME";


The "aliada-ontology.owl" file contains ALIADA ontology.

The "languages.rdf", "countries.rdf" and "gacs.rdf" files are dumps of the Library of Congress MARC Codes of the languages, countries and geographical areas respectivelly.

The "SPARQL-AUTH USERNAME" and "SPARQL-AUTH PASSWORD" should be replaced by the user and password to be used for the SPARQL authorised user.

## Step 2: Configure virtual host and virtual paths in Open Link Virtuoso
To create a new virtual host in Virtuoso and its corresponding virtual paths, the following ISQL commands must be executed from Virtuoso´s ISQL command interface:

     isql localhost:1111 dba dba aliada_new_graph.sql -i GRAPH_NAME LHOST VHOST ALIADA_TOOL_HOST

where:
  * GRAPH_NAME will be the name of the graph where to store the converted RDF triples;
  * LHOST will be the address of the network interface the Virtuoso HTTP server uses to listen and accept connections;
  * VHOST will be the virtual host name that the browser presents as Host: entry in the request headers. i.e. Name-based virtual hosting;
  * ALIADA_TOOL_HOST will be the web server name where the aliada tool UI is installed;

and the `aliada_new_graph.sql` file content will be:

      ----------------------------------------------------------------
      --Create graph
      ----------------------------------------------------------------
      sparql create graph <$ARGV[6]>;
      ----------------------------------------------------------------
      --Cross-Origin Resource Sharing (CORS) enabling the Virtuoso SPARQL Endpoint
      ----------------------------------------------------------------
      DB.DBA.VHOST_REMOVE (
	       lhost=>'$ARGV[7]',
	       vhost=>'$ARGV[8]',
	       lpath=>'/sparql'
      );
      DB.DBA.VHOST_DEFINE (
	       lhost=>'$ARGV[7]',
	       vhost=>'$ARGV[8]',
	       lpath=>'/sparql',
	       ppath=>'/!sparql/',
	       is_dav=>1,
	       vsp_user=>'dba',
	       ses_vars=>0,
 	       opts=>vector ('browse_sheet', '', 'noinherit', 1, 'cors', 'http://$ARGV[9]:8080 http://localhost:8080  http://$ARGV[9] http://localhost', 'cors_restricted', 0),
	       is_default_host=>0
      );


      ----------------------------------------------------------------
      --Create virtual paths for /sparql-auth, /describe , /fct 
      --only if not first organisation (virtual host)
      ----------------------------------------------------------------
      DB.DBA.VHOST_REMOVE (
	       lhost=>'$ARGV[7]',
	       vhost=>'$ARGV[8]',
	       lpath=>'/sparql-auth'
      );
      DB.DBA.VHOST_DEFINE (
	       lhost=>'$ARGV[7]',
	       vhost=>'$ARGV[8]',
	       lpath=>'/sparql-auth',
	       ppath=>'/!sparql/',
	       is_dav=>1,
	       vsp_user=>'dba',
	       ses_vars=>0,
	       sec=>'digest',
	       auth_fn=>'DB.DBA.HP_AUTH_SPARQL_USER',
	       realm=>'SPARQL',
 	       opts=>vector ('browse_sheet', '', 'noinherit', 1, 'cors', 'http://$ARGV[9]:8080 http://localhost:8080  http://$ARGV[9] http://localhost', 'cors_restricted', 0),
	       is_default_host=>0
      );


      DB.DBA.VHOST_REMOVE (
	       lhost=>'$ARGV[7]',
	       vhost=>'$ARGV[8]',
	       lpath=>'/describe'
      );
      DB.DBA.VHOST_DEFINE (
	       lhost=>'$ARGV[7]',
	       vhost=>'$ARGV[8]',
	       lpath=>'/describe',
	       ppath=>'/SOAP/Http/EXT_HTTP_PROXY_1',
	       ses_vars=>0,
	       soap_user=>'PROXY',
 	       opts=>vector ('url_rewrite', 'ext_fctabout_http_proxy_rule_list1'),
	       is_default_host=>0
      );

      DB.DBA.VHOST_REMOVE (
	       lhost=>'$ARGV[7]',
	       vhost=>'$ARGV[8]',
	       lpath=>'/fct'
      );
      DB.DBA.VHOST_DEFINE (
	       lhost=>'$ARGV[7]',
	       vhost=>'$ARGV[8]',
	       lpath=>'/fct',
	       is_dav=>1,
	       ppath=>'/DAV/VAD/fct/',
	       ses_vars=>0,
	       vsp_user=>'SPARQL',
	       def_page=>'facet.vsp',
 	       opts=>vector (),
	       is_default_host=>0
      );
      ----------------------------------------------------------------
      --Set $ARGV[6] as the default graph of the SPARQL endpoint of 
      --the VHOST $ARGV[8]
      ----------------------------------------------------------------
      INSERT INTO DB.DBA.SYS_SPARQL_HOST (SH_HOST, SH_GRAPH_URI) VALUES ('$ARGV[8]', '$ARGV[6]');

## Step 3: Create "linking" user in the machine
A new user to execute the programmed linking processes via crontab must be created in the machine where Aliada tool resides. The name of this user will be indicated in the field `linking_client_app_user` of the DB table `aliada`.`organisation`, as described below. We have called it "linking", but it can be another one.

This user must have the following privileges:

  * read/write privileges in the temporary folder indicated in the field `tmp_dir` of `aliada`.`organisation` DB table, because it will read an write files located in this folder;
  * execution privileges over the shell script `links-discovery-task-runner.sh` of Links Discovery Application Client module. This shell script is located in the folder indicated in the field `linking_client_app_bin_dir` of `aliada`.`organisation` DB table;
  * read privileges over the *.jar libraries used by this shell script (see below the installation guidelines of Links Discovery Application Client module);

The following changes must be applied to the `/etc/sudoers` file of the system, so that the tomcat user, that executes the Links Discovery component, can program via crontab the linking processes for this new user:

  * Comment the following line so that the web application can execute a "su" command without a tty: 

        #Defaults    requiretty

  * Insert the following lines in the file so that the web application can execute via "su" the "crontab" command of the new user:

        tomcat ALL=(linking) NOPASSWD: /usr/bin/crontab
        linking ALL=(linking) NOPASSWD: /usr/bin/crontab

## Step 4: Create database tables
DDL and in general scripts needed for having a database schema ready can be found under 

https://github.com/ALIADA/aliada-tool/tree/master/aliada/src/site/database
 
Assuming you have a database user with the right grants, execute, in order the following scripts:

[00-aliada-admin.sql](https://github.com/ALIADA/aliada-tool/tree/master/aliada/src/site/database/00-aliada-admin.sql)   
[01-aliada-rdfizer.sql](https://github.com/ALIADA/aliada-tool/tree/master/aliada/src/site/database/01-aliada-rdfizer.sql)   
[02-aliada-linksdiscovery.sql](https://github.com/ALIADA/aliada-tool/tree/master/aliada/src/site/database/02-aliada-linksdiscovery.sql)   
[03-aliada-linkeddataserver.sql](https://github.com/ALIADA/aliada-tool/tree/master/aliada/src/site/database/03-aliada-linkeddataserver.sql)   
[04-aliada-ckancreation.sql](https://github.com/ALIADA/aliada-tool/tree/master/aliada/src/site/database/04-aliada-ckancreation.sql) 

At the end you will have required tables for each module.

The [00-aliada-admin.sql](https://github.com/ALIADA/aliada-tool/tree/master/aliada/src/site/database/00-aliada-admin.sql)  script will create an administrator user with user/password admin/admin in `aliada`.`user` table, and an organisation associated to it, in `aliada`.`organisation` table, containing the following values, which can be changed from the "admin" area of ALIADA tool UI:

 * org_name: 'artium' (organization name)
 * org_path: '/usr/share/tomcat/upload/' (folder where to upload the records files to import in ALIADA)
 * org_catalog_url: 'http://aliada.artium.org' (URL of the catalog where the original records reside)
 * org_description: 'Basque Museum-Center of Contemporary Art' (organization description)
 * org_home_page: 'http://www.artium.org/' (organization home page)
 * aliada_ontology: 'http://aliada-project.eu/2014/aliada-ontology#' (The URI of ALIADA ontology)
 * tmp_dir: '/home/aliada/tmp' (temporary folder used by ALIADA modules to create temporal files)
 * linking_client_app_bin_dir: '/home/aliada/links-discovery/bin/' (the name of the folder where the `links-discovery-task-runner.sh` shell script has been installed for the Links Discovery module.)
 * linking_client_app_user: 'linking' (the machine´s user for whom the crontab will be programmed to execute the `links-discovery-task-runner.sh` shell script of the Links Discovery module)
 * store_ip: 'localhost' (IP address of the machine where the RDF store resides)
 * store_sql_port: 1111 (port of the RDF store for SQL access)
 * sql_login: 'dba' (the login of the SQL access)
 * sql_password: 'dba' (the password of the SQL access)
 * isql_command_path: '/home/virtuoso/bin/isql' (full path to the ISQL command)
 * isql_commands_file_dataset_default: '/home/aliada/linked-data-server/config/isql_rewrite_rules_global.sql' (full path of the ISQL commands default file to execute for the dataset. If the `dataset`.`isql_commands_file_dataset` field is null or it does not exist, this one will be used)
 * isql_commands_file_subset_default: '/home/aliada/linked-data-server/config/isql_rewrite_rules_subset_default.sql' (full path of the ISQL commands default file to execute for the subset. If the `subset`.`isql_commands_file_subset` field is null or it does not exist, this one will be used)
 * isql_commands_file_graph_dump: '/home/aliada/ckan-datahub-page-creation/config/dump_one_graph_nt.sql' (full path of the ISQL commands file to dump the triples of a graph in Virtuoso into a compressed file)
 * virtuoso_http_server_root: '/home/virtuoso/var/lib/virtuoso/vsp' (full path of Virtuoso HTTP server root folder, where the web page for the dataset will be created)
 * ckan_api_url: 'http://datahub.io/api/action' (URL of the RESTful API of CKAN Datahub)
 * ckan_api_key: 'xxxxxx' (Key to use the RESTful API of CKAN Datahub)
 * dataset_author: 'Aliada Consortium' (author of the generated RDF dataset with ALIADA tool)
 * isql_commands_file_dataset_creation: '/home/aliada/bin/aliada_new_dataset.sql'
 * aliada_tool_hostname: 'aliada.scanbit.net' ()

Initialise `aliada`.`organisation` table columns with the following values:

Initialise `aliada`.`graph` table columns with the following values:

* graph_uri: the GRAPH_NAME value used in [Step 2](Installation_Guide#step-2-configure-virtual-host-and-virtual-paths-in-open-link-virtuoso) to create the graph.
* dataset_base:  the URI prefix of all resources URIs in the dataset. 
* listening_host: the LHOST value used in [Step 2](Installation_Guide#step-2-configure-virtual-host-and-virtual-paths-in-open-link-virtuoso) to create the graph 
* virtual_host: the VHOST value used in [Step 2](Installation_Guide#step-2-configure-virtual-host-and-virtual-paths-in-open-link-virtuoso) to create the graph
* organisationId: the id, in table `aliada`.`organisation`, of the organization the graph belongs to.


## Step 5: Modules installation
With few exceptions, ALIADA module are web applications so the installation itself is quite easy and it's just a matter of deployment. 

### User Interface

#### Datasource
User Interface needs a datasource with a JNDI name "jdbc/aliada" defined in the Servlet Engine / Application Server. This is how you can do that in Tomcat (either in server.xml or in context.xml)

        <Resource 
		name="**jdbc/aliada**"
		auth="Container"
		type="javax.sql.DataSource"
		username="USERNAME HERE" password="PASSWORD HERE"
		driverClassName="com.mysql.jdbc.Driver"
		url="jdbc:mysql://HOST:PORT/aliada"
		maxActive="2"
		maxIdle="2"/> 

#### Data directories
User Interface needs a directory where the file will be imported. This path is defined by de user of application. 

The user who is running User Interface is supposed to have all permissions on this folder.

#### Deployment
The User Interface is a standard JEE 6 web module so the deployment task is quite trivial. It effectively depends on the target Servlet Enginge / Application Server. 
First, download the war from [here](#) (link is not working because at time of writing the first milestone hasn't been reached)
On Apache Tomcat you can just drop the war file onto the webapps folder. Once the server has been started you should see the following messages:

     ...
     12:47:45,229 INFO  [LogonInterceptor] <UserInterface-00001> : User Interface is starting...
     12:47:45,229 INFO  [LogonInterceptor] <UserInterface-00003> : Intializing LogonInterceptor.

### RDFizer

#### Datasource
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

#### Data directories
RDFizer needs a couple of work directories where datafiles will be placed and moved. 

* /var/data/pipeline/input/marcxml: MARCXML datafiles working directory;
* /var/data/pipeline/input/lido: LIDO datafiles working directory;

The user who is running RDFIzer is supposed to have all permissions on those folders.

#### Deployment
The RDFizer is a standard JEE 6 web module so the deployment task is quite trivial. It effectively depends on the target Servlet Enginge / Application Server. 
First, download the war from [here](#) (link is not working because at time of writing the first milestone hasn't been reached)
On Apache Tomcat you can just drop the war file onto the webapps folder. Once the server has been started you should see the following messages:

     ...
     08:37:32,167 INFO  [ApplicationLifecycleListener] <RDF-IZER-00001> : RDF-izer is starting...    
     08:37:32,168 INFO  [ApplicationLifecycleListener] <RDF-IZER-00010> : RDF-izer open for e-business.    

### Links Discovery

#### Datasource
The Links Discovery module needs a datasource with a JNDI name "jdbc/aliada" defined in the Servlet Engine / Application Server. This is how you can do that in Tomcat (either in server.xml or in context.xml)

        <Resource 
		name="**jdbc/aliada**"
		auth="Container"
		type="javax.sql.DataSource"
		username="USERNAME HERE" password="PASSWORD HERE"
		driverClassName="com.mysql.jdbc.Driver"
		url="jdbc:mysql://HOST:PORT/aliada"
		maxActive="2"
		maxIdle="2"/> 
It also needs to define this datasource parameters as context parameters which will be used to transfer them to the subjobs to be created by the Links Discovery module. This is how you can do that in Tomcat (either in server.xml or in context.xml)

	<Parameter name="ddbb.username" value="USERNAME HERE" override="false"/>
	<Parameter name="ddbb.password" value="PASSWORD HERE" override="false"/>
	<Parameter name="ddbb.driverClassName" value="com.mysql.jdbc.Driver" override="false"/>
	<Parameter name="ddbb.url" value="jdbc:mysql://HOST:PORT/aliada" override="false"/>

#### Data directory
Links Discovery needs several files to configure the linking processes. These files are the following:
* aliada_XXXX_config.xml template files to create the SILK configuration files. XXXX stands for the name of the external datasource to link with. Examples of these files are: aliada_dbpedia_config.xml, aliada_europeana_config.xml, etc. The locaton of these files is specified in the linksdiscovery.properties file.

Links Discovery needs a working directory where several files will be created and removed. These files are: 
* crontab file "aliada_links_discovery.cron" for programming the SILK processes;
* properties files for each subjob created by this module, which contain the parameters to connect to the DB.The DB will contain the configuration parameters of the corresponding subjob.
* SILK configuration files;
* files generated by the SILK processes containing the new generated triples to link with external datasources in the Open Linked Data Cloud. The folder where these files reside must be accesible by Virtuoso server, because these files are inserted in the Virtuoso graph via its SPARQL endpoint;

The user who is running the Links Discovery module (tomcat in our case) is supposed to have all permissions on that folder. The path to that folder will be specified in the `tmp_dir` column of the `aliada`.`linksdiscovery_job_instances` DB table of the corresponding job.

#### Deployment
The Links Discovery module is a standard JEE 6 web module so the deployment task is quite trivial. It effectively depends on the target Servlet Enginge / Application Server. 
First, download the war from [here](#) (link is not working because at time of writing the first milestone hasn't been reached)
On Apache Tomcat you can just drop the war file onto the webapps folder. Once the server has been started you should see the following message:

     ...
     14:24:53,140 INFO  [ApplicationLifecycleListener] <LinksDiscovery-00001> : LinksDiscovery is starting...  

It also consists of a standalone Java application that is invoked from the crontab programmed by the Links Discovery web application. To deploy it, just download the zip from [here](#) (link is not working because at time of writing the first milestone hasn't been reached). Unzip the file and specify the path where the `links-discovery-task-runner.sh` shell script resides in the `client_app_bin_dir` column of the `aliada`.`linksdiscovery_job_instances` DB table of the corresponding job.


### Links Discovery Application Client
The Links Discovery Application Client module is not a web application, but a normal Java application. It consists of the following files included in the target file `aliada-links-discovery-application-client-2.0-standalone.zip`:

* `bin/links-discovery-task-runner.sh` : a shell script that executes the Java application. The path to the folder where this file resides must be indicated in the field `linking_client_app_bin_dir` of the `aliada.organisation` DB table.
* `lib/aliada-links-discovery-application-client-2.0.jar` : contains the class with the main method;
* `lib/*.jar` : the libraries used by the Java application;

The `/lib` and `/bin` folders must be placed under the same folder, so that the shell script `bin/links-discovery-task-runner.sh` is able to find the *.jar libraries.

### Linked Data Server

#### Datasource
The Linked Data Server module needs a datasource with a JNDI name "jdbc/aliada" defined in the Servlet Engine / Application Server. This is how you can do that in Tomcat (either in server.xml or in context.xml)

        <Resource 
		name="**jdbc/aliada**"
		auth="Container"
		type="javax.sql.DataSource"
		username="USERNAME HERE" password="PASSWORD HERE"
		driverClassName="com.mysql.jdbc.Driver"
		url="jdbc:mysql://HOST:PORT/aliada"
		maxActive="2"
		maxIdle="2"/> 

#### Data directory
Linked Data Server needs several files to configure Virtuoso for URI dereferencing. These files are the following:

* isql_id_rewrite_rules_html_default.sql file, which contains the default URL rewrite rules for Virtuoso.
* isql_id_rewrite_rules_html_artium.sql file, which contains the ARTIUM specific URL rewrite rules for Virtuoso.
* isql_id_rewrite_rules_html_mfab.sql file, which contains the MFAB specific URL rewrite rules for Virtuoso.

The locaton of these files is specified in the `isql_commands_file` and `isql_commands_file_defult` column of the `aliada`.`linkeddataserver_job_instances` DB table of the corresponding job.

#### Deployment
The Linked Data Server module is a standard JEE 6 web module so the deployment task is quite trivial. It effectively depends on the target Servlet Enginge / Application Server. 
First, download the war from [here](#) (link is not working because at time of writing the first milestone hasn't been reached)
On Apache Tomcat you can just drop the war file onto the webapps folder. Once the server has been started you should see the following messages:

     ...
     14:24:53,140 INFO  [ApplicationLifecycleListener] <LinkedDataServer-00001> : LinkedDataServer is starting...  

## Download links

* JDK 8: http://java.com/en/download
* MySQL 5.5.x: http://dev.mysql.com/downloads/mysql
* Virtuoso Open-Source Edition: http://virtuoso.openlinksw.com/dataspace/doc/dav/wiki/Main
* Apache Tomcat: http://tomcat.apache.org