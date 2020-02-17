Экземпляр данного обработчика (или его потомка, определённого в приложении) создаётся для вычисления ответа на каждый входящий HTTP-запрос.

Всем запускаемым из-под него процедурам [[Модули|модулей]] доступны следующие две переменные:

* <code>this.http.request</code> — входящий [https://nodejs.org/dist/latest/docs/api/http.html#http_class_http_clientrequest http.ClientRequest];
* <code>this.http.response</code> — формируемый [https://nodejs.org/dist/latest/docs/api/http.html#http_class_http_serverresponse http.ServerResponse].

В норме использовать их не следует, поскольку:
* параметры запроса обработчик разбирает и предоставляет в виде переменной <code>this.rq</code>;
* результат или ошибку на выходе процедуры он перехватывает и оформляет необходимым образом.