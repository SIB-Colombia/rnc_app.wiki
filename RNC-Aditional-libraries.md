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

`[user@localhost views]$ cd mail`

`[user@localhost mail]$ ls`

`viewMail.php`

* Now you can create a Masssage with the library:

`$message = new YiiMailMessage;`

`$message->view	= "viewMail";`

`$message->subject = 'Confirmation mail '.$model->name.'- RNC App';`

`$message->from	= 'app@dominio.com';`

`$message->setBody($params,'text/html');`

`$message->setTo($mails);`

* After you have the Message model you can send the email with:

`Yii::app()->mail->send($message);`

For more information you can see [YiiMail Extension](http://www.yiiframework.com/wiki/468/send-mail-using-yiimail-extension/)

### PHPExcel

With this library you can create Excel files in PHP. The RNC App uses this library to create a report file with the collections information. The aplication uses the library in controller's functions:

* First you need to include the library in the function:

`$phpExcelPath = Yii::getPathOfAlias('ext.phpexcel.Classes');`

`spl_autoload_unregister(array('YiiBase','autoload'));`

`include($phpExcelPath . DIRECTORY_SEPARATOR . 'PHPExcel.php');`

* Now you have to create an object of PHPExcel:

`$objPhpExcel = new PHPExcel();`

* Now you have to give the control to Yii:

`spl_autoload_register(array('YiiBase','autoload'));`

* Then you have to change the PhpExcel parameters:

`$objPhpExcel->getProperties()->setCreator("Entity Example")`

`->setTitle("File Title")`

`->setSubject("Subject Message")`

`->setDescription("File Description");`

* Now you can change the name of the sheet:

`$objPhpExcel->getActiveSheet()->setTitle('Reporte RNC');`

* With the next code you can put some value in a Cell:

`$objPhpExcel->setActiveSheetIndex(0) -> setCellValue("A2", $value);`

* Then you need to change the headers:

`header('Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet');`

`header('Content-Disposition: attachment;filename="ReporteRnc.xlsx"');`

`header('Cache-control: max-age=1');`

* The last step is to create an object writer and save the file:

`$objWriter = PHPExcel_IOFactory::createWriter($objPhpExcel, 'Excel2007');`

`$objWriter->save("Path".DIRECTORY_SEPARATOR."ReportFile.xlsx");`

For more information visit [PHPExcel ](https://github.com/PHPOffice/PHPExcel)