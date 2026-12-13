---
icon: fas fa-info-circle
title: "Almost Practical Reflection: Formalizing Patterns in C++26"
description: >-
  This is the written version of my talk "Almost Practical Reflection" at C++ Russia 2026.
author: alexander
date: 2026-12-13 11:05:00 +0300
categories: [C++, languages]
tags: [cpp, languages]
toc: true
---

Writing an Observer for one struct is easy. Writing one for twenty structs is easy too, but it starts to feel wasteful: the field names and types change, while most of the code stays the same. Type erasure has a similar story: first we write a wrapper around `print`, then an almost identical one around `log`, then another around `serialize`.

Templates have long allowed us to reuse algorithms. Static reflection in C++26 takes this a step further: we can obtain information about program declarations and use it to build part of a new program. Let's turn repetitive pattern implementations into generic code, from converting an `enum` to a string to observable fields and type erasure.

This is the written version of my talk [“Almost Practical Reflection” at C++ Russia 2026 — recording on YouTube](https://youtu.be/M58nlv0lJr4). I've reorganized the material for reading, corrected the examples, and added explanations that didn't make it into the talk. If you prefer watching and listening, follow the link; here, we'll take our time working through the code. Familiarity with templates, `constexpr`, and smart pointers is enough to follow along.


> **Standards update, November 2026.** The C++26 draft failed the ISO national bodies' DIS ballot, which closed on October 23. According to [Andreas Fertig's report](https://andreasfertig.com/blog/2026/11/cpp26-dis-failed-how-does-cpp-survive/), objections to the readiness of contracts were the reason. The path to adoption has not yet been determined. This doesn't prevent us from experimenting with reflection already implemented in GCC 16 and the experimental Bloomberg Clang/P2996. Support is not yet available in all compilers.

## Why We Need Another Metaprogramming Tool

A regular program works with data. A metaprogram works with descriptions of programs: it computes a result type, selects a specialization, or generates repetitive code.

C++ has long offered templates, specializations, SFINAE, concepts, and compile-time evaluation for this purpose. But some information known to the compiler has been difficult to obtain through standard facilities. What are a struct's fields called? Which enumerators are declared in an `enum`? How can we create a set of fields with computed names? Let's find out.

Often, we had to maintain an additional description: a macro, a registration table, or an input file for a code generator. Consider a familiar example: converting an `enum` to a string using X-macros.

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

We now have one list from which both the enumeration and the function are built. Adding a line updates both places.

The price is that the `enum` declaration must follow our macro's structure. We cannot directly apply this technique to an existing enumeration in a third-party library. The preprocessor works with tokens, not the semantic model of C++: it cannot ask the compiler which enumerators a type contains.

Macros have other well-known pitfalls: substituting an argument more than once can evaluate an expression repeatedly, and evaluation order is determined by the resulting C++ code. For our task, though, the key limitation is the lack of access to program declarations.

Reflection provides that access.

> While reflection is still difficult to use in production development, you can explore other practices at a C++ developer meetup. The event will take place on December 3 in Saint Petersburg and online. In-person places are still available — [register while you can.](https://events.yadro.com/cpp-spb-1226?utm_source=habr&utm_medium=referral&utm_campaign=ysemi_2026&utm_content=formalization_article251126)

## Three Constructs We'll Need

The main proposal is P2996, Reflection for C++26. The language constructs work together with the `<meta>` library and the `std::meta` namespace. We'll use a shorter name throughout:

```cpp
#include <meta>

namespace meta = std::meta;
```

The main examples in this article were tested with GCC 16.2 using `-std=c++26 -freflection`. Support is described in the [GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html#cxx). An alternative for experimentation is [Bloomberg Clang/P2996](https://github.com/bloomberg/clang-p2996), a separate branch; [upstream Clang](https://clang.llvm.org/cxx_status.html#cxx26) does not yet support P2996.

Throughout the article, I've included Godbolt links from the talk so you can open a ready-made example and experiment. They preserve the original versions of the listings; differences from the revised code are noted next to the links.

### `^^`: Obtaining a Description of an Entity

The `^^` operator, also known as “cat ears,” produces a reflection of a program entity:

```cpp
struct S1 {};
template <typename T> struct S2 {};

constexpr meta::info int_info = ^^int;
constexpr meta::info std_info = ^^::std;
constexpr meta::info s1_info = ^^S1;
constexpr meta::info s2_int_info = ^^S2<int>;
constexpr meta::info s2_info = ^^S2;
```

The same type, `std::meta::info`, represents different kinds of reflected entities. But reflections of types, templates, and namespaces describe different things, so the operations permitted on them differ.

This is a compile-time mechanism, not a runtime equivalent of `typeid`: you cannot store and inspect arbitrary `meta::info` values at runtime.

[Example of the ^^ operator on Godbolt →](https://godbolt.org/z/ash68nE77)

### `[: ... :]`: Returning to Ordinary C++

A splice lets us use a reflected entity in the program:

```cpp
constexpr auto r = ^^int;

typename[:r:] x = 42;          // int x = 42;
typename[:^^char:] c = '*';    // char c = '*';
```

Depending on the context, this can name a type, access an object's member, or use an enumerator's value. In this example, `typename` explicitly indicates that the result should be treated as a type.

[Splice example on Godbolt →](https://godbolt.org/z/ajGbbnb3E).

### `template for`: Expanding an Action for Each Element

Expansion statements from [P1306](https://wg21.link/P1306R5) are useful alongside reflection. They are a separate C++26 feature. Let's print the elements of a tuple:

```cpp
auto tuple = std::make_tuple(0, 'a', 3.14);

template for (const auto& element : tuple) {
    std::cout << element << '\n';
}
```

You can think of the result as follows:

```cpp
std::cout << std::get<0>(tuple) << '\n';
std::cout << std::get<1>(tuple) << '\n';
std::cout << std::get<2>(tuple) << '\n';
```

This is an illustration, not a literal source transformation. The important point is that the body is expanded separately for each element, so `element` can have different types. The output itself still happens at runtime. Expanding code at compile time does not make every operation inside it a compile-time computation.

[Tuple traversal on Godbolt →](https://godbolt.org/z/18qEravrP).

## Inspecting a Struct's Fields

Now let's combine these tools:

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

Output:

```text
x = 1
y = 2
color = red
```

Let's break down the steps:

1. `^^Point` obtains a reflection of the type.
2. `nonstatic_data_members_of` returns reflections of its non-static data members, taking the supplied access context into account.
3. `identifier_of(m)` obtains the field's name.
4. `p.[:m:]` accesses the corresponding field of a particular object.

If you need the field's type, use `meta::type_of(m)`. For a diagnostic representation of a type, you can call `meta::display_string_of(...)`, but the exact spelling of that string is implementation-dependent. Don't base a stable serialization format on it.

### Why We Need `define_static_array`

Functions such as `nonstatic_data_members_of` return `std::vector<meta::info>`. A temporary vector is convenient during constant evaluation: we can populate, filter, and sort it. But we cannot retain a non-empty vector with dynamic storage in an ordinary `constexpr` variable this way.

`std::define_static_array`, from [P3491](https://wg21.link/P3491R3), materializes a range's elements in an array with static storage duration and returns a `span` suitable for subsequent expansion.

The local `members` variable in the example is declared `static constexpr`. This also works around a GCC 16 limitation on using references to automatic `constexpr` variables in constant expressions. Another option is to pass the result of `define_static_array` directly to `template for`, as below.

We'll therefore see this combination repeatedly:

```cpp
template for (constexpr auto item : std::define_static_array(/* range */)) {
    // Use item in a splice.
}
```

Inside a `consteval` function that simply processes reflections and builds a new vector, an ordinary `for` loop is often sufficient.

## `enum` to String, Without Macros

Let's return to our original task. The enumeration declaration now looks entirely ordinary:

```cpp
enum class ShapeKind {
    CIRCLE,
    TRIANGLE,
    RECTANGLE,
};
```

The generic conversion takes just a few lines:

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

This also requires `<string_view>` and `<type_traits>`. To call it:

```cpp
std::println("{}", enum_name(ShapeKind::TRIANGLE)); // TRIANGLE
```

`e` is a reflection of an enumerator, and `[:e:]` is the corresponding enumeration value. The comparison code is generated at compile time, but the argument `value` may only be known at runtime.

There are two subtleties:

- Names come from the declaration. In the X-macro, we specified `triangle` separately; here, we get `TRIANGLE`.
- If two enumerators have the same value, there is no way to recover the original name from the value. This implementation returns the first matching name in declaration order.

For lowercase ASCII names, we can add an ordinary string conversion:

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

Here, the result owns its storage. Returning a `string_view` into a temporary string would be a mistake. We could move this conversion to compile time too, but then we would need to arrange storage for the resulting characters separately.

The main change has already happened: we no longer need to duplicate the list of enumerators. We can also work with an enumeration from a third-party library, provided its definition is available at the point of use.

[Full enum-to-string example from the talk on Godbolt](https://godbolt.org/z/4rnecssGx).

> Reflection turns information about a program into data that we can process with ordinary C++ code.

## From Individual Types to Patterns

In the Gang of Four's *Design Patterns*, a pattern is described in terms of its name, problem, solution, and consequences. It is not a mandatory code listing to copy.

For example, we can separate an operation from the types it processes using the classic Visitor with virtual `accept` and `visit` methods, or using `std::variant` and `std::visit`:

```cpp
struct DrawVisitor {
    void operator()(const Circle&) const;
    void operator()(const Triangle&) const;
};

std::variant<Circle, Triangle> shape = Circle{};
std::visit(DrawVisitor{}, shape);
```

These approaches solve related problems, but differ in their structure, constraints, and extension mechanisms. So “formalizing a pattern” means something narrower here: identifying the repetitive mechanics of a chosen implementation and expressing them once.

This was possible before reflection too: think of Andrei Alexandrescu's *Modern C++ Design*, Boost.Signals2, and Boost.TypeErasure. Reflection broadens the information available to such libraries and makes it possible to generate named fields.

### A Small Intermediate Example: A Factory

Before generating fields, let's make use of type names:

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

This snippet requires `<array>`, `<concepts>`, `<memory>`, `<string_view>`, and `<type_traits>`, as well as `<meta>` and our `meta` alias.

Usage:

```cpp
struct Shape {
    virtual ~Shape() = default;
};

struct Circle : Shape {};
struct Triangle : Shape {};

Factory<Shape, Circle, Triangle> factory;
auto shape = factory.create("Circle");
```

We still specify the supported types explicitly: reflection does not search for every derived class across all translation units. Here, the type name serves as a local key; for an external protocol, it is better to define stable names separately. Classes in different namespaces may share identifiers, and renaming a class should not accidentally break a data format.

[Full factory example from the talk on Godbolt](https://godbolt.org/z/ddo5dezcn). The article adds type constraints and an explicit check for a virtual destructor in the base class.

## Observer: Creating Fields from a Type Description

Suppose we have this struct:

```cpp
struct Widget {
    int x = 0;
    int y = 0;
    std::string message = "Hello";
};
```

We want this interface:

```cpp
observable<Widget> w(Widget{});
w.subscribe([](std::string_view name) {
    std::println("field \"{}\" changed", name);
});

w.x = 42;
w.message = "hello";
```

Instead of the original fields, we'll need `observable_field<int>` and `observable_field<std::string>` wrappers. The names `x`, `y`, and `message` must be preserved. This is precisely the part we previously had to repeat by hand.

The following is an educational implementation for simple structs with public named fields, without inheritance, arrays, or bit-fields. Field types must support the construction and assignment operations used here. The snippets in this section appear in declaration order; they also require `<functional>`, `<utility>`, and `<vector>`.

### Step 1. Wrapping an Individual Field

There is no reflection in the wrapper yet: it stores a value and notifies subscribers on assignment.

<spoiler title="Implementation of observable_field">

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
            // A snapshot allows callbacks to add subscribers.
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

Assignment stores the value and notifies subscribers. The notification means exactly that an assignment occurred: callbacks run even if the old and new values are equal.

### Step 2. Describing the Fields to Generate

Let's declare a template without defining it yet:

```cpp
template <typename T>
struct observable_impl;
```

Now we can build a description of its specialization:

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

We've introduced three operations:

- `substitute` substitutes arguments into a reflected template: given `observable_field` and `int`, it produces a reflection of `observable_field<int>`.
- `data_member_spec` creates a specification for a new field with the required type and name.
- `define_aggregate` defines an aggregate from a set of these specifications.

For `Widget`, the resulting structure corresponds to:

```cpp
// Illustration of the generated result; no manual definition is needed.
template <>
struct observable_impl<Widget> {
    observable_field<int> x;
    observable_field<int> y;
    observable_field<std::string> message;
};
```

### Step 3. Connecting Fields to Subscribers

We'll need a way to find a generated field by name:

<spoiler title="The data_member_named helper">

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

An unhandled exception during `consteval` evaluation prevents a constant result, so the error is detected at compile time. The search could also be expressed using `std::ranges::find_if`: this is an ordinary algorithm over a range of reflections.

</spoiler>

All that remains is to write the wrapper:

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

In this version, we explicitly prohibit copying and moving the whole wrapper: its fields hold a pointer to their owner's subscriber list. A simple copy would retain a pointer to the old object. A full-featured library would need to choose copy semantics and restore those connections, or move the state into separate storage.

Before the first use, we complete the aggregate's definition:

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

The explicit `consteval` block is part of this particular implementation: the generated base class must be defined before use. This does not imply that every possible reflection library requires “manual registration of each type.”

There is another boundary: we observe assignments to the wrapper's fields, not arbitrary changes to the original `Widget`. The public implementation field `value` is exposed to keep the example short; writing to it directly bypasses notification. A library interface should hide access to this state. Unsubscription, recursive notifications, and threading also require policies of their own.

But we've already eliminated the repetition of names and types: the generator stays the same for the next suitable struct.

[Full original Observer example on Godbolt](https://godbolt.org/z/Y1TMehErh). The article's version clarifies notification behavior and prohibits copying and moving the wrapper to avoid retaining pointers to its previous owner.

## Type Erasure: Generating Callable Fields

Now for a more involved task. We have unrelated classes:

```cpp
struct Circle {
    void print() const { std::println("Circle"); }
};

struct Triangle {
    void print() const { std::println("Triangle"); }
};
```

We want to store them in one container and call `print`, without introducing a common base class for the shapes themselves.

The usual solution is type erasure: a wrapper stores an object whose type is hidden from the user and exposes a fixed interface. For example, using internal `Concept` and `Model<T>` types:

<spoiler title="Classic implementation using virtual functions">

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

This wrapper is movable but not copyable. Deep copying would require an additional mechanism.

</spoiler>

The reuse problem appears when we need a different interface instead of `print`. We'd like to pass in a description of that interface and obtain a new wrapper automatically.

### We Can't Generate Methods, but We Can Generate Fields

`define_aggregate` has an important limitation: it is not a general-purpose facility for inserting arbitrary code. It cannot generate arbitrary method bodies and virtual overrides from a list of reflections.

But the expression `object.print()` does not necessarily call a method of `object`. `print` could be a field of a callable type, such as `std::function<void()>`.

That means we can describe the desired operations using ordinary declarations:

```cpp
struct PrintableInterface {
    void print();
};
```

No definition of `PrintableInterface::print` is needed as long as we only inspect its declaration and do not call the function itself. Here, `PrintableInterface` is an interface description, not a language-level `concept`.

The generator then builds an aggregate corresponding to this outline:

```cpp
// Outline of the result, not a complete generator implementation.
struct erased_printable_impl {
    std::function<void()> print;
};
```

For `bool log(std::string_view)`, we'd need a field `std::function<bool(std::string_view)> log`. The algorithm is familiar: obtain declarations, extract names and signatures, build field specifications, and call `define_aggregate`.

In the talk's examples, the helper for selecting methods is called `get_member_functions`. It is a user-defined function, not part of `std::meta`. It is built on top of `meta::members_of` and filters for suitable declarations.

Selection matters here: constructors, destructors, operators, templates, and overloaded methods cannot simply be turned into fields with the same names. The qualifiers `const`, `&`, `&&`, and `noexcept` also require handling when building the callable signature. It makes sense to limit an educational generator to ordinary, non-overloaded operations and explicitly check the supported signatures.

### The Nastiest Bug Isn't in the Reflection

In a demonstration implementation, it is convenient to put an object in `std::any`, extract a `T*`, and capture it in a forwarding lambda. As long as the wrapper stays put, everything looks fine.

But copying `std::any` creates a copy of the value, while the copied lambda keeps its pointer to the original object. We cannot assume that the contained value's address remains stable after a move either. A vector of such wrappers can easily turn an elegant example into a lifetime bug.

So let's choose ownership semantics first. One simple option is shared ownership of an object with a stable address:

```cpp
template <typename T>
auto make_print_callback(T object) {
    auto value = std::make_shared<T>(std::move(object));

    return std::function<void()>{[value] {
        value->print();
    }};
}
```

Now a copy of the function shares ownership of the same object, and moving it does not invalidate the address. For multiple operations, we should create the `shared_ptr<T>` once and capture it in every forwarding callable, so they all work with the same instance.

These are shared-ownership semantics, not deep-copy semantics. If independent value copies are required, we must implement cloning and rebind the forwarding callables. A move-only wrapper is another option. Reflection automates the construction of fields and calls, but it does not choose these properties for the library author.

The generator's overall structure looks like this:

```text
Interface description       Concrete type
PrintableInterface             Circle
        │                         │
        └── name and signature ───┘
                    │
                    ▼
        std::function<void()> field
                    │
                    ▼
        delegate → Circle::print()
```

### Putting the Generator Together

The following snippets, together with the earlier declarations of `Circle`, `Triangle`, and `PrintableInterface`, form a standalone example. They require `<meta>`, `<functional>`, `<memory>`, `<string_view>`, `<type_traits>`, `<utility>`, `<vector>`, and `<print>`, along with `namespace meta = std::meta;`.

First, let's limit the scope: the interface is described by public, non-overloaded methods without `const`, ref-qualifiers, or `noexcept`. Methods of the concrete type can be `const`, as they are for our shapes. This example does not cover inheritance or member function templates.

Two helpers handle declaration traversal: `get_member_functions` collects methods, while `unique_member_named` finds a member by name and rejects ambiguity.

<spoiler title="Selecting methods and looking up members by name">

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

The second function looks up both methods of the original type and fields of the generated aggregate. It stops evaluation on ambiguity: silently selecting the first overload would be a bad idea.

</spoiler>

Now let's create the `std::function` fields:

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

This is where `void print()` becomes a field `std::function<void()> print`. An unsupported signature that cannot be passed to `std::function` causes a compilation error. A library version should provide more specific diagnostics.

All that remains is to bind each field to a method of the actual object:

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

The `shared_ptr` is created once per object, and all forwarding callables capture copies of it. The generated aggregate no longer needs a separate `std::any` field: the object lives as long as at least one callable owns it. `std::forward` preserves the value categories of the arguments, while `decltype(auto)` preserves the call's result type, including references.

Let's try it all together:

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

### Changing the Interface, Not the Implementation

To show that this is more than a clever way to write a single `print` function, let's use an interface with arguments and a return value:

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

Now, in `main`, we can write:

```cpp
type_erased<LoggerInterface> logger(ConsoleLogger{});
bool written = logger.log("Hello from reflection!");
std::println("written = {}", written);
```

The generator hasn't changed. It created a `std::function<bool(std::string_view)>` field and bound it to `ConsoleLogger::log`. We can describe several operations in one interface in exactly the same way, and they will all access the same object.

Copying our wrapper copies the forwarding callables and shares the underlying object. Moving it transfers those callables, so growing a `vector` no longer leaves pointers into an old `std::any`. Operations should not be called on a moved-from wrapper: its `std::function` fields may be empty.

The useful result is already clear: the generator can accept an interface description instead of being permanently tied to the name `print`. One important qualification remains: a callable field is not fully equivalent to a method. The difference is visible, for example, when working with pointers to members and object qualifiers.

[Full original type-erasure example from the talk on Godbolt](https://godbolt.org/z/6W8TjxbKs). It shows the initial implementation using `std::any`; the article fixes ownership using `shared_ptr`, adds checks for ambiguous names, and preserves argument value categories. Use the corrected version above when experimenting with copying and moving.

## What We Managed to Formalize

All the examples follow the same path:

| Step | Tool |
| --- | --- |
| Obtain a reflection of an entity | `^^` |
| Inspect declarations | `members_of`, `nonstatic_data_members_of`, `enumerators_of` |
| Obtain a name or type | `identifier_of`, `type_of` |
| Process a set of descriptions | Ordinary loops and algorithms during constant evaluation |
| Substitute template arguments | `substitute` |
| Define an aggregate's fields | `data_member_spec`, `define_aggregate` |
| Expand code for each element | `template for` |
| Use the discovered entity | `[: ... :]` |

The factory eliminated manual mappings between types and names. The Observer gained field generation that preserves field names. Type erasure gained the ability to build callable fields from an interface description.

Not every pattern now becomes a universal template. Architectural constraints, object ownership, and the meaning of operations still need careful thought. Nor does reflection promise zero overhead for the generated implementation: `std::function`, memory allocations, and indirect calls are still there, while code generation may increase build times and program size.

But a substantial part of the mechanical work becomes a C++ program. We can describe the rule “for each field of the original type, create an observable field with the same name” once and let the compiler apply it.

The next time you're tempted to introduce another list of names in a macro, ask yourself: is this information already present in the program's declarations? Reflection provides a standard way to access much of that information.

**Let me know in the comments what you've already built with the new C++26 features.**

Useful links:

- [Recording of the “Almost Practical Reflection” talk](https://youtu.be/M58nlv0lJr4).
- [P2996R13: Reflection for C++26](https://wg21.link/P2996R13).
- [P1306R5: Expansion Statements](https://wg21.link/P1306R5).
- [P3491R3: `define_static_string`, `define_static_object`, `define_static_array`](https://wg21.link/P3491R3).
- [Reflection and other GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html#cxx).
- [Experimental Bloomberg Clang/P2996 implementation](https://github.com/bloomberg/clang-p2996).
- [C++26 support in upstream Clang](https://clang.llvm.org/cxx_status.html#cxx26).
- [Andreas Fertig: C++26 DIS failed, how does C++ survive? — on the failed DIS ballot of October 23, 2026](https://andreasfertig.com/blog/2026/11/cpp26-dis-failed-how-does-cpp-survive/).
