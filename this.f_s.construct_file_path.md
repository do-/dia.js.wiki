Метод API [[this.f_s]], генерирующий новый путь относительно корня хранилища файлов.

Параметры:
<table>
  <tr>
    <td>id
    <td>уникальный номер объекта
    <td>обычно uuid записи БД, соответствующей файлу
  <tr>
    <td>fn
    <td>исходное имя файла
    <td>например, "Документ1.docx"
  <tr>
    <td>o
    <td>произвольный набор опций
    <td>в базовой реализации не используется
</table>

Вызов <code>this.f_s.construct_file_path (in, fn, o)</code> сводится к вызовам:

* [[this.f_s.construct_directory_path||<code>this.f_s.construct_directory_path (in, fn, o)</code>]]