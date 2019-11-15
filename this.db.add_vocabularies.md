Добавление к заданному объекту одного или нескольких словарей данных: маленьких выборок, предназначенных для формирования HTML-элементов <code>SELECT</code> и подобных им деталей UI.

'''ВНИМАНИЕ''': для таблиц, у которых в модели данных указано  [https://github.com/do-/dia.js/wiki/%D0%9C%D0%BE%D0%B4%D0%B5%D0%BB%D1%8C#_-4 фиксированное содержимое], список берётся непосредственно из памяти, без обращения к БД.

Для остальных таблиц формируется запрос: по умолчанию на поля <code>id</code> и <code>label</code> с сортировкой по последнему, с возможностью переопределить это в опциях:

<pre>

 this.db.add_vocabularies (data, {
   roles: {},
   voc_orgs: {
     label  : 'label_full',
     filter : 'is_deleted=0',
     order  : 'ogrn',
   },
 })

 // data.roles    = [{id: 1, label: 'admin'}, ...]      // SELECT id, label FROM roles ORDER BY label
 // data.voc_orgs = [{uuid: '...', label: '...'}, ...]  // SELECT id, label_full AS label FROM roles ORDER BY orgn
 
</pre>