# Структура Xml-документа
Примерно так выглядит обычный xml-документ:
```xml
<?xml version="1.0" encoding="utf-8"?>
<people>
    <person id="110" status="alive">
        <!--Demo comment-->
        <firstname>John</firstname>
        <lastname>Doe</lastname>
        <status>alive<!--amazing--></status>
    </person>
</people>
```
Эта структура называется DOM (Document Object Model) - Объектная Модель Документа. Каждый ее компонент имеет свое название:
* Первая строка - объявление
* \<people\> - корневой элемент
* \<person\> - дочерний элемент с двумя атрибутами (id и status) и сложным содержимым
* \<!--...--\>комментарий
* \<firstname\> и \<lastname\> - дочерние элементы с простым текстовым содержимым
* \<status\> - дочерний элемент, одновременно содержащий и текст, и комментарий

# Работа с Xml в .Net
В .Net для работы с Xml используется технология **Linq to Xml**. Ее архитектура состоит из двух частей:
1. _X-DOM (модель документа)_
2. _Набор запросов к модели для получения данных_

Модель X-DOM состоит из классов, каждый из которых олицетворяет элемент
структуры Xml-документа:
* _XDocument_ - собственно, документ с присущим документу функционалом вроде
сохранения;
* _XElement_ - элемент документа. Неважно, корневой или дочерний;
* _XAttribute_ - атрибут элемента;
* _XComment_ - комментарий;
* _XText_ - конечное текстовое содержимое элемента

В основе этих классов лежит цепочка абстрактных классов: XObject ◄ XNode ◄ XContainer

Вместе они образуют следующую структуру:

                         XObject
                            ▲
                 ┌──────────┴──────┐
                 │                 │
            XAttribute           XNode
                                   ▲
            ┌─────────┬────────────┼───────────┬───────────────────┐
            │         │            │           │                   │
         XText    XDocumentType    │   XProcessingInstruction   XComment
            ▲                      │
            │                  XContainer
            │                      ▲
         XCData                    │
                            ┌──────┴───────┐
                            │              │
                         XElement      XDocument ──── XDeclaration


# Примеры

### Создание и запись в файл
**Пример 1.** Сначала полностью формируем документ, а потом разом записываем его в файл. Недостаток в том, что документ формируется в оперативной памяти и, если он очень большой, программа исчерпает доступный ей лимит памяти и выдаст исключение.
```c#
var doc = new XDocument();
var root = new XElement("people");

int id = 0;
foreach (var p in People)
{
    id++;
    XElement person =
        new XElement("person", new XAttribute("id", id),
            new XElement("name", p.Name),
            new XElement("sex", p.Sex),
            new XElement("age", p.Age),
            new XElement("address", p.Address)
        );
    root.Add(person);
}
doc.Add(root);
doc.Save(path);
```
Показанный стиль создания структуры называется "функциональным построением", когда внутрь элемента передаются другие объекты произвольной степени вложенности. Удобно тем, что форматирование кода довольно похоже на структуру конечного документа.
Албахари C# 7.0, стр.464

**Пример 2.** Если документ очень большой, можно записать его построчно как обычный текстовый файл
```c#
using (var writer = new StreamWriter(path))
{
    writer.Write("<people>");
    for (int i = 0; i < howMany; i++)
    {
        var p = CreatePerson();
        var elem =
            new XElement("person", new XAttribute("id", i + 1),
                new XElement("name", p.Name),
                new XElement("sex", p.Sex),
                new XElement("birth", p.Birth.ToShortDateString()),
                new XElement("country", p.Country),
                new XElement("address", p.Address)
            );
        writer.Write(elem.ToString());
    }
    writer.Write("</people>");
}
```

### Чтение из файла
**Пример 1.** Чтение Xml-документа и формирование объекта из считанных данных
```c#
var doc = XDocument.Load(file);
var root = doc.Elements();

foreach (var person in root.Elements())
{
    var guest = new guest()
    {
        id = int.Parse(person.Attribute("id").Value),
        name = person.Element("name").Value,
        birth = DateTime.Parse(person.Element("birth").Value),
        sex = person.Element("sex").Value,
        country = person.Element("country").Value,
        address = person.Element("address").Value
    };
}
```