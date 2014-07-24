# Introduction
As part of the main goal of the ALIADA tool, RDFizer, as the name suggests, is a conversion / translation engine. 
It supports several (input) formats and allows to translate those kind of data in RDF statements.
The main component of the RDFizer is an asynchronous pipeline that divides the translation process in several steps (e.g. input validation, format detection, stream split, conversion, indexing) by means of Apache Camel [5].

At the moment asynchronous channels are implemented completely in memory (using seda or direct endpoints). However, thanks to Apache Camel and its high degree of modularity, it is very easy to move towards a more scalable and reliable implementation, using a MOM for example (e.g. ActiveMQ): that is just a matter of configuration. 

The module artifact itself is a web application, which manages the pipeline and offers a REST interface (see below) for creating, monitoring and managing jobs. For technical information (e.g. how it is implemented, how to expand the RDFizer with additional formats) please see the Developer Guide. 

## Supported formats and ontologies
The overall project started with three kind of target data: LIDO, MARCXML and DC. For information about their support and the current status of the project see the Roadmap page.
The RDFizer has been built with extensibility in mind, meaning that, for a developer, it is relatively easy to add a new format and to define a new kind of translation based on a different ontology. For this kind of information, see the Developer pages.   

### LIDO
The LIDO format has been used in ALIADA tool as a reference for converting data coming from Museums. 
Within the project source code we included a sample LIDO record [1] coming from MFAB. The current translation engine makes use of templates that translate LIDO data in RDF using the CRM-CIDOC [6] part of the EFRBROO [3] ontology. 
Other than that sample LIDO record, just beside to that, you can see the corresponding output in RDF [2].  

### MARCXML AND FRBR
MARCXML is the xml version of the standard bibliographic format and it is used to translate, as you imagine, bibliographic records. The choosen ontology, EFRBROO [3], due to implicit FRBR specs [4], implies a more complex conversion process: before starting the conversion job, a previous FRBR entity detection is needed; specifically, starting from a given MARCXML record, the system tries to detect the following FRBR entities:

* Works, Expressions, Manifestation;
* Persons, Organizations, Groups;  
* Themes

Item entities, which are part of the first group, haven't been considered at the moment, since they represents local data and therefore not so important for a linked data catalog.

At the end of the entity detection process, for each detected entity, the system assigns a given URI. With that set of URIs the conversion process can happen, therefore applying the EFRBROO ontology.  

## How does it works?
The conversion pipeline is composed by several steps, each of them tries to execute a little piece of the overall translation job.
### Input data validation 
The input data must be available on a file, and that file needs to be checked in order to make sure a set of formal preconditions are met. Specifically, the file must exists and must have read and write permissions (the system will need to move the file during the conversion process). 

### Records count
The incoming stream needs to be "sized". This is not strictly important for the conversion itself but for monitoring, in order to communicate and understand the progress percentage of the overall job.

### Split
Assuming that an input file, regardless the format, will include more than one record, this step will split the incoming stream by producing several chunks of it; each chunk corresponds to a record that will be processed in parallel.

### FRBR Entity Detection (MARCXML records only)
As briefly explained, this step, valid only for MARCML records, detects the FRBR entities and assign them an identity (URI).

### Conversion 
By means of a conversion template, associated to a given record by the engine, the conversion happens. The output of this step is a set of RDF triples in N3 format.

### Storing 
The RDF data produced in the previous step is sent towards a configured RDF Store.  
   
## REST interface
The RDFizer module offers a REST interface [7] for managing domain objects and create / execute conversion jobs. In the following sections we will describe that interface.

The examples below refers to a sample installation available at http://yourserver.org/rdfizer so you must replace that dummy stuff with the address where your server is running / listening.  

### Enable / Disable RDFizer
The services allows a client to turn off / on the RDFizer. If the RDFizer is turn off, it is running but it won't accept any further request. Both of the are idempotents, meaning with that several subsequent invocations of the same method won't have any effect on the system state.  

The following table describes these services:

Attribute | Value | Description
----|------|----
Method | PUT  | N.A.
Address | http://yourserver.org/rdfizer/enable  | Enable the RDFizer. 
Address | http://yourserver.org/rdfizer/enable  | Disable the RDFizer

### Create a new (conversion) job
The service allows a client to create a new conversion job. This is the core service of the module and, although the invocation semantic is very simple, it is important to describe what happens behind the scenes 
 
TBD

### List all jobs
The service allows to get a (short) summary of all jobs managed by the rdfizer. Jobs are classified by their state (running or completed).

The following table describes these services:

Attribute | Value | Description
----|------|----
Method | GET  | N.A.
Address | http://yourserver.org/rdfizer/jobs  | Returns all jobs on the RDFizer 

### Get details about a job 
The service allows to get a detailed summary of a given job. It accepts only one parameter, which is the job identifier.

The following table describes this service:

Attribute | Value | Description
----|------|----
Method | GET  | N.A.
Address | http://yourserver.org/rdfizer/jobs/{jobId}  | As you imagine, the {jobId} is the identifier of the requested job. 

## Module Configuration

## JMX

## Extension points

## Database tables 
RDFizer needs an RDBMS to store job data. Specifically, it expects 2 tables: 

* _rdfizer_job_instances_: each row contains all configuration data for a specific job instance;
* _rdf_job_stats_: once a job is completed, useful stats are collected in this table. Prior to that, runtime stats about a given job are available using JMX. Note that this is an internal detail because the "GetJob" REST service will provide the necessary abstraction (i.e. if the job is completed then stats coming from table, if it isn't then the MBean will provide those information).

You can find the DDL of those 2 tables under the project (beside all other needed DDL) in the following path:

https://github.com/ALIADA/aliada-tool/tree/master/aliada/src/site/database

As a general note, each script has a number as prefix: that indicates the execution order.   

## Links and references 
[1] https://github.com/ALIADA/aliada-tool/blob/master/aliada/aliada-rdfizer/src/test/resources/lidoMFAB.xml  
[2] https://github.com/ALIADA/aliada-tool/blob/master/aliada/aliada-rdfizer/src/test/resources/lidoMFAB.rdf  
[3] http://erlangen-crm.org/efrbroo/  
[4] http://www.loc.gov/cds/downloads/FRBR.PDF  
[5] http://camel.apache.org  
[6] http://www.cidoc-crm.org/
[7] http://en.wikipedia.org/wiki/Representational_state_transfer