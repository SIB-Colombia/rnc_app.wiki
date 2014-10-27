![Folder Tree App](http://rnc.humboldt.org.co/rnc_files/tree_folder_rnc.png)

The app has been developed on Framework Yii and the folder structure is like the image above. The content of the folders are:

* **Assets:** The folder's content is generated automatic by the framework Yii and his function is to render the css styles.
* **Db:** The folder's contents are the database backup files.
* **Js:** This folder is only used by the framework Yii.
* **Protected:** This is the most important folder where is located all the application core. The content is composed by:
  * **Components:** This folder saves the Component's files, for example some plugins that the App needs to work.
  * **Config:** Inside the folder is located the configuration file **main.php**, where the app's parameter are configurated.
  * **Controllers:** This folder saves all the controller application files. The controller manage the actions over the application and manage the interaction with the Models.
  * **Extensions:** This folder saves the plugins to use in the App.
  * **Models:** This folder contains the App's Model files.
  * **Views:** This folder contains the App's views, each Controller has a folder view where the HTML code are located in different files.
* **Rnc_files:** This folder contains the different files that the user has upload to the App, for example the certificates files, the PQR's files, the register's files. The last files are located in the folder "Registros_Colecciones_Biologicas" and the name for each folder is composed of the collection's number and the collection's acronym.
* **Temp_rnc:** This folder contains temporal files that the App uses.
* **Themes:** This folder contains the templates folders for the sections like home, the login section and the admin panel section. The templates are a HTML and CSS structure common for different sections in the App.