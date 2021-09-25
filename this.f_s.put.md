Асинхронный метод API [[this.f_s]], предоставляющий поток для записи в файл.

Параметры:
<table>
  <tr>
    <td>path
    <td>локальный путь к файлу
    <td>ранее сгенерированный [[this.f_s.construct_file_path]]
</table>

На выходе -- [поток для записи](https://nodejs.org/docs/latest/api/stream.html#stream_class_stream_writable) в соответствующий файл.