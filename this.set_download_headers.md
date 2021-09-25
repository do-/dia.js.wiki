Метод [обработчика HTTP-запросов](Обработчик HTTP запросов), устанавливающий HTTP-заголовки `Content-Type`, `Content-Disposition`, а также `Content-Length` и `Content-Encoding` для ответа, выдающего файл на скачивание.

Варианты задания параметров:
```
 this.set_download_headers (Книга1.xlsx, 7429)       // имя и длина, в байтах

 this.set_download_headers ('not_yet_generated.csv') // если длина неизвестна: например, при генерации на лету

 this.set_download_headers ({
   file_name : '062021.xml',
   encoding  : 'gzip',
   size      :  542344, // при указании encoding - без учёта сжатия
 }) 

 this.set_download_headers ({
   file_name : 'hope_you_have_enough_disk_space.xml',
   encoding  : 'gzip',
                        // да, можно пересылать генерируемый текст, сжимая его по ходу дела
 }) 
```