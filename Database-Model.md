## RNC Database Model

![RNC Model Database](http://rnc.humboldt.org.co/rnc_files/db_model.png)

The database has 22 tables, the most important are:

* **Usuario:** This table saves the user data like username, password, email and role (admin or entity).
* **Entidad:** This table has the entity data, this can be an institution or a natural person. It depends who is the collection's owner.
* **Registros:** It's an important table that saves the main information about the collection like the entity code and the collection number, these information are unique.
* **Registros_update:** This table saves the information about each register's collection, a register can be new or upgraded but never it's eliminated.
* **Dilegenciadores:** This table saves the information about the people who creates a new register or a new entity.
* **Contactos:** This table saves the information about the collection's contact.
* **Archivos:** This table saves the information about the register's files that have been attached to the form.
* **Composicion_general:** This table saves the taxonomic information of the register.
* **Tamano_coleccion:** This table saves the information about the collection's types of preservation.
* **Tipos_en_coleccion:** This table saves the information about the types in the collection and the information about the Biological groups of the collection.
* **Certificados:** This table saves the collection's certificate, this certificate is created when the register form is approved for the admin user.
* **Pqrs:** This table saves the user's requests and the admin user answer for each request.
* **Visitas:** This table saves the information about the visits that the institute makes in each entity.