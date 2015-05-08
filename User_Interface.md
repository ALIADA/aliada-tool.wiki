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
* org_description: the description of the organisation.
* org_home_page: the institution page.
* aliada_ontology: the url of ALIADA's ontology. It is used by RDF-izer module.
* linking_config_file: the whole path of the file which contains the configuration files and parameters to be used by the Links Discovery module to configure the SILK processes to be executed by the subjob instances created by this job.
* tmp_dir: the name of the temporary folder to be used by the Links Discovery module.
* linking_client_app_bin_dir: the name of the folder where the links-discovery-task-runner.sh shell script has been installed.
* linking_client_app_user: the machine´s user to execute the links-discovery-task-runner.sh shell script.
* sparql_endpoint_uri: the URI of the SPARQL endpoint of ALIADA.
* sparql_endpoint_login: the login of the SPARQL endpoint indicated by the sparql_endpoint_uri field.
* sparql_endpoint _password: the password of the SPARQL endpoint indicated by the sparql_endpoint_uri field.
* store_ip: IP address of the machine where the RDF store resides.
* store_sql_port: port of the RDF store for SQL access.
* sql_login: the login of the SQL access.
* sql_password: the password of the SQL access.
* isql_command_path: full path to the ISQL command.
* isql_commands_file_dataset_default: full path of the ISQL commands dataset file to execute.
* isql_commands_file_subset_default: full path of the ISQL commands subset file to execute.
* isql_commands_file_graph_dump: full path of the ISQL commands graph dump file to execute.
* virtuoso_http_server_root: the location of the virtuoso server.
* ckan_api_url: the url of the ckan.
* ckan_api_key: the key of the ckan.
* ckan_org_url: the ckan of the organisation.
* dataset_author: the author of the dataset.
* isql_commands_file_dataset_creation: full path of the ISQL commands dataset creation file to execute.
* aliada_tool_hostname: the hostname of the ALIADA tool.

## Table aliada.dataset
This table contains the following fields:
* datasetId: the dataset identifier.
* organisationId: the identifier of the organisation to which the dataset belongs.
* dataset_desc: the description of dataset.  
* domain_name: the name of the domain. 
* uri_id_part: the identifier uri parameter.
* uri_doc_part: the document uri parameter.  
* uri_def_part: the ontology uri parameter.
* uri_concept_part: the uri concept part.
* uri_set_part: the set uri parameter.
* listening_host: the address of the network interface the Virtuoso HTTP  server uses to listen and accept connections.  
* virtual_host: the address of the network interface the Virtuoso HTTP server uses to listen and accept connections.  
* sparql_endpoint_uri: the URI of the administration SPARQL endpoint of ALIADA.
* sparql_endpoint_login: the login of the SPARQL access.
* sparql_endpoint_password: the password of the SPARQL access.
* public_sparql_endpoint_uri: the URI of the public SPARQL endpoint of ALIADA. 
* dataset_author: the author of the dataset.
* ckan_dataset_name: the name of the ckan.
* dataset_long_desc: the description of the dataset.
* dataset_source_url: the url of the OPAC catalogue.
* license_ckan_id: the type of the license in the ckan.
* license_url: the url of the license description.
* isql_commands_file_dataset: full path of the ISQL commands dataset file to execute. 
* dataset_web_page_root: the location of the url dataset web.
  
## Table aliada.subset
This table contains the following fields:
* datasetId: the identifier of the dataset to which the subset belongs.
* subsetId: the subset identifier.
* subset_desc: the description of the subset.
* uri_concept_part: the uri concept part.
* graph_uri: the URI of the subset graph to be accessed through the SPARQL endpoint indicated by the sparql_endpoint_uri field or public_sparql_endpoint_uri field in `aliada`.`dataset`.
* links_graph_uri: the URI of the links graph to be accessed through the SPARQL endpoint indicated by the sparql_endpoint_uri field or public_sparql_endpoint_uri field in `aliada`.`dataset`.
* isql_commands_file_subset: full path of the ISQL commands subset file to execute.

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
* external_dataset_homepage: the external dataset homepage.
* external_dataset_linkingfile: the external dataset linking file.
* external_dataset_linkingnumthreads: the external dataset linking number of threads.
* external_dataset_linkingreloadtarget: the external dataset linking reload target.
* external_dataset_linkingreloadsource: the external dataset linking reload source.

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
* user_name: end-user name for log in the application.
* file_name: the file name to saving in the application.
* datafile: the location of the file.
* profile: the selected profile identifier.
* template: the selected template identifier.
* graph: the graph identifier of the selected subset.
* status: the status of the process.
* job_id: the job identifier.