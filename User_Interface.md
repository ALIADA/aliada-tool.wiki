# Introduction
The User Interface module provides the ALIADA’s capabilities to the end-user, these capabilities comprises ALIADA tool administration, content conversion to RDF and publication.

ALIADA´S target users are librarians, curators and IT staff using a library or collection management system (LMS/CMS). These professionals are usually non‐experts in Linked Data underneath technology, but as technical staff they have the know‐how in the specific data and standards used in their environment. Likewise, the Heads of the cultural institutions holding the data should decide what data will be published and what return they want after publishing the dataset.

To summarize, the user interface component will interact with the rest of the components of ALIADA to provide the user commands into ALIADA and to show ALIADA`s feedback to the user.

# Relational DDBB tables used
In this module, the end-user configure the different settings to work with the ALIADA's tool. The list of the tables is: 
* Table `aliada`.`user`. This table is used for saving the users' account of the application. The administration are set by the IU module.
* Table `aliada`.`organisation`. This table is used for saving data of the organisation for creation the URIs and the HTML pages. Also, it is used by the administrator to configure the sparqlEndPoint and the data server where RDF is stored.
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

## Table aliada.user
This table contains the following fields:
* user_name: end-user name for log in the application.
* user_password: end-user password.
* user_email: the email of the end-user.
* user_type_code: end-user user type.
* user_role_code: end-user user role.

## Table aliada.organisation
This table contains the following fields:
* organisation_name: organisation name for publish the data in the Cloud.
* organisation_path: the directory where the file will be imported.
* organisation_logo: the logo of the organisation, by default it is ALIADA's logo.
* organisation_catalog_url: the url of the organisation catalog.
* aliada_ontology: the url of ALIADA's ontology. It is used by RDF-izer module.
* linking_config_file: the whole path of the file which contains the configuration files and parameters to be used by the Links Discovery module to configure the SILK processes to be executed by the subjob instances created by this job.
* tmp_dir: the name of the temporary folder to be used by the Links Discovery module
* linking_client_app_bin_dir: the name of the folder where the links-discovery-task-runner.sh shell script has been installed.
* sparql_endpoint_uri: the URI of the SPARQL endpoint of ALIADA.
* sparql_endpoint_login: the login of the SPARQL endpoint indicated by the sparql_endpoint_uri field.
* sparql_endpoint _password: he password of the SPARQL endpoint indicated by the sparql_endpoint_uri field
* graph_uri: the URI of the dataset graph to be accessed through the SPARQL endpoint indicated by the sparql_endpoint_uri field.
* rdf_sink_folder: the URI of the RDF Sink Folder of the RDF store.
* rdf_sink_login: the login of the RDF Sink folder.
* rdf_sink_password: the password of the RDF Sink folder.
* store_ip: IP address of the machine where the RDF store resides.
* store_sql_port: port of the RDF store for SQL access.
* sql_login: the login of the SQL access.
* sql_password: the password of the SQL access.
* dataset_base: the URI prefix of all resources URIs in the dataset.
* isql_command_path: full path to the ISQL command.
* isql_commands_file: full path of the ISQL commands file to execute.
* isql_commands_file_default: full path of the ISQL commands default file to execute. If the isql_commands_file is null or it does not exist, this one will be used. 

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

# Screenshots
The user must logon into the ALIADA's tool through this screen
![Logon](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/logon.png)

Then, the user could select the different actions to interact with ALIADA.
![Welcome](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/welcome.png)

The first time, the user must configure the settings of his institution.
![Institution configuration](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/institutionConfiguration.png)

Also, the user could administrate the different users' accounts.
![Users](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/users.png)

Once configured everything, we started with the import file. First, the user select the XML file and the profile to realize the conversion.
![Import file](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/import.png)

This is the screen to view the list of the profiles.
![Profile list](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/profileList.png)

It is the screen to configure a profile to do the conversion.
![Profile](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/profile.png)

In this screen, the user could view the different datasets for linking, start this process or consult the status.
![Linking](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/linking.png)

This is the screen of the link discoverer status.
![Linking status](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/linkingStatus.png)
