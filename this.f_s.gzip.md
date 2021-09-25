Асинхронный метод API [[this.f_s]] для сжатия файла.

Параметры:
<table>
  <tr>
    <td>path
    <td>локальный путь к файлу
    <td>ранее сгенерированный [[this.f_s.construct_file_path]]
  <tr>
    <td>options
    <td>опции [zlib.createGzip](https://nodejs.org/docs/latest/api/zlib.html#zlib_zlib_creategzip_options)
    <td>по умолчанию `{level: 9}`
</table>

На выходе -- локальный путь вновь созданного файла.

