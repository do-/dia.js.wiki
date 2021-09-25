Асинхронный метод API [[this.f_s]] для чтения файла в поточном режиме.

Параметры:
<table>
  <tr>
    <td>path
    <td>локальный путь к файлу
    <td>ранее сгенерированный [[this.f_s.construct_file_path]]
</table>

На выходе -- [поток для чтения](https://nodejs.org/docs/latest/api/stream.html#stream_readable_streams) соответствующего файла, если он был создан. В противном случае -- [поток из массива](https://nodejs.org/docs/latest/api/stream.html#stream_stream_readable_from_iterable_options) нулевой длины.