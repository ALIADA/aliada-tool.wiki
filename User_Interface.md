# User Interface
The User Interface module provides the ALIADA’s capabilities to the end-user, these capabilities comprises ALIADA tool administration, content conversion to RDF and publication.

ALIADA´s target users are librarians, curators and IT staff using a library or collection management system (LMS/CMS). These professionals are usually non‐experts in Linked Data underneath technology, but as technical staff they have the know‐how in the specific data and standards used in their environment. Likewise, the Heads of the cultural institutions holding the data should decide what data will be published and what return they want after publishing the dataset.

To summarize, the user interface component will interact with the rest of the components of ALIADA to provide the user commands into ALIADA and to show ALIADA`s feedback to the user.

# Relational DB tables used
In this module, the end-user configure the different settings to work with the ALIADA's tool. The list of the tables is: 
* Table `aliada`.`user`. This table is used for saving the users' account of the application. The administration are set by the UI module.
* Table `aliada`.`organisation`. This table is used for saving data of the organisation to create the URIs and the HTML pages.
* Table `aliada`.`dataset`. This table is used for saving the dataset of the institutions. The administration are set by the UI module.
* Table `aliada`.`subset`. This table is used for saving the subset of the datasets. The administration are set by the UI module.
* Table `aliada`.`profile`. This table is used for saving the profiles to use in the import file and to validate it.
* Table `aliada`.`template`. This table is used for saving the templates to use in the conversion data. 
* Table `aliada`.`xml_tag`. This table is used for saving the different tags, that the end-user could select to use in the conversion or not.
* Table `aliada`.`template_xml_tag`. This table is used for saving the selected tags in the template.
* Table `aliada`.`t_character_set`. This table is a type table for saving the different character set that ALIADA's tool could use for the conversion module.
* Table `aliada`.`t_external_dataset`. This table is a type table for saving the external datasets that the ALIADA's tool could use for the linking module.
* Table `aliada`.`t_file_format`. This table is a type table for saving the file formats that the tool could ALIADA's use for the conversion module.
* Table `aliada`.`t_file_type`. This table is a type table for saving the file types that the ALIADA's tool could use for the conversion module.
* Table `aliada`.`t_metadata_scheme`. This table is a type table for saving the file formats that the ALIADA's tool could use for the conversion module.
* Table `aliada`.`t_profile_type`. This table is a type table for saving the profile types that the ALIADA's tool could use for the conversion module.
* Table `aliada`.`t_user_role`. This table is a type table for saving the user roles.
* Table `aliada`.`t_user_type`. This table is a type table for saving the user types.
* Table `aliada`.`t_xml_tag_type`. This table is a type table for saving the xml tag types.
* Table `aliada`.`user_session`. This table is used for saving the users' jobs. The administration are set by the UI module. 
* Table `aliada`.`rdfizer_job_instances`.
* Table `aliada`.`rdfizer_job_stats`.
* Table `aliada`.`rdfizer_validation_messages`.
* Table `aliada`.`linkeddataserver_job_instances`.
* Table `aliada`.`linksdiscovery_job_instances`.
* Table `aliada`.`linksdiscovery_subjob_instances`.
* Table `aliada`.`ckancreation_job_instances`.

## Table aliada.user
This table contains the following fields:
* user_name: end-user name for log in the application.
* user_password: end-user password.
* user_email: the email of the end-user.
* user_type_code: end-user user type.
* user_role_code: end-user user role.
* organisationId: the identifier of the organisation to which belongs the user.

## Table aliada.organisation
This table contains the following fields:
* organisationId: the organisation identifier.
* org_name: organisation name for publish the data in the Cloud.
* org_path: the directory where the file will be imported.
* org_logo: the logo of the organisation, by default it is ALIADA's logo.
* org_catalog_url: the url of the organisation catalog.
* org_description: 
* org_home_page: 
* aliada_ontology: the url of ALIADA's ontology. It is used by RDF-izer module.
* linking_config_file: the whole path of the file which contains the configuration files and parameters to be used by the Links Discovery module to configure the SILK processes to be executed by the subjob instances created by this job.
* tmp_dir: the name of the temporary folder to be used by the Links Discovery module
* linking_client_app_bin_dir: the name of the folder where the links-discovery-task-runner.sh shell script has been installed.
* linking_client_app_user: the machine´s user to execute the links-discovery-task-runner.sh shell script.
* sparql_endpoint_uri: the URI of the SPARQL endpoint of ALIADA.
* sparql_endpoint_login: the login of the SPARQL endpoint indicated by the sparql_endpoint_uri field.
* sparql_endpoint _password: he password of the SPARQL endpoint indicated by the sparql_endpoint_uri field
* store_ip: IP address of the machine where the RDF store resides.
* store_sql_port: port of the RDF store for SQL access.
* sql_login: the login of the SQL access.
* sql_password: the password of the SQL access.
* isql_command_path: full path to the ISQL command.
* isql_commands_file_dataset_default: 
* isql_commands_file_subset_default: 
* isql_commands_file_graph_dump: 
* virtuoso_http_server_root: 
* ckan_api_url: 
* ckan_api_key: 
* ckan_org_url: 
* dataset_author: 
* isql_commands_file_dataset_creation: 
* aliada_tool_hostname: 

## Table aliada.dataset
This table contains the following fields:
* datasetId:  
* organisationId: 
* dataset_desc:  
* domain_name:  
* uri_id_part:  
* uri_doc_part:  
* uri_def_part:  
* uri_concept_part:  
* uri_set_part:  
* listening_host:  
* virtual_host:  
* sparql_endpoint_uri: 
* sparql_endpoint_login: 
* sparql_endpoint_password: 
* public_sparql_endpoint_uri: 
* dataset_author:  
* ckan_dataset_name: 
* dataset_long_desc: 
* dataset_source_url: 
* license_ckan_id: 
* license_url:
* isql_commands_file_dataset: 
* dataset_web_page_root: 
  
## Table aliada.subset
This table contains the following fields:
* datasetId: 
* subsetId: 
* subset_desc:
* uri_concept_part:
* graph_uri:
* links_graph_uri:
* isql_commands_file_subset:

## Table aliada.profile
This table contains the following fields:
* profile_id: the profile identifier.
* profile_name: the profile name.
* profile_type_code: the profile type code. The options are: ILS, TMS, Drupal.
* profile_description: the profile description.
* metadata_scheme_code: the metadata scheme code. The options are: MARC21, LIDO, Dublin Core.
* file_type_code: the file type code. The options are: Bibliographic, Authority, Museum Resource.
* file_format_code: the file format code. The option is: XML.
* character_set_code: the character set code. The options are: MARC standard, AMICUS, Latin1.

## Table aliada.template
This table contains the following fields:
* template_id: the template identifier.
* template_name: the template name.
* template_description: the template description.
* file_type_code: the code of the file type related to the template.


## Table aliada.xml_tag
This table contains the following fields:
* xml_tag_id: the xml tag identifier.
* xml_tag_mandatory: if the xml tag is mandatory or not.
* xml_tag_description: the xml tag description.
* xml_tag_type_code: the xml tag type code. The options are: MARC21 Bibliographic, MARC21 Authority, LIDO, DC.

## Table aliada.template_xml_tag 
This table contains the following fields:
* template_id: the template identifier.
* xml_tag_id: the xml tag identifier.

## Table aliada.t_character_set
This table contains the following fields:
* character_set_code: the character set identifier.
* character_set_name: the character set name.
* character_set_description: the character set description.

## Table aliada.t_external_dataset
This table contains the following fields:
* external_dataset_code: the external dataset identifier.
* external_dataset_name: the external dataset name.
* external_dataset_description: the external dataset description.
* external_dataset_homepage: 
* external_dataset_linkingfile: 
* external_dataset_linkingnumthreads: 
* external_dataset_linkingreloadtarget: 
* external_dataset_linkingreloadsource: 

## Table aliada.t_file_format
This table contains the following fields:
* file_format_code: the file format identifier.
* file_format_name: the file format name.
* file_format_description: the file format description.

## Table aliada.t_file_type
This table contains the following fields:
* file_type_code: the file type identifier.
* file_type_name: the file type name.
* file_type_description: the file type description.
* file_type_conversion_file: the file type conversion file for the input validation.

## Table aliada.t_metadata_scheme
This table contains the following fields:
* metadata_code: the metadata scheme identifier.
* metadata_name: the metadata scheme name.
* metadata_description: the metadata scheme description.
* metadata_conversion_file: the metadata scheme conversion file for the input validation.

## Table aliada.t_profile_type
This table contains the following fields:
* profile_code: the profile identifier.
* profile_name: the profile name.
* profile_description: the profile description.

## Table aliada.t_user_role
This table contains the following fields:
* user_role_code: the user role identifier.
* user_role: the user role name.
* user_role_descprition: the user role description.

## Table aliada.t_user_type
This table contains the following fields:
* user_type_code: the user type identifier.
* user_type: the user type name.
* user_type_description: the user type description.

## Table aliada.t_xml_tag_type
This table contains the following fields:
* xml_tag_type_code: the xml tag type identifier.
* xml_tag_type_name: the xml tag type name.
* xml_tag_type_description: the xml tag type description.

## Table aliada.user_session
This table contains the following fields:
* user_name: 
* file_name: 
* datafile: 
* profile: 
* template: 
* graph: 
* status: 
* job_id: 

## Table aliada.rdfizer_job_instances
This table contains the following fields:
* job_id: 
* datafile: 
* format: 
* namespace: 
* graph_name: 
* aliada_ontology: 
* start_date: 
* end_date: 
* sparql_endpoint_uri: 
* sparql_endpoint_login: 
* sparql_endpoint_password:    

## Table aliada.rdfizer_job_stats
This table contains the following fields:
* job_id: 
* total_records_count: 
* total_triples_produced: 
* records_througput: 
* triples_throughput: 
* status_code: 

## Table aliada.rdfizer_validation_messages
This table contains the following fields:
* id: 
* job_id: 
* message_type:  
* description: 

## Table aliada.linkeddataserver_job_instances
This table contains the following fields:
* job_id: 
* store_ip: 
* store_sql_port: 
* sql_login: 
* sql_password: 
* isql_command_path: 
* isql_commands_file_dataset_default: 
* isql_commands_file_subset_default: 
* virtuoso_http_server_root: 
* aliada_ontology: 
* datasetId: 
* start_date: 
* end_date: 
* organisationId: 
* tmp_dir: 

## Table aliada.linksdiscovery_job_instances
This table contains the following fields:
* job_id: 
* input_uri: 
* input_login:
* input_password: 
* input_graph: 
* output_uri: 
* output_login: 
* output_password: 
* output_graph:
* tmp_dir: 
* client_app_bin_dir: 
* client_app_user: 
* start_date: 
* end_date:

## Table aliada.linksdiscovery_subjob_instances
This table contains the following fields:
* job_id: 
* subjob_id: 
* name: 
* config_file: 
* num_threads: 
* reload_source: 
* reload_target: 
* output_uri: 
* output_login:
* output_password: 
* output_graph:
* tmp_dir: 
* num_links: 
* start_date: 
* end_date: 

## Table aliada.ckancreation_job_instances
This table contains the following fields:
* job_id: 
* ckan_api_url: 
* ckan_api_key: 
* tmp_dir: 
* store_ip: 
* store_sql_port: 
* sql_login: 
* sql_password:
* isql_command_path: 
* isql_commands_file_graph_dump: 
* virtuoso_http_server_root: 
* aliada_ontology: 
* org_name: 
* org_description: 
* org_home_page:
* datasetId: 
* organisationId: 
* ckan_org_url: 
* ckan_dataset_url: 
* start_date: 
* end_date: 
