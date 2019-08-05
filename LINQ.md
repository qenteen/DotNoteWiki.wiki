Раздел|Подраздел
---|---
<a href="#common">Общая информация</a>|
<a href="#syntax">Виды синтаксиса Linq</a>|
<a href="#mechanics">Механики выполнения запросов</a>|
-|<a href="#lazyExec">Отложенное выполнение</a>
-|<a href="#catchVars">Захват переменных в запросах</a>
-|<a href="#locandintdiff">Отличие локальных и интегрированных запросов</a>
<a href="#combining">Комбинирование запросов</a>|
-|<a href="#intoKeyword">Ключевое слово into</a>
-|<a href="#queryPacking">Упаковка запросов</a>
-|<a href="#subqueries">Подзапросы</a>
-|<a href="#letKeyword">Ключевое слово let</a>
<a href="#commandDescr">Описание команд</a>|
-|<a href="#filtering">Фильтрация (.Where, .Contains, .StartsWith, .EndsWith, .Any, All, SequenceEqual, .Take, .Skip, .TakeWhile, .SkipWhile, .Distinct)</a>
-|<a href="#projection">Проекция (.Select)</a>
-|<a href="#ordering">Упорядочивание (.OrderBy, .ThenBy, .OrderByDescending, .ThenByDescending)</a>
-|<a href="#grouping">Группировка (.Group)</a>
-|<a href="#aggregation">Аггрегация (.Count, .LongCount, .Min, .Max, .Sum, .Average, .Aggregate)</a>
-|<a href="#sequenceCommands">Операции над множествами (.Concat, .Union, .Intersect, .Except, .First, .Last, .ElementAt, .Single, .DefaultIfEmpty)</a>
-|<a href="#casting">Методы преобразования (.OfType, .Cast, .ToArray, ToList, .ToDictionary, .ToLookup)</a>
-|<a href="#generation">Методы генерации (.Empty, .Range, .Repeat)</a>
<a href="#examples">Примеры</a>|
-|<a href="#innerjoincomm">Inner join-подобная операция</a>


# <a name="common">Общая информация</a>
Для использования Linq-запросов нужно подключить пространство имен System.Linq

Linq поддерживает две архитектуры запросов:
* _"Локальные запросы"_ - работают с коллекциями, хранящимися в локальных переменных и реализующих IEnumerable\<T\> (массивы, списки, словари и т.д.)
* _"Интерпретируемые запросы"_ - работают с коллекциями, которые наполняются данными из удаленных источников (например, с SQL Server) и реализуют IQueryable\<T\>

Запрос не модифицирует исходную последовательность, запросы можно собирать в цепочки

# <a name="syntax">Виды синтаксиса Linq</a>

* _**"Текучий синтаксис"**_ (fluent):
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
var filter = names
    .Where(n => n.Contains("a"))
    .OrderBy(n => n.Length);
```
Исходная последовательность попадет на вход команды Where, которая пройдется по каждому имени и, если оно содержит букву "a", то добавит его в выходную последовательность. Когда все имена будут обработаны командой Where, полученная последовательность попадет на вход команды OrderBy, которая вернет отсортированную последовательность. Переменная n является локальной для каждой операции и представляет собой **очередной элемент последовательности**, в данном случае это имена. 

* _**"Синтаксис запросов"**_:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
var filter = from n
             in names
             where n.Contains("a")
             orderby n.Length
             select n;
```

* _**"Смешанный синтаксис"**_:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
var count = (from n in names where n.Contains("a") select n).Count();
```
Синтаксисы в большинстве случаев взаимозаменяемы, хотя в зависимости от задачи какой-то определенный вид может быть удобнее. Например, смешанный синтаксис иногда позволяет сделать запрос визуально более наглядным:
```c#
// Выбрать имена с минимальной длиной
string[] names = { "Tom", "Harry", "James", "Mary", "Jay" };

var fluentStyle = names.Where(n => n.Length == names.Select(ni => ni.Length).Min());

var mixedStyle = from n in names
                 where n.Length == names.Select(ni => ni.Length).Min()
                 select n;
