## Старайтесь не возвращать null из метода, лучше верните пустую коллекцию
Возвращая пустые коллекции или массивы, убедитесь, что при вызове базовых методов вроде size() или length() не возникнет NullPointerException. В классе `Collections` специально объявлены удобные реализации пустых списков, множеств и словарей: `Collections.EMPTY_LIST`, `Collections.EMPTY_SET` and `Collections.EMPTY_MAP`. Например:  

```
public List getOrders(Customer customer) {  
   List result = Collections.EMPTY_LIST;  
   return result;  
}
```

## Аннотация @NotNull


## Вызывайте методы equals() и equalsIgnoreCase() у известной строки литерала, а не у неизвестного объекта
Заменяйте 
`unknownObject.equals("knownObject")`
на
`"knownObject".equals(unknownObject)`

## Используйте null-безопасные методы и библиотеки
Существует множество опенсорсных библиотек, которые берут на себе тяжелое бремя проверки на null. Одна из наиболее распространенных — StringUtils от Apache Commons. Используя такие методы как StringUtils.isBlank(), isNumeric(), isWhiteSpace() и т.д. вы можете не беспокоится о возникновении NullPointerException.

