# Usage examples

### Call a LUA function

```
myTable.get("test_func").call(1, 2, "apple"s);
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

std::cout << globalTable.callFunction("test", 1, 2) << "\n";   // prints out 3
```

