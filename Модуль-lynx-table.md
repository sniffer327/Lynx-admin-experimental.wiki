# Колонка таблицы

```js
interface IItemColumn {
  header: string,
  data: string,
  pipe?: string,
  template?: IItemTemplate
}
```

**header** - Заголовок столбца

**data** - Поле для вывода значения

**pipe** - Фильтр для значения

**template** - шаблон