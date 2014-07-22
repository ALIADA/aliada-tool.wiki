# Introduction
The User Interface module provides the ALIADA’s capabilities to the end-user, these capabilities comprises ALIADA tool administration, content conversion to RDF and publication.

ALIADA´S target users are librarians, curators and IT staff using a library or collection management system (LMS/CMS). These professionals are usually non‐experts in Linked Data underneath technology, but as technical staff they have the know‐how in the specific data and standards used in their environment. Likewise, the Heads of the cultural institutions holding the data should decide what data will be published and what return they want after publishing the dataset.

To summarize, the user interface component will interact with the rest of the components of ALIADA to provide the user commands into ALIADA and to show ALIADA`s feedback to the user.

# Relational DDBB tables used
In this module, the end-user configure the different settings to work with the ALIADA's tool.
* `aliada`.`user`
* `aliada`.`organisation`
* `aliada`.`organisation_data_server_configuration`
* `aliada`.`profile`
* `aliada`.`template`
* `aliada`.`xml_tag`
* `aliada`.`template_xml_tag` 
* `aliada`.`t_character_set`
* `aliada`.`t_external_dataset`
* `aliada`.`t_file_format`
* `aliada`.`t_file_type` 
* `aliada`.`t_metadata_scheme`
* `aliada`.`t_profile_type`
* `aliada`.`t_user_role`
* `aliada`.`t_user_type`
* `aliada`.`t_xml_tag_type`

## Table aliada.user
* user_name
* user_password
* user_email
* user_type_code
* user_role_code

## Table aliada.organisation
* organisation_name
* organisation_path
* organisation_uri_domain
* organisation_uri_resource
* organisation_logo
* organisation_catalog_url

## Table aliada.organisation_data_server_configuration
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
* profile_id
* profile_name
* profile_type_code
* profile_description
* metadata_scheme_code
* file_type_code
* file_format_code
* character_set_code

## Table aliada.template
* template_id
* template_name
* template_description

## Table aliada.xml_tag
* xml_tag_id
* xml_tag_mandatory
* xml_tag_description
* xml_tag_type_code

## Table aliada.template_xml_tag 
## Table aliada.t_character_set
## Table aliada.t_external_dataset
## Table aliada.t_file_format
## Table aliada.t_file_type
## Table aliada.t_metadata_scheme
## Table aliada.t_profile_type
## Table aliada.t_user_role
## Table aliada.t_user_type
## Table aliada.t_xml_tag_type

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
