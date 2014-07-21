# Introduction
The Linked Data Server module makes the URIs of Aliada´s dataset dereferenceable. This means that when a URI of a resource is accessed from an HTML or RDF browser, the server returns the HTML or RDF description and not a 404 Not Found error instead. 
<BR>
This module executes several ISQL commands in the RDF store that create several URL rewrite rules so that when an URI of the dataset is requested, the server translates it to the corresponding SPARQL or redirection.

# REST Interface
The Linked Data Server module provides a RESTful interface. It offers the following services:

* Create a new Linked Data Server job. The identifier of the job to be initiated must be provided, and it is supposed to be a valid integer.
    + method: POST
    + URL: http://\<host\>:\<port\>/lds/job
    + parameters sent inside a form (APPLICATION_FORM_URLENCODED): 
        * jobid=\<job identifier\>


* Get a Linked Data Server job state/info. The identifier of the job must be provided, and it is supposed to be a valid integer.
    + method: GET
    + URL: http://\<host\>:\<port\>/lds/job/\<job identifier\>

Once the Linked Data Server module receives any of these service invocations, it reads the input parameters of the job from table `aliada`.`linkeddataserver_job_instances` of a relational DDBB. The parameters to connect to this DDBB are obtained from the "context.xml" file of the Linked Data Server module.
The services will return an XML or JSON structure with the following information:
* id: the job identifier.
* startDate: the starting date of the job.
* endDate: the end date of the job.
* status: the status of the job. Possible values: 
    * idle: the job hasn´t started yet. That is, the DDBB table row exists, but the job creation REST service hasn´t been invoked yet.
    * running : the job is still running.
    * finished : the job has finished.

Here is an example in JSON format:<br>
{<br>
    "endDate":"2014-07-09T10:33:43","id":1,"startDate":"2014-07-10T10:33:08","status":"finished"<br>
}<br>

# Relational DDBB tables used
The Links Discovery module uses one table:
* Table `aliada`.`linkeddataserver_job_instances`. This table is used for saving the configuration parameters and the state of each job instance. The configuration parameters are set by the module that creates the job instance in the DDBB, that is the IU module. The state related fields are set by the job itself.

## Table aliada.linkeddataserver_job_instances
This table contains the following fields grouped by configuration parameters fields and state related fields:
* job_id
* Configuration fields:
    * store_ip: IP address of the machine where the RDF store resides.
    * store_sql_port: port of the RDF store for SQL access.
    * sql_login: the login of the SQL access.
    * sql_password: the password of the SQL access.
    * graph: the URI of the dataset graph of Aliada.
    * dataset_base: the URI prefix of all resources URIs in the dataset.
    * isql_command_path: full path to the ISQL command.
    * isql_commands_file: full path of the ISQl commands file to execute.
    * isql_commands_file_default: full path of the ISQl commands default file to execute. If the isql_commands_file is null or it does not exist, this one will be used.
<BR>
* State fields:
    * start_date
    * end_date

# Configuration file
The Links Discovery module uses a configuration file that will normally be the same for all the job instances created. This file has information regarding the datasets of Open Linked Data with which the links with Aliada dataset must be discovered. Here is an example of the content of such file:


linking.name.1=LIDO_DBpedia
<BR>
linking.file.1=/home/aliada/SILK/config_files/aliada_lido_dbpedia_config.xml
<BR>
linking.ds.1=LIDO_ds
<BR>
linking.numthreads.1=8
<BR>
linking.name.2=LIDO_Geonames
<BR>
linking.reload.1=true
<BR>
linking.file.2=/home/aliada/SILK/config_files/aliada_lido_geonames_names_config.xml
<BR>
linking.ds.2=LIDO_ds

This file contains the following fields:
* linking.name.# : the name of the subjob to discover the links.
* linking.file.# : the name of the configuration file for SILK. This file will contain all the information needed by SILK, except the input dataset of ALIADA from where to discover the links, and the name of the output file where to save the triples of the generated links. These missing fields will be written by the Links Discovery job instance.
* linking.ds.# : the name of the `<DataSource>` field in the configuration file of SILK where to place the missing information regarding the input dataset of ALIADA from where to discover the links.
* linking.numthreads.#: the number of threads to pass as input parameter to SILK. If omitted, it will be 1.
* linking.reload.#: true/false. It will be used as input parameter to SILK. If omitted, it will be true.