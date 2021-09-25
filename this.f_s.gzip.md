Асинхронный метод API [[this.f_s]] для сжатия файла.

Параметры:
<table>
  <tr>
    <td>path</td>
    <td>локальный путь к файлу</td>
    <td>ранее сгенерированный [[this.f_s.construct_file_path]]</td>
  </tr>
  <tr>
    <td>options</td>
    <td>опции zlib.createGzip
    <td>по умолчанию {level: 9}</td>
  </tr>
</table>

На выходе -- локальный путь вновь созданного файла.

опции zlib.createGzip см. (https://nodejs.org/docs/latest/api/zlib.html#zlib_zlib_creategzip_options)</td>