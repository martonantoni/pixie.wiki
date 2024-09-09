# Usage examples

### Retrieve variable from table

String key:

```
// key has to exist (exception thrown otherwise)
int a = myTable.get<int>("a");
bool b = myTable.get<int>("b");
cLuaValue subTable = myTable.get("mySubTable");

// default value returned if key does not exist:
int c = subTable.get("thing", 15);
std::string t = subTable.get("greeting", "Hello");

// key does not have to exist:
std::optional<std::string> text = subTable.tryGet("name");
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

std::cout << globalTable.callFunction("test", 1, 2)[0].toInteger() << "\n";   // prints out 3
```

