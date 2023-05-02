### `The exception occurred while attempting to log: file_put_contents(/var/www/html/storage/framework/sessions`
Ejecutar el siguiente comando dentro del docker:

`chmod 777 -R ./storage/framework/sessions`

Lo mismo aplica para el mismo error con distintos directorios.