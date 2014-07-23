# Introduction
The User Interface module provides the ALIADA’s capabilities to the end-user, these capabilities comprises ALIADA tool administration, content conversion to RDF and publication.

ALIADA´S target users are librarians, curators and IT staff using a library or collection management system (LMS/CMS). These professionals are usually non‐experts in Linked Data underneath technology, but as technical staff they have the know‐how in the specific data and standards used in their environment. Likewise, the Heads of the cultural institutions holding the data should decide what data will be published and what return they want after publishing the dataset.

To summarize, the user interface component will interact with the rest of the components of ALIADA to provide the user commands into ALIADA and to show ALIADA`s feedback to the user.

# Relational DDBB tables used
In this module, the end-user configure the different settings to work with the ALIADA's tool. The list of the tables is: 
* Table `aliada`.`user`. This table is used for saving the users' account of the application. The administration are set by the IU module.
* Table `aliada`.`organisation`. This table is used for saving data of the organisation for creation the URIs and the HTML pages.
* Table `aliada`.`organisation_data_server_configuration`. This tables is used for the administrator to configure the sparqlEndPoint and the data server where RDF is stored.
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
* organisation_name
* organisation_path
* organisation_uri_domain
* organisation_uri_resource
* organisation_logo
* organisation_catalog_url

## Table aliada.organisation_data_server_configuration
This table contains the following fields:
* organisation_name
* linking_config_file
* tmp_dir
* linking_client_app_bin_dir
* sparql_endpoint_uri
* sparql_endpoint_login
* sparql_endpoint _password
* graph_uri
* rdf_sink_folder
* rdf_sink_login 
* rdf_sink_password
* store_ip
* store_sql_port
* sql_login
* sql_password
* dataset_base
* isql_command_path
* isql_commands_file
* isql_commands_file_default

## Table aliada.profile
This table contains the following fields:
* profile_id
* profile_name
* profile_type_code
* profile_description
* metadata_scheme_code
* file_type_code
* file_format_code
* character_set_code

## Table aliada.template
This table contains the following fields:
* template_id
* template_name
* template_description

## Table aliada.xml_tag
This table contains the following fields:
* xml_tag_id
* xml_tag_mandatory
* xml_tag_description
* xml_tag_type_code

## Table aliada.template_xml_tag 
This table contains the following fields:
* template_id
* xml_tag_id

## Table aliada.t_character_set
This table contains the following fields:
* character_set_code
* character_set_name
* character_set_description

## Table aliada.t_external_dataset
This table contains the following fields:
* external_dataset_code
* external_dataset_name
* external_dataset_description

## Table aliada.t_file_format
This table contains the following fields:
* file_format_code
* file_format_name
* file_format_description

## Table aliada.t_file_type
This table contains the following fields:
* file_type_code
* file_type_name
* file_type_description
* file_type_conversion_file

## Table aliada.t_metadata_scheme
This table contains the following fields:
* metadata_code
* metadata_name
* metadata_description
* metadata_conversion_file

## Table aliada.t_profile_type
This table contains the following fields:
* profile_code
* profile_name
* profile_description

## Table aliada.t_user_role
This table contains the following fields:
* user_role_code
* user_role
* user_role_descprition

## Table aliada.t_user_type
This table contains the following fields:
* user_type_code
* user_type
* user_type_description

## Table aliada.t_xml_tag_type
This table contains the following fields:
* xml_tag_type_code
* xml_tag_type_name
* xml_tag_type_description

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
