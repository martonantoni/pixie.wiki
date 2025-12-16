# Lua

[About Lua](https://www.lua.org/about.html)

# Lua State

Lua state represents an individual instance of the Lua interpreter. It maintains all the necessary information about the execution environment. You can have as many as you like, each operating independently. 

We represent the state with the class `cLuaState`. You always have to create it as an `std::shared_ptr`

```cpp
auto luaState = std::make_shared<cLuaState>();
```

Once you have your state object, you can:
* execute lua script within that state. The script could come from a file or from a string.
  ```cpp
  void executeFile(const std::filesystem::path& scriptPath);
  void executeString(const std::string& script);
  ```
* create lua objects within that state (table or empty object):
  ```cpp
  cLuaObject createTable();
  cLuaObject createObject();
  ```
* access the global table of that state
  ```cpp
  cLuaObject globalTable();
  ```

# Lua Object

Lua objects are represented with the `cLuaObject` class. 

Lua objects can be:
* empty
* value type 
  - simple: number, string, bool
  - function
* table
  - regular key - value pair type of tables
  - arrays (they are somewhat a mess in Lua, be careful)

Most of the functions of `cLuaObject` fails if you call it for the wrong type.

## Concepts

There are three concepts that are used in `cLuaObject`:

* `cLuaAssignable`: means any type that a `cLuaObject` can get its value from.
* `cLuaRetrievable`: means any type that you can get extracted from a `cLuaObject`.
* `cLuaReturnable`: this is used for specifying the expected return value of the `call` function.

## Type

If you have a `cLuaObject` which you don't know the type:
* you could use one of the __is__ functions: `isNumber`, `isString`, `isFunction`, `isTable`
* use the generic `isType` function
  ```cpp
  template<cLuaRetrievable T> bool isType() const;
  ```
* ***visit*** the object's value:
  ```cpp
  template<class C> void visit(const C& callable) const;
  ```
  **C** will be called with one of the following types: `int`, `double`, `std::string`, `bool`, `cLuaValue` (if value is table or array) or `std::monostate` (in all other cases)

## Value objects

When you retrieve a value type object from a table, that is a copy of that object. If you change its value it does not change the value in the table. For example:

```cpp
auto state = std::make_shared<cLuaState>();
state->executeString("apple = 12");
auto apple = state->globalTable().get("apple");
apple = 5;
auto appleValueInGlobalTable = state->globalTable().get<int>("apple");
std::cout << "in global table: " << appleValueInGlobalTable << "\n"
          << "as object: " << apple.toInt() << "\n";
```

The above example prints out:
```
in global table: 12
as object: 5
```

## Functions

A special sub-type of value objects are the function objects. They can be either functions written in LUA or C++

### Calling Lua function from C++

Assuming that the cLuaObject you have is a function:
```cpp
template<cLuaReturnable... ReturnTs, cLuaAssignable... Args> auto call(const Args&... args);
```

* **args** is passed to the function. Anything you can use to assign to a cLuaObject you can pass as argument.
* **ReturnTs** are the types expected as return value from the function:
  - if it has 0 types, the return value is void
  - if it has 1 type, the return type is exactly that except:
    - `cLuaReturnVector` to receive an `std::vector<cLuaObject>` as return (useful if you do not know how many return values to expect).
  - if it has >1 types, the return type is an std::tuple with all those types
  - if there are fewer return types specified than the Lua function returns, the extra ones are discarded
  - if there are more return types specified than the Lua function returns, `call` fails with an exception

**Example**

```cpp
auto state = std::make_shared<cLuaState>();
state->executeString(R"LUA(
        function sum(a, b)
            return a + b
        end

        function say_hello(year)
            return "hello", "world", year
        end )LUA");

std::cout << state->globalTable().get("sum").call<int>(1, 2) << "\n"; // prints out 3

auto say_hello = state->globalTable().get("say_hello");
auto [word_1, word_2, year] = say_hello.call<std::string, std::string, int>(2024);
std::cout << word_1 << " " << word_2 << " " << year << "\n"; // prints out hello world 2024

auto retValues = say_hello.call<cLuaReturnVector>(2024);
std::cout << retValues.size() << "\n"; // prints out 3
for (auto value : retValues)
   std::cout << value.toString() << " "; // int value can be converted to string, so this works
```

**Member function**

Member functions are those functions that get the table they reside in as the first argument, usually referred to as self. Done with the `callMember` function on a lua object representing a table.

Example:
```cpp
auto state = std::make_shared<cLuaState>();
state->executeString(R"LUA(
  counter = 
  {
     value = 0,
     next = function(self)
        self.value = self.value + 1
        return self.value
     end
   }
   )LUA");

auto counter = state->globalTable().get("counter");
std::cout << counter.callMember<int>("next") << "\n";
std::cout << counter.callMember<int>("next") << "\n";
```

### C++ function in Lua object

To keep the syntax simple you can only register a C++ function in Lua through a table.

Done with 
```cpp
template<class C> void registerFunction(const cKey& key, const C& callable);
```

* The return type of callable must be cLuaAssignable
* All of its parameters must be cLuaRetrievable, but also..
  - `cLuaState' can be among them, in that case the object's cLuaState is passed to the function. This can be useful if you register the same callable to several states; or just do not want to store the state in the callable.
* **key** see Table/keys bellow, in most cases this is the name or index of the function.

**Example**

```cpp
auto state = std::make_shared<cLuaState>();
auto globalTable = state->globalTable();

globalTable.registerFunction("print_int", [](int value) { std::cout << value << "\n"; });

state->executeString("print_int(42)");

globalTable.registerFunction("sum", [](int a, int b) { return a + b; });
state->executeString("print_int(sum(1, 2))");

globalTable.registerFunction("counter", [counter = 0]() mutable { return ++counter; });
state->executeString("print_int(counter())\n"
                     "print_int(counter())\n"
                     "print_int(counter())\n");
```

## Table objects

When cLuaObject represents a table, it is a reference to that table (as opposed to being a copy of it like with simple values). For example:

```cpp
auto state = std::make_shared<cLuaState>();
state->executeString("my_table = { apple = 12 }");
auto my_table = state->globalTable().get("my_table");
my_table.set("apple", 5);
auto appleValueInLocalObject = my_table.get<int>("apple");
auto appleValueInState = state->globalTable().get("my_table").get<int>("apple");
std::cout << "in local object: " << appleValueInLocalObject << "\n"
          << "in state: " << appleValueInState << "\n";
```

The above example prints out:
```cpp
in local object: 5
in state: 5
```

### Key

For accessing a field within a table you need a key for it. cLuaObject defines the key as:
```cpp
using cKey = std::variant<std::string_view, int, cLuaObject>;
```

Integer keys work on tables that are not arrays, but for some of the functions they work differently, most notably remove(const cKey& key) function calls `table.remove` if the table is an array.

### Modifying a field (or creating)

Done with the `set` function:
```cpp
template<cLuaAssignable T> void set(const cKey& key, const T& value);
```

If there is no field with the given key in the table, it creates it.

### Accessing a field

There are two versions where the field is not required to exist:
```cpp
template<cLuaRetrievable T = cLuaObject> std::optional<T> tryGet(const cKey& key) const;
template<cLuaRetrievable T = cLuaObject, class D = T> T get(const cKey& key, D&& defaultValue) const;
```

As their signatures suggest `tryGet` returns empty optional if the field does not exist, while `get` returns the defaultValue parameter in that case.

There is version of `get` where an exception is thrown if the field does not exist:
```cpp
template<cLuaRetrievable T = cLuaObject> T get(const cKey& key) const;
```

### Removing a field from the table:

```cpp
void remove(const cKey& key);
```

### Iterating over the fields of a table

Can be done with `forEach` function or with iterator

#### iterator

Printing out key-value pairs in a table:

```cpp
    for (const auto& [key, value] : myTable)
    {
        std::print("{} -> {}\n", key.toString(), value.toString());
    }
```

Important notes:
* the value_type for the iterator is std::pair<cLuaObject, cLuaObject>
* iterator comparison only works for checking if the iterator is "end" iterator; for any other comparison the result will be always `false`.

#### forEach function

Done with
```cpp
    template<class C> 
        requires std::is_invocable_v<C, const std::string&, const cLuaObject&> ||
                 std::is_invocable_v<C, const cLuaObject&>
    void forEach(const C& callable) const; 
```

Example:
```cpp
auto state = std::make_shared<cLuaState>();
state->executeString(R"LUA(
    my_table = 
    {
        a = 12,
        b = "hello",
        c = { 1, 2, "hi", { "nested", "table" } },
        d = 555.123
    }
    )LUA");

auto print_table = [](cLuaObject table, auto print_table, std::string prefix = {})
    {
        table.forEach(
            [&](const std::string& key, const cLuaObject& value)
            {
                std::cout << prefix << key << ": ";
                value.visit(
                    [&print_table, &prefix](const auto& value)
                    {
                        using T = std::decay_t<decltype(value)>;
                        if constexpr (std::is_same_v<T, cLuaObject>)
                        {
                            std::cout << "table:\n";
                            print_table(value, print_table, prefix + "  ");
                        }
                        else if constexpr (std::is_same_v<T, std::monostate>)
                        {
                            std::cout << "N/A\n";
                        }
                        else
                        {
                            std::cout << value << "\n";
                        }
                    });
            });
    };
print_table(state->globalTable().get("my_table"), print_table);
```

## Serialize / deserialize

Serialization format is lua script. You can serialize any Lua object into script as long as that object contains only tables and simple values (integer, string, bool, float).

Done with these two functions of `cLuaObject`:

```
    std::string serialize(const cLuaState::cSerializationStyle& style = {}) const;
    void deserialize(const std::string& scriptText);
```

`style` is currently used for switching between single / multi line script output.

Usage example:

```
    auto script = std::make_shared<cLuaState>();
    script->executeString(
        R"script(
        my_table = {
          a = 1,
          b = 2,
          c = {
            d = "hello",
            e = {
              f = true,
              g = 3.14
            }
          }
        }
        )script");

    cLuaObject globalTable = script->globalTable();
    cLuaObject myTable = globalTable.get<cLuaObject>("my_table");
    auto serialized_table = myTable.serialize();

    auto table2 = script->createObject();
    table2.deserialize(serialized_table);
```

`table2` will be the exact copy of `myTable`.
