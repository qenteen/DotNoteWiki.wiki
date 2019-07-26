# Общая информация
Для использования Linq-запросов нужно подключить пространство имен System.Linq

Linq поддерживает две архитектуры запросов:
* _"Локальные запросы"_ - работают с коллекциями, хранящимися в локальных переменных и реализующих IEnumerable\<T\> (массивы, списки, словари и т.д.)
* _"Интерпретируемые запросы"_ - работают с коллекциями, которые наполняются данными из удаленных источников (например, с SQL Server) и реализуют IQueryable\<T\>

Запрос не модифицирует исходную последовательность, запросы можно собирать в цепочки

# Виды синтаксиса Linq

* _"Текучий синтаксис"_ (fluent):
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
var filter = names
    .Where(n => n.Contains("a"))
    .OrderBy(n => n.Length);
```
Исходная последовательность попадет на вход команды Where, которая пройдется по каждому имени и, если оно содержит букву "a", то добавит его в выходную последовательность. Когда все имена будут обработаны командой Where, полученная последовательность попадет на вход команды OrderBy, которая вернет отсортированную последовательность. Переменная n является локальной для каждой операции и представляет собой **очередной элемент последовательности**, в данном случае это имена. 

Несмотря на сказанное, что операция возвращает последовательность, в переменной filter в данном случае еще нет никаких данных, а только запрос, который позволяет их получить. Подробнее об этом - в разделе <a href="#execmechanics">механики выполнения</a>

* _"Синтаксис запросов"_:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
var filter = from n
             in names
             where n.Contains("a")
             orderby n.Length
             select n;
```

* _"Смешанный синтаксис"_:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
var count = (from n in names where n.Contains("a") select n).Count();
```
Синтаксисы взаимозаменяемы, хотя в зависимости от задачи какой-то определенный вид может быть удобнее. Например, смешанный синтаксис иногда позволяет сделать запрос визуально более наглядным:
```c#
// Выбрать имена с минимальной длиной
string[] names = { "Tom", "Harry", "James", "Mary", "Jay" };

var fluentStyle = names.Where(n => n.Length == names.Select(ni => ni.Length).Min());

var mixedStyle = from n in names
                 where n.Length == names.Select(ni => ni.Length).Min()
                 select n;
```

# Описание команд
### .Contains
Возвращает true, если последовательность содержит указанный элемент:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
Console.WriteLine(names.Contains("z"));  // false
Console.WriteLine(names.Contains("o"));  // true
Console.WriteLine(names.Contains("Tom"));  // true
```

### .Any
Похож на .Contains, но умеет проверять не только на строгое равенство. Хорошо подходит для работы с цифрами:
```c#
int[] numbers = { 5, 8, 4, 1, 3, 12 };
Console.WriteLine(numbers.Any(n => n < 0));  // false
Console.WriteLine(numbers.Any(n => n == 5));  //true
```

### .Where
Возвращает последовательность из элементов, удовлетворяющих заданному условию:
```c#
string[] names = { "Tom", "Harry", "Mary", "Jay" };
var ar = names.Where(n => n.Contains("ar"));  // Harry, Mary
var ar4 = names.Where(n => n.Contains("ar") && n.Length > 4);  // Harry
```

### .OrderBy
Возвращает последовательность, отсортированную по заданному условию:
```c#
string[] names = { "Tom", "Bill", "Adam" };
var sortedByName = names.OrderBy(n => n);  // Adam, Bill, Tom
var sortedByNameLen = names.OrderBy(n => n.Length);  // Tom, Bill, Adam
```

### .Select
Выполняет указанное преобразование над последовательностью:
```c#
string[] names = { "Tom", "Bill", "Adam" };
var upper = names.Select(n => n.ToUpper());  // TOM, BILL, ADAM
```

### .Take
Возвращает указанное количество элементов с начала последовательности:
```c#
string[] names = { "Tom", "Bill", "Adam" };
var first2 = names.Take(2);  // Tom, Bill
```

