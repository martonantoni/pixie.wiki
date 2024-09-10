# Lua State

Lua state is represented with the cLuaState class. It always have to be created as an std::shared_ptr:

```
auto luaState = std:make_shared<cLuaState>();
```

Once you have your state object, you can:
* execute lua script within that state. The script could come from a file or from a string.
  ```
  void executeFile(const std::filesystem::path& scriptPath);
  void executeString(const std::string& script);
  ```
* create lua objects within that state (table or empty object):
  ```
  cLuaObject createTable();
  cLuaObject createObject();
  ```
* access the global table of that state
  ```
  cLuaObject globalTable();
  ```

# Lua Object

LUA objects are represented with the cLuaObject class. 

LUA objects can be:
* empty
* value type 
  - simple: number, string, bool
  - function
* table
  - regular key - value pair type of tables
  - arrays (they are somewhat a mess in LUA, be careful)

Most of the functions of cLuaObject fails if you call it for the wrong type.

## Value objects

When you retrieve a value type object from a table, that is a copy of that object. If you change its value it does not change the value in the table. For example:

```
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

### Calling LUA function from C++

Assuming that the cLuaObject you have is a function:
```
template<class... ReturnTs, class... Args> auto call(const Args&... args);
```

* **args** is passed to the function. Anything you can use to assign to a LuaValue you can pass as argument.
* **ReturnTs** are the types expected as return value from the function:
  - if it has 0 types, the return value is void
  - if it has 1 type, the return type is exactly that except:
  - cLuaValue::ReturnVector to receive an std::vector<cLuaValue> as return (useful if you do not know how many return values to expect).
  - if it has >1 types, the return type is an std::tuple with all those types
  - if there are fewer return types specified than the LUA function returns, the extra ones are discarded
  - if there are more return types specified than the LUA function returns, `call` fails with an exception

**Example**

```
auto state = std::make_shared<cLuaState>();
state->executeString(R"script(
        function sum(a, b)
            return a + b
        end

        function say_hello(year)
            return "hello", "world", year
        end )script");

std::cout << state->globalTable().get("sum").call<int>(1, 2) << "\n"; // prints out 3

auto say_hello = state->globalTable().get("say_hello");
auto [word_1, word_2, year] = say_hello.call<std::string, std::string, int>(2024);
std::cout << word_1 << " " << word_2 << " " << year << "\n"; // prints out hello world 2024

auto retValues = say_hello.call<cLuaObject::ReturnVector>(2024);
std::cout << retValues.size() << "\n"; // prints out 3
for (auto value : retValues)
   std::cout << value.toString() << " "; // int value can be converted to string, so this works
```

### Setting C++ function into LUA object

To keep the syntax simple you can only register a C++ function in LUA through a table.

Done with 
```
template<class R, class... Args, class C> void registerFunction(const cKey& key, const C&& func);
```

* **R** is the return type: `void`, `int`, `std::string`, `bool`, `double` or `cLuaValue` (no multi return supported yet)
* **Args** are the paramter types for the function (same possible types as for `R`)
* **C** is the callable's type
* **key** see Table/keys bellow, in most cases this is the name or index of the function.

Example:


```
auto state = std::make_shared<cLuaState>();
auto globalTable = state->globalTable();

globalTable.registerFunction<void, int>("print_int", [](int value) { std::cout << value << "\n"; });

state->executeString("print_int(42)");
```



        globalTable.registerFunction<int, int, int>("sum", [](int a, int b) { return a + b; });
        state->executeString("print_int(sum(1, 2))");

        globalTable.registerFunction<int>("counter", [counter = 0]() mutable { return ++counter; });
        state->executeString("print_int(counter())\n"
                             "print_int(counter())\n"
                             "print_int(counter())\n");
    }
```





## Table objects

When cLuaObject represents a table, it is a reference to that table (as opposed to being a copy of it like with simple values). For example:

```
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
```
in local object: 5
in state: 5
```

### Key

For accessing a member within a table you need a key for it. cLuaObject defines the key as:
```
using cKey = std::variant<std::string_view, int, cLuaObject>;
```

Integer keys work on tables that are not arrays, but for some of the functions they work differently, most notably remove(const cKey& key) function calls `table.remove` if the table is an array.

### Modifying a member (or creating)

Done with the `set` function:
```
template<class T> void set(const cKey& key, const T& value);
```

T can be int, string, bool, double, or cLuaValue (holding either value or table)

If there is no member with the given key in the table, it creates it.

### Accessing a member

There are two versions where the member is not required to exist:
```
template<class T = cLuaObject> std::optional<T> tryGet(const cKey& key) const;
template<class T = cLuaObject, class D = T> T get(const cKey& key, D&& defaultValue) const;
```

As their signatures suggest `tryGet` returns empty optional if the member does not exist, while `get` returns the defaultValue parameter in that case.

There is version of `get` where an exception is thrown if the member does not exist:
```
template<class T = cLuaObject> T get(const cKey& key) const;
```





### Call a LUA function

```
myTable.get("test_func").call(1, 2, "apple"s);
```

### Call a LUA member function

_Member functions are those functions that get the table they reside in as the first argument, usually referred to as self._

```
myTable.callMember("increase", 1);
```


# Script execution

# Tables

# Functions

## Calling LUA function from C++

Done with the `call` function on a cLuaValue which is a function.

```
template<class... ReturnTs, class... Args> auto call(const Args&... args);
```


### Member function

_Member functions are those functions that get the table they reside in as the first argument, usually referred to as self._

Done with the callMember() function
```
template<class... ReturnTs, class... Args> auto callMember(const cKey& functionKey, const Args&... args);
```

* must be called on a table which has a function member with the given key.
* Re

## Calling C++ function from LUA

There are two main ways to call a function in a LUA table:
* `callFunction`: this called on cLuaValue which is a table containing the function, the first parameter is the _key_ to the function
* `call`: this called on a cLuaValue which is the function itself.

The reason for the two variants is mostly convenience, although there is a mostly negligible performance difference between the two.

**callFunction**

```
template<class... Args> std::vector<cLuaValue> cLuaValue::callFunction(const std::string& key, const Args&... args)
```

### Calling registered C++ function from C++

If you registered a C++ function into a LUA table, you can actually call it just like you would a LUA function:

```
cLuaValue globalTable = script->globalTable();
globalTable.registerFunction<int, int, int>("test"s, [](int l, int r) { return l + r; });

std::cout << globalTable.callFunction<int>("test", 1, 2) << "\n";   // prints out 3
```

