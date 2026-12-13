---
icon: fas fa-info-circle
title: "Почти прикладная рефлексия: формализуем паттерны на C++26"
description: >-
  Это текстовая версия моего доклада "Почти прикладная рефлексия" на C++ Russia 2026
author: alexander
date: 2026-12-13 11:05:00 +0300
categories: [C++, languages]
tags: [cpp, languages]
toc: true
---
# Почти прикладная рефлексия: формализуем паттерны на C++26

Написать Observer для одной структуры несложно. Написать его для двадцати структур — тоже, но уже обидно: меняются имена и типы полей, а большая часть кода остается прежней. Со стиранием типов похожая история: сначала пишем обертку над ```print```, затем почти такую же над `log`, потом еще одну над `serialize`.

Шаблоны давно позволяют переиспользовать алгоритмы. Статическая рефлексия в C++26 помогает пойти дальше: получить сведения об объявлениях программы и по ним построить часть новой программы. Попробуем превратить повторяющиеся реализации паттернов в обобщенный код: от преобразования `enum` в строку до наблюдаемых полей и стирания типов.


Это текстовая версия моего доклада [«Почти прикладная рефлексия» на C++ Russia 2026 — запись на YouTube](https://youtu.be/M58nlv0lJr4). Я немного перестроил материал для чтения, поправил примеры и добавил пояснения, которые на сцене остались за кадром. Если больше любите смотреть и слушать — заходите по ссылке, а здесь будем разбираться в коде без спешки. Для чтения достаточно знакомства с шаблонами, `constexpr` и умными указателями.

> **О статусе стандарта, ноябрь 2026 года.** Проект C++26 не прошел DIS-голосование национальных органов ISO, завершившееся 23 октября: по [сообщению Андреаса Фертига](https://andreasfertig.com/blog/2026/11/cpp26-dis-failed-how-does-cpp-survive/), причиной стали возражения против готовности контрактов. Дальнейший путь принятия пока не определен. Это не мешает пробовать уже реализованную рефлексию в GCC 16 и экспериментальном Bloomberg Clang/P2996. Поддержки во всех компиляторах пока нет.

## Зачем нам еще один способ метапрограммирования

Обычная программа работает с данными. Метапрограмма — с описаниями программ: вычисляет тип результата, выбирает специализацию или генерирует повторяющийся код.

В C++ для этого давно есть шаблоны, специализации, SFINAE, концепты и вычисления времени компиляции. Но некоторые сведения компилятор знает, а нам получить их стандартными средствами было трудно. Как называются поля структуры? Какие перечислители объявлены в `enum`? Как создать набор полей с вычисленными именами? Давайте разбираться.

Часто приходилось заводить дополнительное описание: макрос, таблицу регистрации или входной файл генератора. Рассмотрим знакомый пример — преобразование `enum` в строку через X-macros:


```cpp
#define SHAPES                   \
    SHAPE_DECL(CIRCLE, circle)    \
    SHAPE_DECL(TRIANGLE, triangle) \
    SHAPE_DECL(RECTANGLE, rectangle)

#define SHAPE_DECL(name, text) name,
enum class ShapeKind {
    SHAPES
};
#undef SHAPE_DECL

#define SHAPE_DECL(name, text) \
    case ShapeKind::name: return #text;

constexpr std::string_view to_string(ShapeKind value) {
    switch (value) {
        SHAPES
    }
    return "<unknown>";
}

#undef SHAPE_DECL
#undef SHAPES
```

Получился один список, из которого строятся и перечисление, и функция. Когда добавили строку, обновились оба места.

Цена решения — объявление `enum` подчиняется нашему макросу. К уже существующему перечислению из сторонней библиотеки этот прием напрямую не применить. Препроцессор работает с токенами, а не с семантической моделью C++: он не может спросить у компилятора, какие перечислители есть у типа.

У макросов есть и другие известные ловушки: повторная подстановка аргумента может привести к повторному вычислению выражения, а порядок вычислений определяется получившимся кодом на C++. Но для нашей задачи важнее именно отсутствие доступа к объявлениям программы.

Рефлексия дает такой доступ.

> Пока рефлексию не так просто применить в реальной разработке, можно изучить другие практики на митапе для разработчиков на С++. Мероприятие пройдет 3 декабря в Санкт-Петербурге и онлайн. Места в зале еще есть, [успейте оставить заявку.](https://events.yadro.com/cpp-spb-1226?utm_source=habr&utm_medium=referral&utm_campaign=ysemi_2026&utm_content=formalization_article251126)
> 


## Три конструкции, которые нам понадобятся

Основное предложение — P2996, Reflection for C++26. Языковые конструкции работают вместе с библиотекой ` <meta>`  и пространством имен `std::meta`. Дальше будем использовать короткое имя:

```cpp
#include <meta>

namespace meta = std::meta;
```

Основные примеры статьи проверены на GCC 16.2 с флагами `-std=c++26 -freflection`. Поддержка описана в [изменениях GCC 16](https://gcc.gnu.org/gcc-16/changes.html#cxx). Альтернатива для экспериментов — [Bloomberg Clang/P2996](https://github.com/bloomberg/clang-p2996); это отдельная ветка, а в [основном Clang](https://clang.llvm.org/cxx_status.html#cxx26) P2996 пока не поддерживается.

По ходу статьи оставил ссылки на Godbolt из доклада, можно открыть готовый пример и поэкспериментировать. Они сохраняют исходные версии листингов, а отличия от переработанного кода отмечены рядом со ссылками.

### `^^`: получаем описание сущности

Оператор `^^`, он же «кошачьи ушки», создает рефлексию сущности программы:

```cpp
struct S1 {};
template <typename T> struct S2 {};

constexpr meta::info int_info = ^^int;
constexpr meta::info std_info = ^^::std;
constexpr meta::info s1_info = ^^S1;
constexpr meta::info s2_int_info = ^^S2<int>;
constexpr meta::info s2_info = ^^S2;
```

Тип std::meta::info един для разных отражаемых сущностей. Но рефлексия типа, рефлексия шаблона и рефлексия пространства имен описывают разные вещи, поэтому допустимые операции над ними различаются.

Это механизм времени компиляции, а не runtime-аналог `typeid`: хранить и исследовать произвольные meta::info во время выполнения программы нельзя.

[Пример с оператором ^^ на Godbolt →](https://godbolt.org/z/ash68nE77)


### `[: ... :]`: возвращаемся в обычный C++

Splice-конструкция позволяет использовать отражённую сущность в программе:

```cpp
constexpr auto r = ^^int;

typename[:r:] x = 42;          // int x = 42;
typename[:^^char:] c = '*';    // char c = '*';
```

В зависимости от контекста так можно обозначить тип, обратиться к члену объекта или использовать значение перечислителя. В примере `typename` явно указывает, что результат нужно трактовать как тип.

[Пример splice-конструкции на Godbolt →](https://godbolt.org/z/ajGbbnb3E).

### `template for`: развертываем действие для каждого элемента

Вместе с рефлексией удобно использовать expansion statements из [P1306](https://wg21.link/P1306R5). Это отдельная возможность C++26. Выведем элементы кортежа:

```cpp
auto tuple = std::make_tuple(0, 'a', 3.14);

template for (const auto& element : tuple) {
    std::cout << element << '\n';
}
```

Можно мысленно представить результат так:

```cpp
std::cout << std::get<0>(tuple) << '\n';
std::cout << std::get<1>(tuple) << '\n';
std::cout << std::get<2>(tuple) << '\n';
```

Это иллюстрация, а не буквальное преобразование исходника. Главное: тело развертывается для каждого элемента отдельно, поэтому `element` может иметь разные типы. При этом вывод выполняется во время работы программы. Развертывание кода при компиляции не делает все операции внутри него compile-time-вычислениями.

[Обход кортежа на Godbolt →](https://godbolt.org/z/18qEravrP).

## Посмотрим на поля структуры

Теперь соединим эти инструменты:

```cpp
#include <meta>
#include <print>
#include <string>

namespace meta = std::meta;

struct Point {
    int x, y;
    std::string color;
};

int main() {
    Point p{1, 2, "red"};

    constexpr auto ctx = meta::access_context::current();
    static constexpr auto members = std::define_static_array(
        meta::nonstatic_data_members_of(^^Point, ctx));

    template for (constexpr auto m : members) {
        std::println("{} = {}", meta::identifier_of(m), p.[:m:]);
    }
}
```

Результат:

```text
x = 1
y = 2
color = red
```

Разберем цепочку:

1. `^^Point` получает рефлексию типа.
2. `nonstatic_data_members_of` возвращает рефлексии его нестатических полей с учётом переданного контекста доступа.
3. `identifier_of(m)` получает имя поля.
4. `p.[:m:]` обращается к соответствующему полю конкретного объекта.

Если нужен тип поля, есть `meta::type_of(m)`. Для диагностического представления типа можно вызвать `meta::display_string_of(...)`, но точное написание такой строки зависит от реализации. Не стоит строить на нем стабильный формат сериализации.

### Зачем здесь `define_static_array`

Функции вроде `nonstatic_data_members_of` возвращают `std::vector<meta::info>`. Во время constant evaluation временный вектор удобен: его можно наполнить, отфильтровать, отсортировать. Но сохранить непустой вектор с динамическим хранилищем в обычной `constexpr`-переменной таким способом нельзя.

`std::define_static_array` из [P3491](https://wg21.link/P3491R3) материализует элементы диапазона в массиве со статическим временем хранения и возвращает `span`, пригодный для последующего разворачивания.

Локальный `members` в примере объявлен `static constexpr`: это также обходит ограничение GCC 16 на использование ссылок на автоматические `constexpr`-переменные в константных выражениях. Другой вариант — передать результат `define_static_array` непосредственно в `template for`, как ниже.

Поэтому в наших примерах будет повторяться связка:

```cpp
template for (constexpr auto item : std::define_static_array(/* диапазон */)) {
    // Используем item в splice-конструкции.
}
```

А внутри `consteval`-функции, которая просто обрабатывает рефлексии и собирает новый вектор, часто достаточно обычного `for`.

## `enum` в строку — уже без макросов

Вернемся к исходной задаче. Теперь объявление перечисления выглядит совершенно обычно:

```cpp
enum class ShapeKind {
    CIRCLE,
    TRIANGLE,
    RECTANGLE,
};
```

Обобщенное преобразование занимает несколько строк:

```cpp
template <typename E>
    requires std::is_enum_v<E>
constexpr std::string_view enum_name(E value) {
    template for (constexpr auto e :
        std::define_static_array(meta::enumerators_of(^^E))) {
        if (value == [:e:]) {
            return meta::identifier_of(e);
        }
    }
    return "<unknown>";
}
```

Здесь дополнительно нужны `<string_view>` и `<type_traits>`. Вызов:

```cpp
std::println("{}", enum_name(ShapeKind::TRIANGLE)); // TRIANGLE
```

`e` — рефлексия перечислителя, а `[:e:]` — соответствующее значение перечисления. Код сравнения генерируется при компиляции, но сам аргумент `value` вполне может быть известен только во время выполнения.

Есть два нюанса:

- Имена извлекаются из объявления. В X-macro мы отдельно задавали `triangle`, а здесь получаем `TRIANGLE`.
- Если два перечислителя имеют одинаковое значение, восстановить по значению исходное имя невозможно. Эта реализация вернёт первое совпавшее имя в порядке объявления.

Для строчных ASCII-имен можно добавить обычное преобразование строки:

```cpp
template <typename E>
    requires std::is_enum_v<E>
std::string enum_name_lowercase(E value) {
    std::string result(enum_name(value));
    for (char& c : result) {
        if (c >= 'A' && c <= 'Z') {
            c = static_cast<char>(c - 'A' + 'a');
        }
    }
    return result;
}
```

Здесь результат владеет своей памятью. Возвращать `string_view` на временную строку было бы ошибкой. Такое преобразование можно перенести и на этап компиляции, но тогда нужно отдельно обеспечить хранение полученных символов.

Главное изменение уже произошло: нам больше не требуется дублировать список перечислителей. Можно работать и с перечислением сторонней библиотеки, если его определение доступно в точке использования.

[Полный пример преобразования enum в строку из доклада на Godbolt](https://godbolt.org/z/4rnecssGx).

> Рефлексия делает сведения о программе данными, которые можно обрабатывать привычным C++-кодом.

## От отдельных типов — к паттернам

В книге Design Patterns «банды четырех» паттерн описывается через имя, проблему, решение и последствия. Это не обязательный для копирования листинг.

Например, отделить операцию от набора обрабатываемых типов можно через классический Visitor с виртуальными `accept` и `visit`, а можно — через `std::variant` и `std::visit`:

```cpp
struct DrawVisitor {
    void operator()(const Circle&) const;
    void operator()(const Triangle&) const;
};

std::variant<Circle, Triangle> shape = Circle{};
std::visit(DrawVisitor{}, shape);
```

Эти подходы решают близкую задачу, но отличаются устройством, ограничениями и способом расширения. Поэтому «формализовать паттерн» здесь означает более узкую вещь: выделить повторяющуюся механику выбранной реализации и выразить ее один раз.

Так делали и до рефлексии: вспомним Modern C++ Design Андрея Александреску, Boost.Signals2 и Boost.TypeErasure. Рефлексия расширяет набор сведений, доступных такой библиотеке, и позволяет генерировать именованные поля.

### Небольшой промежуточный пример: фабрика

Прежде чем генерировать поля, воспользуемся именами типов:

```cpp
template <typename Base, typename... Derived>
    requires ((std::derived_from<Derived, Base> && ...) &&
              (std::default_initializable<Derived> && ...))
struct Factory {
    static_assert(std::has_virtual_destructor_v<Base>);

    std::unique_ptr<Base> create(std::string_view name) const {
        template for (constexpr auto type :
            std::array<meta::info, sizeof...(Derived)>{^^Derived...}) {
            if (name == meta::identifier_of(type)) {
                return std::make_unique<typename[:type:]>();
            }
        }
        return nullptr;
    }
};
```

Для этого фрагмента нужны `<array>`, `<concepts>`, `<memory>`, `<string_view>` и `<type_traits>`, а также `<meta>` и наш алиас `meta`.

Использование:

```cpp
struct Shape {
    virtual ~Shape() = default;
};

struct Circle : Shape {};
struct Triangle : Shape {};

Factory<Shape, Circle, Triangle> factory;
auto shape = factory.create("Circle");
```

Список поддерживаемых типов по-прежнему задаём явно: рефлексия не ищет всех наследников во всех единицах трансляции. Имя типа здесь служит локальным ключом; для внешнего протокола лучше определить стабильные имена отдельно. У классов из разных пространств имён могут совпадать идентификаторы, а переименование класса не должно случайно ломать формат данных.

[Полный пример фабрики из доклада на Godbolt](https://godbolt.org/z/ddo5dezcn). В статье добавлены ограничения на типы и явная проверка виртуального деструктора базового класса.

## Observer: создаём поля по описанию типа

Пусть есть структура:

```cpp
struct Widget {
    int x = 0;
    int y = 0;
    std::string message = "Hello";
};
```

Хотим получить такой интерфейс:

```cpp
observable<Widget> w(Widget{});
w.subscribe([](std::string_view name) {
    std::println("field \"{}\" changed", name);
});

w.x = 42;
w.message = "hello";
```

Вместо исходных полей понадобятся обертки `observable_field<int>` и `observable_field<std::string>`. Имена `x`, `y` и `message` должны сохраниться. Как раз это раньше приходилось повторять вручную.

Ниже — учебная реализация для простых структур с публичными именованными полями, без наследования, массивов и битовых полей. Типы полей должны допускать используемые здесь конструирование и присваивание. Фрагменты этого раздела идут в порядке объявления; дополнительно нужны `<functional>`, `<utility>` и `<vector>`.

### Шаг 1. Оборачиваем отдельное поле

В обертке пока нет рефлексии: она хранит значение и уведомляет подписчиков при присваивании.

<spoiler title="Реализация observable_field">

```cpp
using observer_list =
    std::vector<std::function<void(std::string_view)>>;

template <typename T>
struct observable_field {
    T value{};
    std::string_view name;
    observer_list* observers = nullptr;

    observable_field& operator=(const T& next) {
        value = next;
        if (observers) {
            // Снимок допускает добавление подписчиков из обработчика.
            auto callbacks = *observers;
            for (auto& callback : callbacks) {
                callback(name);
            }
        }
        return *this;
    }

    observable_field& operator=(const observable_field& other) {
        return *this = other.value;
    }

    operator const T&() const { return value; }
};
```

</spoiler>

Присваивание сохраняет значение и уведомляет подписчиков. Уведомление означает именно присваивание: даже если старое и новое значения равны, обработчики будут вызваны.

### Шаг 2. Описываем будущие поля

Объявим шаблон, определения которого пока нет:

```cpp
template <typename T>
struct observable_impl;
```

Теперь построим описание его специализации:

```cpp
consteval auto observable_members(meta::info type) {
    std::vector<meta::info> result;
    auto ctx = meta::access_context::current();

    for (auto member : meta::nonstatic_data_members_of(type, ctx)) {
        auto wrapper = meta::substitute(
            ^^observable_field, {meta::type_of(member)});

        result.push_back(meta::data_member_spec(
            wrapper, {.name = meta::identifier_of(member)}));
    }
    return result;
}

consteval meta::info make_observable(meta::info type) {
    return meta::define_aggregate(
        meta::substitute(^^observable_impl, {type}),
        observable_members(type));
}
```

Здесь появились три операции:

- `substitute` подставляет аргументы в отражённый шаблон: из `observable_field` и `int` получает рефлексию `observable_field<int>`.
- `data_member_spec` создаёт спецификацию будущего поля с нужными типом и именем.
- `define_aggregate` определяет агрегат по набору таких спецификаций.

Для `Widget` результат по устройству соответствует:

```cpp
// Иллюстрация результата генерации; вручную это определять не нужно.
template <>
struct observable_impl<Widget> {
    observable_field<int> x;
    observable_field<int> y;
    observable_field<std::string> message;
};
```

### Шаг 3. Соединяем поля с подписчиками

Нам пригодится поиск сгенерированного поля по имени:

<spoiler title="Помощник data_member_named">

```cpp
consteval meta::info data_member_named(meta::info type,
                                      std::string_view name) {
    auto ctx = meta::access_context::current();
    for (auto member : meta::nonstatic_data_members_of(type, ctx)) {
        if (meta::identifier_of(member) == name) {
            return member;
        }
    }
    throw "data member not found";
}
```

Необработанное исключение при выполнении `consteval` не даст получить константный результат — ошибка обнаружится при компиляции. Сам поиск можно выразить и через `std::ranges::find_if`: перед нами обычный алгоритм над диапазоном рефлексий.

</spoiler>

Остаётся написать обертку:

```cpp
template <typename T>
struct observable final : observable_impl<T> {
private:
    observer_list observers;

public:
    explicit observable(const T& source) {
        constexpr auto ctx = meta::access_context::current();

        template for (constexpr auto member : std::define_static_array(
            meta::nonstatic_data_members_of(^^T, ctx))) {
            constexpr auto name = meta::identifier_of(member);
            constexpr auto target =
                data_member_named(^^observable_impl<T>, name);

            auto& field = this->[:target:];
            field.value = source.[:member:];
            field.name = name;
            field.observers = &observers;
        }
    }

    observable(const observable&) = delete;
    observable(observable&&) = delete;
    observable& operator=(const observable&) = delete;
    observable& operator=(observable&&) = delete;

    template <typename F>
    void subscribe(F&& callback) {
        observers.emplace_back(std::forward<F>(callback));
    }
};
```

В этой версии мы явно запрещаем копирование и перемещение целой обертки: поля содержат указатель на список подписчиков своего владельца. Простое копирование перенесло бы указатель на старый объект. Для полноценной библиотеки нужно выбрать семантику копирования и восстановить связи либо вынести состояние в отдельное хранилище.

Перед первым использованием завершаем определение агрегата:

```cpp
consteval {
    make_observable(^^Widget);
}

int main() {
    observable<Widget> w(Widget{});
    w.subscribe([](std::string_view name) {
        std::println("field \"{}\" changed", name);
    });

    w.x = 42;
    w.message = "hello";
}
```

```text
field "x" changed
field "message" changed
```

Явный `consteval`-блок — часть выбранной реализации: сгенерированный базовый класс должен быть определён до использования. Обязательной «ручной регистрации каждого типа» во всех возможных библиотеках рефлексии из этого не следует.

И ещё одна граница: мы наблюдаем присваивания полям обертки, а не произвольные изменения исходного `Widget`. Публичное служебное поле `value` оставлено ради компактности примера; запись напрямую в него обойдёт уведомление. В библиотечном интерфейсе доступ к такому состоянию следует закрыть. Отписка, рекурсивные уведомления и потоки тоже требуют собственной политики.

Но повторение имен и типов мы уже убрали: для следующей подходящей структуры генератор остается тем же.

[Полный исходный пример Observer на Godbolt](https://godbolt.org/z/Y1TMehErh). В версии статьи уточнены уведомления и запрещены копирование и перемещение обертки, чтобы не оставлять указатели на прежнего владельца.

## Стирание типов: генерируем вызываемые поля

Теперь задача сложнее. Есть несвязанные классы:

```cpp
struct Circle {
    void print() const { std::println("Circle"); }
};

struct Triangle {
    void print() const { std::println("Triangle"); }
};
```

Хотим хранить их в одном контейнере и вызывать `print`, не вводя общего базового класса для самих фигур.

Обычное решение — type erasure: обертка хранит объект неизвестного пользователю типа и предоставляет фиксированный интерфейс. Например, через внутренние `Concept` и `Model<T>`:

<spoiler title="Классическая реализация через виртуальные методы">

```cpp
class Printable {
    struct Concept {
        virtual ~Concept() = default;
        virtual void print() const = 0;
    };

    template <typename T>
    struct Model final : Concept {
        T value;

        explicit Model(T object) : value(std::move(object)) {}
        void print() const override { value.print(); }
    };

    std::unique_ptr<Concept> impl;

public:
    template <typename T>
    explicit Printable(T value)
        : impl(std::make_unique<Model<T>>(std::move(value))) {}

    void print() const { impl->print(); }
};
```

Эта обёртка перемещаемая, но не копируемая. Если нужно глубокое копирование, придётся добавить соответствующий механизм.

</spoiler>

Проблема переиспользования возникает, когда вместо `print` нужен другой интерфейс. Хочется передать его описание и получить новую обёртку автоматически.

### Методы генерировать нельзя. А поля — можно

У `define_aggregate` есть существенная граница: это не универсальная вставка произвольного кода. Она не позволяет по списку рефлексий сгенерировать любые тела методов и виртуальные переопределения.

Но выражение `object.print()` не обязательно вызывает метод `object`. `print` может быть полем вызываемого типа, например `std::function<void()>`.

Значит, можно описать желаемые операции обычными объявлениями:

```cpp
struct PrintableInterface {
    void print();
};
```

Определение `PrintableInterface::print` не требуется, пока мы только исследуем это объявление и не вызываем саму функцию. `PrintableInterface` здесь — описание интерфейса, а не языковой `concept`.

Затем генератор строит агрегат, соответствующий такой схеме:

```cpp
// Схема результата, а не полная реализация генератора.
struct erased_printable_impl {
    std::function<void()> print;
};
```

Для `bool log(std::string_view)` понадобилось бы поле `std::function<bool(std::string_view)> log`. Повторяется уже знакомый алгоритм: получить объявления, извлечь имена и сигнатуры, составить спецификации полей и вызвать `define_aggregate`.

В примерах доклада помощник для отбора методов называется `get_member_functions`. Это пользовательская функция, а не часть `std::meta`. Она строится поверх `meta::members_of` и фильтрует подходящие объявления.

Здесь отбор важен: конструкторы, деструкторы, операторы, шаблоны и перегруженные методы нельзя бездумно превратить в поля с теми же именами. Квалификаторы `const`, `&`, `&&` и `noexcept` также требуют обработки при построении вызываемой сигнатуры. Учебный генератор разумно ограничить обычными неперегруженными операциями и поддержанные сигнатуры проверять явно.

### Самая неприятная ошибка — не в рефлексии

В демонстрационной реализации удобно положить объект в `std::any`, извлечь `T*` и захватить его в делегирующую лямбду. Пока обёртка стоит на месте, всё выглядит хорошо.

Но при копировании `std::any` создаст копию значения, а скопированная лямбда сохранит указатель на прежний объект. При перемещении стабильность адреса содержащегося значения тоже нельзя предполагать. Вектор с такими обертками легко превращает красивый пример в ошибку времени жизни.

Поэтому сначала выберем семантику владения. Один из простых вариантов — разделяемое владение стабильным объектом:

```cpp
template <typename T>
auto make_print_callback(T object) {
    auto value = std::make_shared<T>(std::move(object));

    return std::function<void()>{[value] {
        value->print();
    }};
}
```

Теперь копия функции разделяет владение тем же объектом, а перемещение не инвалидирует адрес. Для нескольких операций нужно один раз создать `shared_ptr<T>` и захватить его во все делегаты: тогда все они работают с одним экземпляром.

Это разделяемая семантика, а не глубокое копирование. Если нужны независимые копии значений, придется реализовать клонирование и заново привязать делегаты. Можно выбрать и move-only-обертку. Рефлексия автоматизирует построение полей и вызовов, но не выбирает эти свойства за автора библиотеки.

Итоговая схема генератора получается такой:

```text
Описание интерфейса       Конкретный тип
PrintableInterface        Circle
        │                    │
        └── имя и сигнатура ──┘
                  │
                  ▼
        поле std::function<void()>
                  │
                  ▼
        делегат → Circle::print()
```

### Собираем генератор целиком

Следующие фрагменты вместе с объявлениями `Circle`, `Triangle` и `PrintableInterface` выше образуют самостоятельный пример. Понадобятся заголовки `<meta>`, `<functional>`, `<memory>`, `<string_view>`, `<type_traits>`, `<utility>`, `<vector>` и `<print>`, а также `namespace meta = std::meta;`.

Для начала ограничим задачу: интерфейс описываем публичными неперегруженными методами без `const`, ref-квалификаторов и `noexcept`. Методы конкретного типа могут быть `const`, как у наших фигур. Наследование и шаблоны методов в этом примере не рассматриваем.

Два помощника берут на себя обход объявлений: `get_member_functions` собирает методы, а `unique_member_named` ищет член по имени и отвергает неоднозначность.

<spoiler title="Отбор методов и поиск по имени">

```cpp
consteval auto get_member_functions(meta::info type) {
    std::vector<meta::info> methods;
    auto ctx = meta::access_context::current();

    for (auto member : meta::members_of(type, ctx)) {
        if (meta::is_function(member) &&
            !meta::is_special_member_function(member) &&
            meta::has_identifier(member)) {
            methods.push_back(member);
        }
    }
    return methods;
}

consteval meta::info unique_member_named(meta::info type,
                                        std::string_view name) {
    auto ctx = meta::access_context::current();
    meta::info result{};
    bool found = false;

    for (auto member : meta::members_of(type, ctx)) {
        if (!meta::has_identifier(member) ||
            meta::identifier_of(member) != name) {
            continue;
        }
        if (found) {
            throw "overloaded names are not supported";
        }
        result = member;
        found = true;
    }
    if (!found) {
        throw "member not found";
    }
    return result;
}
```

Вторая функция ищет и методы исходного типа, и поля сгенерированного агрегата. При неоднозначности она останавливает вычисление: молча выбирать первую перегрузку было бы плохой идеей.

</spoiler>

Теперь создадим поля `std::function`:

```cpp
template <typename Interface>
struct erased_impl;

consteval meta::info make_erasable(meta::info interface) {
    std::vector<meta::info> fields;

    for (auto method : get_member_functions(interface)) {
        auto name = meta::identifier_of(method);
        unique_member_named(interface, name);

        auto callable = meta::substitute(
            ^^std::function, {meta::type_of(method)});
        fields.push_back(meta::data_member_spec(callable, {.name = name}));
    }

    return meta::define_aggregate(
        meta::substitute(^^erased_impl, {interface}), fields);
}
```

Именно здесь `void print()` превращается в поле `std::function<void()> print`. Неподдержанная сигнатура, которую нельзя передать `std::function`, приведёт к ошибке компиляции. Для библиотечной версии стоило бы добавить более предметные диагностики.

Осталось привязать каждое поле к методу настоящего объекта:

```cpp
template <typename Interface>
struct type_erased : erased_impl<Interface> {
    using base_type = erased_impl<Interface>;

    template <typename T>
        requires (!std::is_same_v<std::remove_cvref_t<T>, type_erased>)
    explicit type_erased(T object) {
        auto value = std::make_shared<T>(std::move(object));

        template for (constexpr auto method : std::define_static_array(
            get_member_functions(^^Interface))) {
            constexpr auto name = meta::identifier_of(method);
            constexpr auto field = unique_member_named(^^base_type, name);
            constexpr auto target = unique_member_named(^^T, name);

            this->[:field:] = [value](auto&&... args) -> decltype(auto) {
                return value->[:target:](
                    std::forward<decltype(args)>(args)...);
            };
        }
    }
};
```

`shared_ptr` создается один раз на объект, а все делегаты захватывают его копии. Сам сгенерированный агрегат теперь не нуждается в отдельном поле `std::any`: объект живет, пока им владеет хотя бы один делегат. `std::forward` сохраняет категорию передаваемых аргументов, а `decltype(auto)` — в том числе ссылочный результат вызова.

Проверим всё вместе:

```cpp
consteval {
    make_erasable(^^PrintableInterface);
}

int main() {
    std::vector<type_erased<PrintableInterface>> document;
    document.emplace_back(Circle{});
    document.emplace_back(Triangle{});

    for (auto& object : document) {
        object.print();
    }
}
```

```text
Circle
Triangle
```

### Меняем интерфейс, а не реализацию

Чтобы пример не выглядел хитрым способом написать одну функцию `print`, возьмем интерфейс с аргументами и возвращаемым значением:

```cpp
struct LoggerInterface {
    bool log(std::string_view message);
};

struct ConsoleLogger {
    bool log(std::string_view message) {
        std::println("{}", message);
        return true;
    }
};

consteval {
    make_erasable(^^LoggerInterface);
}
```

Теперь в `main` можно написать:

```cpp
type_erased<LoggerInterface> logger(ConsoleLogger{});
bool written = logger.log("Hello from reflection!");
std::println("written = {}", written);
```

Генератор не изменился. Он создал поле `std::function<bool(std::string_view)>` и связал его с `ConsoleLogger::log`. По тому же правилу можно описать несколько операций в одном интерфейсе — все они будут обращаться к одному объекту.

Копирование нашей обертки копирует делегаты и разделяет исходный объект. Перемещение переносит делегаты, поэтому увеличение `vector` больше не оставляет указатели внутрь старого `std::any`. Вызывать операции у перемещённой обертки не следует: ее `std::function` могут быть пустыми.

При этом полезный результат уже виден: генератор может принимать описание интерфейса, а не быть навсегда привязанным к имени `print`. И сохраняется важная оговорка: вызываемое поле не полностью эквивалентно методу — например, это различие заметно при работе с указателями на члены и квалификаторами объекта.

[Полный исходный пример type erasure из доклада на Godbolt](https://godbolt.org/z/6W8TjxbKs). Он показывает первоначальную реализацию со `std::any`; в статье владение исправлено на `shared_ptr`, добавлена проверка неоднозначных имён и сохранение категорий аргументов. При экспериментах с копированием и перемещением используйте исправленный вариант выше.

## Что в итоге удалось формализовать

Во всех примерах повторяется один маршрут:

| Шаг | Инструмент |
| --- | --- |
| Получить рефлексию сущности | `^^` |
| Исследовать объявления | `members_of`, `nonstatic_data_members_of`, `enumerators_of` |
| Узнать имя или тип | `identifier_of`, `type_of` |
| Обработать набор описаний | Обычные циклы и алгоритмы в constant evaluation |
| Подставить аргументы шаблона | `substitute` |
| Определить поля агрегата | `data_member_spec`, `define_aggregate` |
| Развернуть код по элементам | `template for` |
| Использовать найденную сущность | `[: ... :]` |

Фабрика избавилась от ручного сопоставления типов и имен. Observer получил генерацию полей с сохранением их имен. В стирании типов появилась возможность строить вызываемые поля по описанию интерфейса.

Не всякий паттерн теперь превращается в универсальный шаблон. Ограничения архитектуры, владение объектами и смысл операций по-прежнему нужно продумывать. И рефлексия не обещает нулевых издержек у сгенерированной реализации: `std::function`, выделения памяти и косвенные вызовы никуда не исчезают, а генерация кода может увеличить время сборки и размер программы.

Но существенная часть механической работы становится программой на C++. Мы можем один раз описать правило «для каждого поля исходного типа создай наблюдаемое поле с тем же именем» и поручить компилятору применить его.

В следующий раз, когда захочется завести еще один список имен в макросе, стоит спросить: нет ли этой информации в объявлениях программы? Рефлексия дает стандартный способ добраться до многих таких сведений.

**Предлагаю обсудить в комментариях, что вы уже успели реализовать с новой функциональностью С++26.**

> 
Полезные ссылки:

- [Запись доклада «Почти прикладная рефлексия»](https://youtu.be/M58nlv0lJr4).
- [P2996R13: Reflection for C++26](https://wg21.link/P2996R13).
- [P1306R5: Expansion Statements](https://wg21.link/P1306R5).
- [P3491R3: `define_static_string`, `define_static_object`, `define_static_array`](https://wg21.link/P3491R3).
- [Рефлексия и другие изменения GCC 16](https://gcc.gnu.org/gcc-16/changes.html#cxx).
- [Экспериментальная реализация Bloomberg Clang/P2996](https://github.com/bloomberg/clang-p2996).
- [Поддержка C++26 в основном Clang](https://clang.llvm.org/cxx_status.html#cxx26).
- [Андреас Фертиг: C++26 DIS failed, how does C++ survive? — о провале DIS-голосования 23 октября 2026 года](https://andreasfertig.com/blog/2026/11/cpp26-dis-failed-how-does-cpp-survive/).
