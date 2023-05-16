If you are looking for Roblox Lua Globals then you will find them [here](https://create.roblox.com/docs/reference/engine/globals/LuaGlobals), however a few of them are disabled due to reasons.

## **Table Of Contents**
### [**Machine**](https://github.com/Subaru112/Sol/wiki/Globals#machine-1)
- [`Part Machine`](https://github.com/Subaru112/Sol/wiki/Globals#machine-1)
- [`string Machine.GUID`](https://github.com/Subaru112/Sol/wiki/Globals#string-machineguid)
- `void Machine:Shutdown()`
- `void Machine:Send(any data)`
- `event Machine.DataReceived(any data)`
> Machine is the Part running the code
### **Getting Ports**
- `Part GetPort(int id)`
### **JSON Functions**
- `string JSONEncode(any data)`
- `table JSONDecode(string json)`
### **Misc**
- `void Beep (number pitch)`

***

# **Machine**
> Machine is the Part running the code.
### **`string Machine.GUID`**
> Returns the GUID of the Machine

**Code Example**

This code will print the GUID of the Machine
```lua
print(Machine.GUID)
```