```
Однако синтаксис запросов бывает значительно удобнее, особенно когда приходится соединять несколько источников или иметь дело с несколькими переменными диапазона или выбирать не одно единственное значение, а несколько в анонимный тип или специально заведенный собственный тип.

# <a name="mechanics">Механики выполнения запросов</a>
Несмотря на ранее сказанное, что операция возвращает последовательность, в переменных из примеров выше еще нет никаких данных, а только запросы, которые позволяют их получить. Это связанно с механикой отложенного выполнения.

### <a name="lazyExec">Отложенное выполнение</a>
```c#
var nums = new List<int>(5) { 3, 2, 4, 1 };

// Запрос описан, но еще не выполнен
var odds = nums.Where(n => n%2 != 0).OrderBy(n => n); 
nums.Add(5);

// Выполнение начинается здесь, поэтому 5 участвует в сравнении
foreach (var num in odds)
{
    Console.WriteLine(num);  // 1, 3, 5
}
```
В odds мы поместили запрос. Это еще не набор данных, а только ряд инструкций, сообщающий, какие действия нужно применить к исходной последовательности (nums), чтобы получить результат. Таким образом, запрос выполняется не когда он написан, а когда мы обращаемся к нему, пытаясь получить данные. Это называется _**отложенным**_ или _**ленивым**_ (lazy) выполнением.

При этом, раз odds - это только инструкция как из исходной последовательности получить результирующую, то если нам понадобится еще раз получить данные, то вся цепочка операций должна выполниться с самого начала. Если она длинная и содержит сложную логику, то это может занимать много времени.

В итоге мы получаем одновременно как плюс (в примере не теряем элемент, добавленный в исходную последовательность уже после написания запроса), так и минус от отложенного выполнения. Впрочем, от минуса легко избавиться - для этого нужно в конец запроса добавить команду сохранения результата в массив или список с помощью <a href="#toArray">методов **.ToArray()** или **.ToList()**</a>. Это приведет к немедленному выполнению запроса и результат сохранится в переменную. Тогда поведение примера поменяется следующим образом:
```c#
var nums = new List<int>(5) { 3, 2, 4, 1 };

// Теперь odds уже не просто инструкция, а непосредственно сами данные
var odds = nums.Where(n => n%2 != 0).OrderBy(n => n).ToList();
nums.Add(5);  // Поэтому 5 не участвует в запросе

foreach (var num in odds)
{
    Console.WriteLine(num);  // 1, 3
}
```

### <a name="catchVars">Захват переменных в запросах</a>
С отложенным выполнением связан еще один важный момент. Но перед его рассмотрением познакомимся с построением запроса "в несколько шагов". До этого мы применяли последовательно несколько запросов, выстраивая из них цепочку в явном виде (nums.Where(...).OrderBy(...)), поэтому следующий способ может показаться неочевидным. Вот программа, которая должна удалять из строки все гласные буквы:
```c#
IEnumerable<char> phrase = "You expect string with no vowels";
string vowels = "aeiou";

// Здесь запрос формируется
for (int i = 0; i < vowels.Length; i++)
{
   phrase = phrase.Where(l => l != vowels[i]);
}

// Здесь запрос выполняется, когда мы начинаем обращаться к данным
foreach (var c in phrase)
{
   Console.Write(c);
}
```
Каждый шаг цикла "заворачивает" предыдущую цепочку в новый запрос. В итоге после цикла получается запрос, по виду напоминающий такую конструкцию:
```c#
phrase = phrase
    .Where(l => l != vowels[i])
    .Where(l => l != vowels[i])
    .Where(l => l != vowels[i])
    .Where(l => l != vowels[i])
    .Where(l => l != vowels[i])
```
А вот что будет вместо i, сейчас разберемся. Начнем с того, что программа не работает, она выдает исключение System.IndexOutOfRangeException: "Индекс находится вне границ массива." Почему? Потому что значения переменных, используемых в запросе, берутся те, которые есть на момент выполнения, а не на момент написания запроса. Следовательно, i в момент выполнения имеет значение 5 и запрос выглядит так:
```c#
phrase = phrase
    .Where(l => l != vowels[5])
    .Where(l => l != vowels[5])
    .Where(l => l != vowels[5])
    .Where(l => l != vowels[5])
    .Where(l => l != vowels[5])
```
вместо ожидаемого
```c#
phrase = phrase
    .Where(l => l != vowels[0])
    .Where(l => l != vowels[1])
    .Where(l => l != vowels[2])
    .Where(l => l != vowels[3])
    .Where(l => l != vowels[4])
```

Чтобы программа заработала, нужно изменить способ передачи буквы в запрос:
```c#
IEnumerable<char> phrase = "You expect string with no vowels";
string vowels = "aeiou";