### .Skip
Пропускает указанное количество элементов от начала последовательности и возвращает остальные:
```c#
string[] names = { "Tom", "Bill", "Adam" };
var but1 = names.Skip(1);  // Bill, Adam
```

### .Reverse
Возвращает последовательность, содержащую элементы исходной в обратном порядке:
```c#
string[] names = { "Tom", "Bill", "Adam" };
var inverted = names.Reverse();  // Adam, Bill, Tom
```

### .First, .Last, .ElementAt
Возвращает первый, последний и элемент в указанной позиции соответственно:
```c#
string[] names = { "Tom", "Bill", "Adam" };
var first = names.First();  // Tom
var last = names.Last();  // Adam
var at1 = names.ElementAt(1);  // Bill
```

### .Single
Если последовательность содержит только один элемент, то возвращает его. Если ни одного или больше одного - выбрасывает исключение:
```c#
string[] names = { "Tom", "Bill", "Adam" };
var name = names.Single();  // Исключение

string[] names = { "Tom" };
var name = names.Single();  // Tom

```

### .Count
Возвращает количество элементов в последовательности
```c#
string[] names = { "Tom", "Harry", "James", "Mary", "Jay" };
Console.WriteLine(names.Count());  // 5
```

### .Min, .Max
Возвращает минимальный и максимальный элемент в последовательности. Применяется только к числам
```c#
string[] names = { "Tom", "Harry", "James", "Mary", "Jay" };
// Два способа вычислить минимальную длину имени
var minLen = names.Select(n => n.Length).Min();
minLen = names.Min(n => n.Length);
```

### .Concat, .Union
Объединяют две последовательности в одну. Первый объединяет как есть, второй - без дубликатов:
```C#
string[] seq1 = { "One", "Two" };
string[] seq2 = { "Three", "Two" };

var concat = seq1.Concat(seq2);  // One, Two, Three, Two
var union = seq1.Union(seq2);  // One, Two, Three
```

# Механики выполнения запросов
### <a name="execmechanics">Отложенное выполнение</a>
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

В итоге мы получаем одновременно как плюс (в примере не теряем элемент, добавленный в исходную последовательность уже после написания запроса), так и минус от отложенного выполнения. Впрочем, от минуса легко избавиться - для этого нужно в конец запроса добавить команду сохранения результата в массив или список с помощью методов **.ToArray()** или **.ToList()**. Это приведет к немедленному выполнению запроса и результат сохранится в переменную. Тогда поведение примера поменяется следующим образом:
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

### Захват переменных в запросах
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

# Комбинирование запросов
При написании запроса в стиле "синтаксис запросов", он всегда должен заканчиваться операцией проекции (select), после которой не могут следовать другие операции и приходится начинать новый запрос. Например, нужно удалить из слов в строке все гласные и выбрать слова, в которых осталось больше трех букв:
```c#
string phrase = "String with no vowels";

var noVowels = from w in phrase.Split()
               select Regex.Replace(w, "[aeoui]", "");

var lenFilter = from w in noVowels 
                where w.Length > 3 
                select w;
```
Используя стиль "синтаксис запросов" пришлось решать задачу в два шага. Однако есть два способа обойтись одним шагом.

### Ключевое слово into
Первый - ключевое слово **into**. Его можно использовать только после select и group:
```c#
string phrase = "String with no vowels";
var result = from w in phrase.Split()
             select Regex.Replace(w, "[aeoui]", "")
             into noVowels
             where noVowels.Length > 3
             select noVowels;
```

### Упаковка запросов
```c#
string phrase = "String with no vowels";
var result = from w in
                (from w in phrase.Split() 
                 select Regex.Replace(w, "[aeoui]", ""))
             where w.Length > 3
             select w;
```
Несмотря на внешнюю схожесть, упаковка запросов и _**подзапросы**_ - разные вещи. Внутри упакованного запроса не видны переменные "внешнего" запроса, поэтому и там, и там в данном примере можно использовать одинаковое имя (w) для переменной диапазона.

### Подзапросы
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

### Ключевое слово let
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
             select r;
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