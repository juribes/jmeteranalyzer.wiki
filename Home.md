Welcome to the jmeteranalyzer wiki!


Here you will find some important information to configure and use jmeteranalyzer.

It is recomended but not mandatory do these configurations in PHP and MySQL

PHP:
File: xampp\php\php.ini (in a XAMPP server)
-------------------------------------
max_execution_time = 600
max_input_time = 360
post_max_size = 80M
upload_max_filesize = 80M
default_socket_timeout = 360

MySQL
File: xampp\mysql\bin\my.ini
-------------------------------------
max_allowed_packet = 100M

This configurations are done to let PHP and MySQL handle big requests and heavy processes.

In the file: \jmeteranalyzer\services\configuracion.php you should configure you Database 

    $db_host		=	"localhost";
    $db_user		=	"juribe";
    $db_password	=	'nombre y otorgar';
    $db_database	=	"k12_results";
