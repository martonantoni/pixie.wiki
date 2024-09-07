# Script execution

# Tables

# Functions

## Calling LUA function from C++

## Calling C++ function from LUA

### Calling registered C++ function from C++

If you registered a C++ function into a LUA table, you can actually call it just like you would a LUA function:

```
cLuaValue globalTable = script->globalTable();
globalTable.registerFunction<int, int, int>("test"s, [](int l, int r) { return l + r; });

std::cout << globalTable.callFunction("test", 1, 2) << "\n";   // prints out 3
```

