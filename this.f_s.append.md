Асинхронный метод API [[this.f_s]], приписывающий отрезок в конец файла.

Параметры:
<table>
  <tr>
    <td>path
    <td>локальный путь к файлу
    <td>ранее сгенерированный [[this.f_s.construct_file_path]]
  <tr>
    <td>chunk
    <td>приписываемый фрагмент
    <td>
  <tr>
    <td>encoding
    <td>кодировка
    <td>необязательный параметр
</table>

На момент вызова метода файл может не существовать. На выходе -- размер файла после приписывания, в байтах.

Если указан <code>encoding</code>, то <code>chunk</code> предварительно преобразуется функцией [Buffer.from](https://nodejs.org/docs/latest/api/buffer.html#buffer_static_method_buffer_from_string_encoding).