## Create the Database

The first step that you have to do is create the database on the server or on your PC, you need the SQL file with the information updated. You can request the backup file to the administrator or create a backup with the next code:

`[user@localhost /]$ mysqldump -h localhost -u user_bd -p rnc_db > rnc_db_backup.sql`

Then you need to create the database on your server, you can use the next code:

`[user@localhost /]$ mysql -h localhost -u user -p`

`[user@localhost /]$ create database rnc_db;`

`[user@localhost /]$ use rnc_db;`

`[user@localhost /]$ source [ruta]/rnc_db_backup.sql;`

If you prefer import the database with PhpMyAdmin is possible only if the backup file weight is less 40 MB.

## Clone the repository

The second step is to clone the repository and put the files on the server. You can clone the repository with the line:

`sudo git clone https://github.com/SIB-Colombia/tnc_app.git`

Or you can do it directly on the Github web page. Now you have to put the files in the root of the server, but before you should verify that the folder _"Framework"_ are located in the root, all the Yii Apps needs this folder to work.

The folder root should looks like this:

> [user@localhost www]$ ls -l 

> total 2

> drwxr-xr-x 19 user user 4090 Feb 8  2014 framework

> drwxr-xr-x 6  user user 4090 Feb 8  2014 rnc_app

## RNC App Configuration

The configuration file is located in the folder _Config_ with the name _main.php_:

`[user@localhost rnc_app]$ cd protected/config`

Inside the file you need to check the database parameters:

> 'db' => array(

>    'connectionString' => 'mysql:host=localhost;port=3306;dbname=rnc_db',

>    'username' => 'user',

>    'password' => 'xxxx',

>    'charset' => 'utf8',

>    'enableProfiling'=>true,

>    'enableParamLogging'=>true,

> )

You need to check the mail parameters too, because these information is necessary for the system can send the mails:

> 'components' => array(

> 'mail' => array(

> 'class' => 'ext.yii-mail.YiiMail',

> 'transportType' => 'smtp',

> 'transportOptions' => array(

> 'host' => 'smtp.dominio.com',

> 'username'=>'user@dominio.com',

> 'password'=>'xxxxx',

> 'port'=>'465',

> 'encryption' => 'ssl'

> ),

> 'viewPath' => 'application.views.mail',

> ),