for (int i = 0; i < vowels.Length; i++)
{
   char vowel = vowels[i];
   phrase = phrase.Where(l => l != vowel);
}
```
Теперь переменная vowel создается заново в каждом шаге цикла и уничтожается в конце шага. Но из-за механизма работы замыканий (Албахари, C# 7.0, стр.177) ее значение сохраняется в лямбда-выражении, используемом в запросе, и запрос получает свой правильный вид:
```c#
phrase = phrase
    .Where(l => l != 'a')
    .Where(l => l != 'e')
    .Where(l => l != 'i')
    .Where(l => l != 'o')
    .Where(l => l != 'u')
```
А вот еще способ написать этот цикл:
```c#
IEnumerable<char> phrase = "You expect string with no vowels";
string vowels = "aeiou";

foreach (var vowel in vowels)
{
    phrase = phrase.Where(l => l != vovel);
}
```
Через регулярные выражения:
```c#
string phrase = "String with no vowels";
var r = string.Join(" ", phrase.Split().Select(s => Regex.Replace(s, "[aeoui]", "")));
```

### <a name="locandintdiff">Локальные и интерпретируемые запросы</a>
Самое важное практическое отличие в том, что интерпретируемые запросы ограничены функционалом СУБД, в синтаксис которой они транслируются. Например, есть EF-таблица со списком людей и нужно выбрать всех, у кого имя соответствует некоторому шаблону. Просто написать через регулярное выражение не получится, потому что СУБД не знает регулярных выражений. По этой же причине нельзя внутри запроса к такой таблице использовать какие-то свои методы преобразования - потому что все это не сможет транслироваться в SQL-запрос.

Такие задачи решаются в два шага - сначала пишется запрос, который может полностью транслироваться в SQL, а затем к нему применяется метод _**AsEnumerable()**_ и остаток вычислений уже производится локально. Кроме того, можно использовать методы ToArray или ToList для получения локальной последовательности, но AsEnumerable() может быть предпочтительнее из-за того, что он не приводит к немедленному вычислению результата
```c#
IEnumerable<guest> guests = _hotel.guest.AsEnumerable()
    .Where(g => Regex.IsMatch(g.name, pattern);

guests = ApplyBirthFilter(guests, birth);
```

# <a name="combining">Комбинирование запросов</a>
При написании запроса в стиле "синтаксис запросов", он всегда должен заканчиваться операцией проекции (select) или группировки, после которой не могут следовать другие операции и приходится начинать новый запрос. Например, нужно удалить из слов в строке все гласные и выбрать слова, в которых осталось больше трех букв:
```c#
string phrase = "String with no vowels";

var noVowels = from w in phrase.Split()
               select Regex.Replace(w, "[aeoui]", "");

var lenFilter = from w in noVowels 
                where w.Length > 3 
                select w;
```
Используя стиль "синтаксис запросов" пришлось решать задачу в два шага. Однако есть два способа обойтись одним шагом.

### <a name="intoKeyword">Ключевое слово into</a>
Первый - ключевое слово **into**. Его можно использовать только после select и group:
```c#
string phrase = "String with no vowels";
var result = from w in phrase.Split()
             select Regex.Replace(w, "[aeoui]", "")
             into noVowels
             where noVowels.Length > 3
             select noVowels;
```

### <a name="queryPacking">Упаковка запросов</a>
```c#
string phrase = "String with no vowels";
var result = from w in
                (from w in phrase.Split() 
                 select Regex.Replace(w, "[aeoui]", ""))
             where w.Length > 3
             select w;
```
Несмотря на внешнюю схожесть, упаковка запросов и _**подзапросы**_ - разные вещи. Внутри упакованного запроса не видны переменные "внешнего" запроса, поэтому и там, и там в данном примере можно использовать одинаковое имя (w) для переменной диапазона.

### <a name="subqueries">Подзапросы</a>
Результат работы into и упаковки служит _источником данных_ для дальнейших действий в запросе. А результат работы подзапроса _используется в каком-то условии_ во внешнем запросе:
Задача - выбрать самые длинные слова в строке:
```c#
string phrase = "String with no vowels";
var result = from w in phrase.Split()
             where w.Length == (from wi in phrase.Split() select wi.Length).Max()
             select w;

// Текучий синтаксис
var longest = phrase.Split()
                .Where(w => w.Length == phrase.Split().Select(wi => wi.Length).Max());

// Более компактный способ
var alter = phrase.Split()
                .Where(w => w.Length == phrase.Split().Max(wi => wi.Length));
```
Таким образом, переменные внешнего запроса видны в подзапросе и поэтому переменные диапазона должны иметь разные имена (w и wi).

### <a name="letKeyword">Ключевое слово let</a>
Например, есть задача "Выбрать из строки слова, у которых после удаления гласных длина больше трех символов". Здесь понадобится сразу два слова - оригинальное для выбора и с удаленными гласными для анализа. В запросах можно выбирать данные в сложные типы:
```c#
string phrase = "String with no vowels";

var result = from w in phrase.Split()
             select new
             {
                 origin = w,
                 vowelless = Regex.Replace(w, "[aeoui]", "")
             };

var longer = from r in result
             where r.vowelless.Length > 3
             select r.origin;
```
С помощью ключевого слова **let** можно уложиться и в один запрос:
```c#
string phrase = "String with no vowels";
var result = from w in phrase.Split()
             let vowelless = Regex.Replace(w, "[aeoui]", "")
             where vowelless.Length > 3
             select w;
```
Оно вводит в запрос новую переменную, существующую "параллельно" с переменной запроса, так что они как бы образуют пару и поэтому можно, например, анализировать одну, а выводить другую. let позволяет вводить несколько переменных.

# <a name="commandDescr">Описание команд</a>

## ► <a name="filtering">Фильтрация</a>

### .Where
Возвращает последовательность из элементов, удовлетворяющих заданному условию:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
var ar = names.Where(n => n.Contains("ar"));  // Harry, Mary
var ar4 = names.Where(n => n.Contains("ar") && n.Length > 4);  // Harry
```
При работе с локальными коллекциями есть дополнительная возможность фильтрации по индексу элемента. Например, пропустить все элементы под четным индексом:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
var odds = names.Where((n, i) => i % 2 == 0);
```
### .Contains, .StartsWith, .EndsWith
Возвращают true, если элемент содержит указанное значение. 

► **.Contains** может использоваться не только в команде Where на конкретном элементе, как было показано ранее, но и на последовательности в целом, чтобы понять, включает ли хотя бы один элемент указанное значение:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
Console.WriteLine(names.Contains("z"));  // false
Console.WriteLine(names.Contains("o"));  // true
Console.WriteLine(names.Contains("Tom"));  // true
```
► **.StartsWith** и **.EndsWith** могут использоваться только на элементах:
```c#
Console.WriteLine("Hello".StartsWith("Hell"));  // true

string[] names = { "Tom", "Harry", "Mary", "Jay" };
var query = names.Where(n => n.StartsWith("To"));  // Tom
```

### .Any, All, SequenceEqual
► **Any** возвращает true, если хотя бы один элемент последовательности подходит под заданные условия. Похож на .Contains, но умеет проверять не только на строгое равенство. Хорошо подходит для работы с цифрами:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
bool hasLongNames = names.Any(n => n.Length > 3);  // true

int[] numbers = { 5, 8, 4, 1, 3, 12 };
Console.WriteLine(numbers.Any(n => n < 0));  // false
Console.WriteLine(numbers.Any(n => n == 5));  //true
```
С помощью Any можно проверять, есть ли в последовательности хотя бы один элемент:
```c#
if (names.Any())
    Console.WriteLine("Sequence is not empty");
```
В случае с базами данных, можно удобно выбрать, например, всех покупателей, у которых была хотя бы одна дорогая покупка:
```c#
from c in dataContext.Customers
where c.Purchases.Any(p => p.Price > 1000)
select c
```
► **All** поможет выбрать клиентов без единой дорогой покупки. Он возвращает true, только если все элементы последовательности подходят под заданное условие:
```c#
Customers.Where(c => c.Purchases.All(p => p.Price < 1000));
```
► **SequenceEqual** возвращает true, если обе последовательности идентичны:
```c#
string[] names1 = { "Tom", "Mary", "Harry", "Jay" };
string[] names2 = { "Tom", "Mary", "Harry", "Jay" };
Console.WriteLine(names1.SequenceEqual(names2));  // True
```
Параметризованная версия позволяет указать свое правило сравнения:
```c#
string[] names1 = { "Tom", "Mary", "Harry", "Jay" };
string[] names2 = { "TOM", "MaRy", "HaRRy", "JAY" };
Console.WriteLine(names1.SequenceEqual(names2, 
    StringComparer.CurrentCultureIgnoreCase)); // true
```

### .Take, .Skip
Выбирает/пропускает указанное количество элементов с начала последовательности. Могут использоваться в цепочке для выбора "из середины":
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
var first2 = names.Take(2);  // Tom, Harry
var but2 = names.Skip(2);  // Mary, Jay
var mid = names.Skip(1).Take(2);  // Harry, Mary
```

### .TakeWhile, .SkipWhile
Выбирают/пропускают элементы, пока выполняется заданное условие. Работают только с локальными коллекциями. Пропуск работает только для первых элементов - как только условие нарушается, все оставшиеся элементы выбираются без проверки, поэтому в примере Jay попадает в результат, хотя его длина меньше 4:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
            
var skipShort = names.SkipWhile(n => n.Length < 4);  // Harry, Mary, Jay
var takeShort = names.TakeWhile(n => n.Length < 4);  // Tom
var getLong = skipShort.TakeWhile(n => n.Length >= 4);  // Harry, Mary
```

### .Distinct
Устраняет дубликаты. Можно применить как к последовательности, так и к конкретным элементам:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay", "Tom" };
var uniqElems = names.Distinct();  // Tom, Harry, Mary, Jay

var uniqSymb = from n in uniqElems
               select n.Distinct()
               into nosame
               select string.Join("", nosame);  // Tom, Hary, Mary, Jay
                                                // из Harry пропала одна r
```
## ► <a name="projection">Проекция</a>

### .Select
В текучем синтаксисе в основном используется в случаях, когда нужно выполнить преобразование над последовательностью:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
var upper = names.Select(n => n.ToUpper());  // TOM, HARRY, MARY, JAY
var noTransform = names.Select(n => n);  // Tom, Harry, Mary, Jay
```
В синтаксисе запросов является обязательным (если нет group), даже если преобразований не требуется. Также используется для выбора в анонимные типы:
```c#
var noTransform = from n in names 
                  select n;

var toAnon = from n in names
             select new { name = n, len = n.Length };
```
При работе с локальными коллекциями предоставляет доступ к индексу элемента:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
var query = names.Select((n, i) => i + ":" + n);  // 0:Tom, 1:Harry и т.д.
```
Select позволяет строить иерархии:
```c#
DirectoryInfo[] dirs = new DirectoryInfo(@"C:\tmp").GetDirectories();
var query =
    from d in dirs
    where (d.Attributes & FileAttributes.System) == 0
    select new
    {
        DirectoryName = d.FullName,
        Created = d.CreationTime,
        Files = from f in d.GetFiles()
                where (f.Attributes & FileAttributes.Hidden) == 0
                select new { FileName = f.Name, f.Length}
    };

    foreach (var dir in query)
    {
        Console.WriteLine($"Directory: {dir.DirectoryName}");
        foreach (var f in dir.Files)
        {
            Console.WriteLine($"    {f.FileName}, len: {f.Length}");
        }
    }
```

## ► <a name="ordering">Упорядочивание</a>

### .OrderBy, .ThenBy
Возвращает последовательность, отсортированную по заданному условию:
```c#
string[] names = { "Tom", "Bill", "Adam" };
var sortedByName = names.OrderBy(n => n);  // Adam, Bill, Tom
var sortedByNameLen = names.OrderBy(n => n.Length);  // Tom, Bill, Adam
```
В текучем синтаксисе ThenBy позволяет задавать несколько условий сортировки:
```c#
var sorted = names.OrderBy(n => n.Length).ThenBy(n => n);  // Tom, Adam, Bill
```
В случае, когда надо применить несколько сортировок в синтаксисе запросов, это делается так:
```c#
var sorted = from n in names
             orderby n.Length, n
             select n;
```
Важно, что следующий пример не даст такого же результата - сортировка сначала выполнлится по алфавиту, а потом по длине, об этом следует помнить:
```c#
var sorted = from n in names
             orderby n.Length
             orderby n
             select n;
```
### .OrderByDescending, .ThenByDescending
Сортируют в обратном порядке, можно комбинировать с обычной сортировкой:
```c#
string[] names = { "Tom", "Bill", "Adam" };
var sorted = names.OrderByDescending(n => n.Length).ThenBy(n => n); // Adam, Bill, Tom
```
В ситаксисе запросов:
```c#
var sorted = from n in names
             orderby n.Length descending, n
             select n;  // Adam, Bill, Tom
```
В текучем синтаксисе есть возможность передавать алгоритм сравнения, который вы хотите использовать при сортировке (работает только для локальных объектов):
```c#
var caseIgnored = names.OrderBy(n => n, StringComparer.CurrentCultureIgnoreCase);
```
Такого же эффекта для синтаксиса запросов можно добиться следующим образом:
```c#
var caseIgnored = from n in names
                  orderby n.ToUpper()
                  select n;
```

## ► <a name="grouping">Группировка</a>

### .Group
Группирует элементы по заданному признаку, превращая плоскую последовательность в иерархическую. Например, сгруппируем файлы в указанной директории по расширению и выведем список расширений и файлов в виде иерархии:
```c#
var files = Directory.GetFiles(@"C:\tmp");
var byExt = files.GroupBy(f => Path.GetExtension(f));

foreach (var group in byExt)
{
    Console.WriteLine($"Extention: {group.Key}");
    foreach (var file in group)
    {
        Console.WriteLine($"    {Path.GetFileName(file)}");
    }
}
```
Группировка не сортирует элементы и не трансформирует. Чтобы получить в группах сортированные элементы, нужно сначала их сортировать, потом группировать, а трансформацию можно выполнить при группировке:
```c#
string[] names = { 
        "Tom", "James", "Adam", "Mike", 
        "John", "Natan", "Ted", "Nick"
    };

var grByFirstSym = from n in names
                   orderby n  // Сортируем до группировки
                   group n.ToUpper() by n.First()
                   into groupped
                   orderby groupped.Key
                   select groupped;
```
В текучем синтаксисе трансформацию при группировке можно сделать так:
```c#
var grByFirstSym = names.OrderBy(n => n)
    .GroupBy(n => n.First(), n => n.ToUpper());
```
В синтаксисе запросов удобно делать sql-аналог having, используя продолжение запроса и команду where. Также, при группировке не обязательно выбирать саму последовательность. Например, сгруппируем имена по первой букве и оставим только те группы, в которых больше одного имени. Выберем эти группы и количество имен в них:
```c#
string[] names = { 
        "Tom", "James", "Adam", "Mike", 
        "John", "Natan", "Ted", "Nick"
    };

var grByFirstSym = from n in names
                   orderby n
                   group n.ToUpper() by n.First()
                   into groupped
                   where groupped.Count() > 1
                   orderby groupped.Key
                   select new 
                   { 
                       key = groupped.Key.ToString(), 
                       cnt = groupped.Count() 
                   };
```
Используя анонимные типы, можно группировать сразу по нескольким полям:
```c#
var queryStyle = from n in names
                 group n by new { FirstSym = n.First(),
                                  Len = n.Length };

var fluentStyle = names
    .GroupBy(n => new { FirstSym = n.First(), Len = n.Length });
```

## ► <a name="aggregation">Аггрегация </a>

### .Count, .LongCount
Возвращает количество элементов в последовательности. Содержит параметризованную версию, позволяющую указать условие для подсчета. LongCount возвращает тип int64, нужен для огромных последовательностей с 2kkk элементов.
```c#
int totalCount = "pa55w0rd".Count();  // 8
int digitCount = "pa55w0rd".Count(c => char.IsDigit(c));  // 3
```
Если последовательность реализует интерфейс ICollection<T>, то .Count возвращает ее свойство Count. Таким образом, обращение к этой операции в большинстве случаев не приводит к проходу по всем элементам для подсчета и выполняется быстро.

### .Min, .Max
Возвращают минимальный и максимальный элементы последовательности:
```c#
string[] names = { "Tom", "Harry", "James", "Mary", "Jay" };
// Два способа вычислить минимальную длину имени
var minLen = names.Select(n => n.Length).Min();
minLen = names.Min(n => n.Length);
```
Вариация с параметром позволяет перед сравнением трансформировать элементы:
```c#
int[] numbers = { 1, 2, 10 };
int max = numbers.Max();  // 10
int maxByReminder = numbers.Max(n => n % 10);  // 2
```
Параметризованная версия также позволяет указывать, из какого поля нужно брать данные для сравнения в случае если элементы последовательности имеют сложный тип:
```c#
var people = new List<(int, string, int)>(3)
             {
                 ( 1, "Tom", 30 ),
                 ( 5, "Bob", 40 ),
                 ( 3, "Sam", 40 )
             };
            
var maxAge = people.Max(n => n.Item3);  // 40
```
Min и Max могут работать не только с числами, но и с другими типами, если они реализуют интерфейс IComparable<T>, например, со строками.

### .Sum, .Average
Возвращает сумму и среднее значение. В отличие от Min и Max, работают только с числами:
```c#
int[] numbers = { 3, 4, 2, 5 };
var avg = numbers.Average();  // 3.5
var sum = numbers.Sum();  // 14
```

### .Aggregate
Используется для построения своих собственных алгоритмов аггрегирования. Пример реализации обычного суммирования:
```c#
int[] numbers = { 3, 4, 2, 5 };
var sum = numbers.Aggregate(0, (total, n) => total + n);
```
Здесь 0 - начальное значение, n - очередной элемент последовательности, total - переменная накопления. Начальное значение можно не указывать, тогда за него неявно будет взят первый элемент последовательности.

## ► <a name="sequenceCommands">Операции над множествами</a>

### .Concat, .Union
Объединяют две последовательности в одну. Первый объединяет как есть, второй - без дубликатов:
```C#
string[] seq1 = { "One", "Two" };
string[] seq2 = { "Three", "Two" };

var concat = seq1.Concat(seq2);  // One, Two, Three, Two
var union = seq1.Union(seq2);  // One, Two, Three
```
### .Intersect, .Except
Intersect возвращают элементы, которые есть в обоих последовательностях. Except возвращает элементы, которые отсутствуют во второй последовательности:
```c#
var intersect = seq1.Intersect(seq2);  // Two
var except = seq1.Except(seq2);  // One
```

### .First, .Last, .ElementAt
Возвращает первый, последний и элемент в указанной позиции соответственно. First и Last имеют версии с параметром, задающим условие отбора:
```c#
string[] names = { "Tom", "Bill", "Adam" };
var first = names.First();  // Tom
var last = names.Last();  // Adam
var at1 = names.ElementAt(1);  // Bill
```
Если последовательность пустая или нет элемента с указанным индексом, выбрасывают исключение. На этот случай есть модификации FirstOrDefault, LastOrDefault, ElementAtOrDefault, которые возвращают значение по умолчанию вместо исключения. Для ссылочных типов значение по умолчанию null, для bool - false, для числовых 0.

### .Single
Если последовательность содержит только один элемент, то возвращает его. Если ни одного или больше одного - выбрасывает исключение:
```c#
string[] names = { "Tom", "Bill", "Adam" };
var name = names.Single();  // Исключение

string[] names = { "Tom" };
var name = names.Single();  // Tom
```
SingleOrDefault в случае с пустой последовательностью возвращает значение по умолчанию. Но если в последовательности больше одного элемента, все равно генерирует исключение.

### .DefaultIfEmpty
Если последовательность пустая, то возвращает последовательность, содержащую один элемент со значением по умолчанию. Если не пустая, то возвращает исходную последовательность в неизмененном виде.
> _требует доработки: "Применяется при написании плоских внутренних соединений. За деталями обращайтесь в раздел "Выполнение внешних соединений с помощью SelectMany" и "Плоские внешние соединения" главы 9_

## ► <a name="casting">Методы преобразования</a>

### .OfType, .Cast
> _В процессе_
### <a name="toArray">.ToArray, ToList, .ToDictionary, .ToLookup</a>
> _В процессе_

## ► <a name="generation">Методы генерации</a>

### .Empty
> _В процессе_
### .Range, .Repeat
> _В процессе_


# ► <a name="examples">Примеры</a>
### <a name="innerjoincomm">Inner join-подобная операция</a>
Есть последовательность guests с информацией о гостях и hosting с их проживаниями. Они связаны по id гостя. Нужно выбрать для каждого гостя историю его проживаний. Первые два примера выбирают только проживания, последние два дополнены информацией о госте
```c#
var f1 = hosting.Where(h => guests.Any(g => g.id == h.guest_id));

var q1 = from h in hosting
         where guests.Any(g => g.id == h.guest_id)
         select h;

var f2 = guests.Select(g => 
    new 
    { 
        guest = g, 
        hostings = hosting.Where(h => h.guest_id == g.id) 
    });

var q2 = from g in guests
         select new
         {
             guest = g,
             hostings = from h in hosting
                        where h.guest_id == g.id
                        select h
         };
```