# User manual
## Login page
This is the starting page of ALIADA. To access to the ALIADA tool it's necessary a correct username and password. Also there will be the option to chose the language, using the flags at the bottom of the page. 
![Logon](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/logon.png)

## Welcome page 
This is the welcome page that is displayed after access correctly to ALIADA. It shows the different tasks that ALIADA can do. First, some option will be disable because some tasks must be done before them.
![Welcome](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/welcome.png)

## Institution configuration
This page gives the option to change the configuration of the institution as: the place where the uploaded files will be located, the logo of the institution... When the user has made the changes, he has to click the edit button to take effect this changes. If the changes has been applied well, it will display a changes apply message, otherwise it will show an error message. At the bottom, it’s the users’ button to access to the users' page and a next button to advance to the file importation page. 
![Institution configuration](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/institutionConfiguration.png)

## Users' page
This page allows to manage the users: adding, editing or deleting them.
![Users](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/users.png)

### Add User
To create a new user the ALIADA user must click the add button first to display the form and then, complete it with the correct values, among them a valid e-mail. Finally,  click the add button. If any value is wrong it will display an error message.
![Add user](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/usersAdd.png)

### Edit User
To edit a user the ALIADA user must select a user from the list and then click the edit button. After that the user must do the changes and click the edit button.
![Edit user](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/usersEdit.png)

### Delete user
To delete a user the ALIADA user must select a user from the list and click the delete button.

## File importation
This page imports and validates the file that will be used in the process. These files are validated depending in their format so there are different kinds of validation. These validations are defined in the profiles that can be selected. So if the user tries to import a MARC bibliographic file he must select a corresponding profile for it and then click the import file. After importation, ALIADA will provide a message with the information of the process. Also, there is another button to guide you to the profile management page.
![Import file](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/import.png)

## Profiles management
This page functionality is very similar to the users' page, it allows to add, edit and delete profiles. These profiles will be used in the file importation.
![Profile list](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/profileList.png)

### Add profile
To add a profile the user must click the add button to display the form and then complete it and click the add button. If any value is wrong it will display an error message.
![Profile](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/profile.png)

### Edit profile
To edit a profile the user must select a profile from the list and then click the edit button. After that the user must do the changes and click the edit button.

### Delete profile
To delete a profile the user must select a profile from the list and click the delete button.

## Conversion to RDF
This page does the conversion to RDF of the records of the imported file. This step comes after the file has been imported in file importation, if there isn’t any file imported there is nothing to convert. This conversion can be different depending on the template selected. To go to the management of the templates the user can click the templates button. Once the necessary template is selected the user can click the RDF-ize button to start the conversion.
![Conversion to RDF](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/conversion.png)

After, that it will show a check button, to check the status of the conversion. 
![Conversion to RDF](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/conversionChecked.png)

## Template management
This pages functionality is very similar to the profile management it allows to add, edit and delete templates. These templates will be used in the RDF conversion.
![Templates management](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/templates.png)

### Add template
To add a template the user must click the add button to display the form and then fill the gaps, select the fields that he wants to take into account and click the add button.
![Add template](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/addTemplate.png)

### Edit template
To edit a template the user must select a template from the list and then click the edit button. After that the user must do the changes and click the edit button.
![Edit template](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/editTemplate.png)

### Delete template
To delete a template the user must select a template from the list and click the delete button.

## Check conversion
In this section it’s possible to see the information of the conversion process. The user must be checking the state until the conversion process finish. Then, it will be displayed a new button to advance. To the link discovery process or the URI creation.
![Check conversion](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/checkRDF.png)

## Link discovery
This step looks for links in datasets as: DBpedia, Geonames, Freebase, BNB, BNE, Europeana, NSZL and MARC Codes List. To start the discovery job the user should click the link button. Then, it will show the check button to get the discovery information.
![Linking page](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/linking.png)

## Link discovery information
This page shows the information of the discovery process. It includes the number of links generated and how much generates each dataset. Also, it shows the status of the process which can be:
* Idle: the process hasn´t started yet.
* Running: the process is still running.
* Finished: the process has finished.
![Linking information](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/linkingStatus.png)

## URI creation
This page makes the URIs of ALIADA’s dataset dereferenceable. For that the user must click the create URIs button. Then, it will appear a new button called check to see the state of the process.
![URI creation](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/uriCreation.png)

## URI creation information
In this page you can check the information of the state of the URI creation process.
![URI creation information](https://github.com/ALIADA/aliada-tool/blob/master/aliada/src/site/screenshots/uriCreationInfo.png)