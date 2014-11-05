## RNC Aditional libraries

The RNC App has some libraries for support some functions like Mail system, create Excel files and Pdf files. These libraries are located in the _extensions_ folder.

### Yii-Mail

This library is used to send notification's mails and you can create mail templates for common mails. First you need configurate the parameters in the _main.php_ file in the Components section:

> 'components'=>array(

> 'mail' => array(

> 'class' => 'ext.yii-mail.YiiMail',

> 'transportType' => 'smtp',

> 'transportOptions' => array(

> 'host' => 'smtp.dominio.com',

> 'username'=>'user@dominio.com',

> 'password'=>'xxxx',

> 'port'=>'465',

> 'encryption' => 'ssl'

> ),

> 'viewPath' => 'application.views.mail',

> ),

An example to use the library in a controller functions: 

* First you need to create an array with the emails:

`$mails = array(0 => $model->email,1 => 'user@dominio.com');`

* Then you need to create an array with the model who has the information:

`$params = array('data' => $model);`

* You need to create a file with the mail template inside the _views/mail_ folder, for example:

